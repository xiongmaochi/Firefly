---
title: 秒杀接口「服务器异常」排查记录
published: 2026-12-20
description: 黑马点评秒杀接口报“服务器异常”的完整排查过程：@Transactional 自调用、AopContext、exposeProxy 与 aspectjweaver 缺失
tags: [Redis, 秒杀, 问题排查]
category: 知识
draft: false
---

# 黑马点评秒杀接口「服务器异常」排查全记录

> 关键词：Spring Boot / Redis Stream / 异步秒杀 / @Transactional 自调用 / AopContext / 全局异常处理

## 一、现象

压测时接口返回：

```
HTTP/1.1 200 OK

{"success":true} 或 {"success":false,"errorMsg":"服务器异常"}
```

几个让人困惑的地方：

1. **HTTP 状态码是 200**，不是 500，看起来"正常"，但业务失败了
2. **Redis 库存确实被扣了**，Stream 里也确实有消息
3. **只有一部分请求报错**，另一部分是正常的"库存不足"
4. 报错的那批，连数据库都没写进去

## 二、第一层：为什么错误信息只有四个字

一开始只能看到"服务器异常"，完全不知道发生了什么。原因在全局异常处理器：

```java
@Slf4j
@RestControllerAdvice
public class WebExceptionAdvice {

    @ExceptionHandler(RuntimeException.class)
    public Result handleRuntimeException(RuntimeException e) {
        log.error(e.toString(), e);
        return Result.fail("服务器异常");
    }
}
```

`@ExceptionHandler(RuntimeException.class)` 是**兜底处理**，任何没有被捕获的运行时异常都会被它拦截，统一翻译成一句「服务器异常」。

> **第一个排查动作**：不要被这句话框住，去控制台看 `log.error(e.toString(), e)` 打出来的完整堆栈。全局异常处理器在开发阶段就是个信息黑洞，它把最有价值的线索藏进了日志里。

## 三、第二层：为什么只有一部分请求报错

这是整条排查线上最关键的一个判断。看秒杀入口代码：

```java
@Override
public Result seckillVoucher(Long voucherId) {
    Long userId = UserHolder.getUser().getId();
    long orderId = redisIdWorker.nextId("order");

    // 执行 Lua：判库存 + 判一人一单 + 扣库存 + SADD + XADD
    Long result = stringRedisTemplate.execute(
            SECKILL_SCRIPT,
            Collections.emptyList(),
            voucherId.toString(), userId.toString(), String.valueOf(orderId)
    );

    int r = result.intValue();
    if (r != 0) {
        return Result.fail(r == 1 ? "库存不足" : "不能重复下单");
    }
    return Result.ok(orderId);
}
```

注意 `if (r != 0)` 这一行：**库存不足、重复下单这两种"业务失败"是在这里用 `return` 正常返回的，根本不会抛异常**。

所以能走到抛异常那条路的，只有 `r == 0` 的请求——即**所有通过 Lua 校验、真正抢到名额的请求**。

推论很直接：

> 「服务器异常」的请求数 ≈ 抢到库存的请求数 ≈ Redis 库存被扣掉的数量

这也解释了那个看起来矛盾的现象：**Redis 扣减是对的，接口却全错**。因为异常发生在"扣减成功之后"。

## 四、第三层：真正的异常是什么

控制台里的堆栈：

```
java.lang.IllegalStateException: Cannot find current proxy:
Set 'exposeProxy' property on AdvisingBeanPostProcessor to 'true' to make it available.
    at org.springframework.aop.framework.AopContext.currentProxy(AopContext.java:69)
    at com.hmdp.service.impl.VoucherOrderServiceImpl.handleVoucherOrder(...)
```

逐层拆开看。

### 1. 异步落库的结构

`seckillVoucher()` 只负责扣减 + 发消息，真正的落库在另一个线程里：

```java
private class VoucherOrderHandler implements Runnable {
    @Override
    public void run() {
        while (true) {
            // XREADGROUP 取一条消息
            // ...
            handleVoucherOrder(voucherOrder);      // 创建订单
            stringRedisTemplate.opsForStream()
                    .acknowledge("stream.orders", "g1", record.getId());  // 确认消息
        }
    }
}

private void handleVoucherOrder(VoucherOrder voucherOrder) {
    Long userId = voucherOrder.getId();          // ← Bug 1
    RLock lock = redissonClient.getLock("lock:order:" + userId);
    boolean isLock = lock.tryLock();
    if (!isLock) {
        log.error("不允许重复下单");
        return;
    }
    try {
        proxy.createVoucherOrder(voucherOrder);   // ← 这里炸的
    } finally {
        lock.unlock();
    }
}
```

### 2. 为什么要用 `proxy` 而不是 `this`

`createVoucherOrder` 上标了 `@Transactional`，但它是**同一个类内部的方法调用**（`this.createVoucherOrder()`）。Spring 的事务基于 AOP 代理实现，自调用绕过了代理，`@Transactional` **完全不生效**。

所以标准解法是拿到当前对象的代理再调用：

```java
proxy.createVoucherOrder(voucherOrder);
```

### 3. `proxy` 从哪来 —— 这就是崩溃点

想拿自身代理，最直接的写法是：

```java
IVoucherOrderService proxy = (IVoucherOrderService) AopContext.currentProxy();
```

但 `AopContext` 默认**不保存当前代理对象**，必须先开启 `exposeProxy`：

```java
@SpringBootApplication
@MapperScan("com.hmdp.mapper")
@EnableAspectJAutoProxy(exposeProxy = true)   // ← 缺这一行
public class HmDianPingApplication {
    public static void main(String[] args) {
        SpringApplication.run(HmDianPingApplication.class, args);
    }
}
```

没开就调用 `AopContext.currentProxy()`，抛的正是 `Cannot find current proxy`。

**这就是「服务器异常」的直接原因。**

## 五、修复路上踩的第二个坑

加上注解后，应用**直接启动不起来**：

```
org.springframework.beans.factory.BeanCreationException:
Error creating bean with name 'org.springframework.aop.config.internalAutoProxyCreator'

Caused by: java.lang.NoClassDefFoundError: org/aspectj/lang/annotation/Pointcut
Caused by: java.lang.ClassNotFoundException: org.aspectj.lang.annotation.Pointcut
```

原因：`@EnableAspectJAutoProxy` 会注册 `AnnotationAwareAspectJAutoProxyCreator`，它**在类加载时就要用到 AspectJ 的注解类**（`org.aspectj.lang.annotation.Pointcut`）。而这个项目根本没有引入 aspectjweaver。

`pom.xml` 里补一行：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

`spring-boot-starter-aop` 会自动带上 `aspectjweaver` 和 `spring-aop`，版本由 parent 管理，不用写版本号。

> 注意这是**启动期**错误，和前面的**运行期**错误性质完全不同。`NoClassDefFoundError` 出现在启动日志里，说明类路径缺东西，不是业务逻辑问题。这两种错误不要混在一起排查。

## 六、备选方案：不引入 AOP 也能解决

如果不想动 pom，可以绕开 `AopContext`，直接从容器里拿代理：

```java
@Resource
private ApplicationContext applicationContext;

private IVoucherOrderService proxy;

@PostConstruct
public void init() {
    proxy = applicationContext.getBean(IVoucherOrderService.class);
}
```

`@PostConstruct` 在依赖注入完成之后执行，此时容器里已经有代理对象，取到的就是带事务的那个。

两种方案对比：

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| `@EnableAspectJAutoProxy(exposeProxy = true)` + `AopContext.currentProxy()` | Spring 官方推荐写法，代码简洁 | 需要额外引入 aspectjweaver |
| `applicationContext.getBean(...)` | 零依赖改动 | 需要在 `@PostConstruct` 里手动初始化，写法略绕 |

> 补充一句：**不要用 `@Autowired` 注入自己**（`@Resource private IVoucherOrderService self;`），Spring Boot 2.6+ 默认禁止循环依赖，会直接启动失败。

## 七、顺带修掉的另一个 Bug

```java
Long userId = voucherOrder.getId();      // ❌ 订单 id
Long userId = voucherOrder.getUserId();  // ✅ 用户 id
```

`VoucherOrder` 同时有 `id`（订单主键）和 `userId`。写错之后，分布式锁的 key 变成 `lock:order:{订单id}`——**每个请求的锁 key 都不一样，锁等于不存在**，一人一单的并发防护彻底失效。

这个 bug 不报错、不打日志，只会在压测时表现为"同一个用户抢到了多张券"。属于最危险的一类问题：**功能看起来是好的**。

## 八、还有一个伪装成「服务器异常」的坑

排查过程中还遇到一种同样报「服务器异常」的情况，但根因完全不同：

```lua
-- seckill.lua 片段
local stock = redis.call('get', KEYS[1])
if (tonumber(stock) <= 0) then
    return 1
end
```

如果 `seckill:stock:{voucherId}` 这个 key **根本不存在**，`redis.call('get', ...)` 返回 `false`，`tonumber(false)` 在 Lua 里直接抛错，异常冒到 Java 层，又被兜底成「服务器异常」。

触发场景很典型：**在 DataGrip 里把 `tb_seckill_voucher.stock` 改回 200，但 Redis 里的 key 早就被扣到 0 了**。改 MySQL 不等于改 Redis，代码里没有任何"同步"逻辑，只有 `addSeckillVoucher()` 和 Lua 会写这个 key。

解决：

```bash
redis-cli -a 123456 SET seckill:stock:2 200
redis-cli -a 123456 DEL seckill:order:2      # 已购集合也要清，否则误报"不能重复下单"
```

## 九、三种「服务器异常」的对照表

排查完回过头总结，同一句错误提示背后至少有三种完全不同的原因：

| 根因 | 触发时机 | 特征 | 解决 |
| --- | --- | --- | --- |
| `AopContext.currentProxy()` 拿不到代理 | 抢到库存后 | 只有成功的请求报错，Redis 扣了 DB 没写 | 开启 `exposeProxy` |
| `seckill:stock:{id}` key 不存在 | Lua 执行时 | 全部请求报错，Redis 库存不变 | 手动 `SET` 该 key |
| 缺 aspectjweaver | 应用启动 | 启动失败，端口根本没起来 | pom 补 `spring-boot-starter-aop` |

## 十、这次排查的方法论

比修 bug 更值得记的是过程。

### 1. 全局异常处理器是信息黑洞，先去看它的源码

`@ExceptionHandler(RuntimeException.class)` 把异常统一翻译成了友好的提示，代价是丢了全部上下文。看到"服务器异常"这种泛化提示，第一反应应该是**找到兜底 handler，看它把堆栈打到哪里去了**。

### 2. 用"哪些请求报错"反推代码执行位置

`if (r != 0) return ...` 这行是分水岭。库存不足的请求在它之前就返回了，能抛异常的必然是走过它的。这个推理直接锁定了"异常发生在扣减成功之后"，省掉了大量盲猜。

### 3. 数据正确但接口错误，说明异常在业务成功之后

Redis 扣减对、消息入队对、接口全错——这三个事实组合起来，只能得出一个结论：异常发生在"扣减完成"和"返回响应"之间。范围一下子从整个方法缩到了一行 `proxy.createVoucherOrder()`。

### 4. 区分启动期错误和运行期错误

`NoClassDefFoundError`、`BeanCreationException` 是启动期问题，看日志第一行就够了；`IllegalStateException` 是运行期问题，要结合请求链路分析。两者混在一起查，只会越查越乱。

### 5. 有些 bug 不报错，但更危险

`getId()` 写成 `getUserId()`，编译通过、启动正常、单个请求测试也正常，只有在并发压测下才暴露成"锁失效"。**这类 bug 只能靠压测和代码审查发现，日志帮不上忙。**

## 附：完整改动

```java
// HmDianPingApplication.java
@SpringBootApplication
@MapperScan("com.hmdp.mapper")
@EnableAspectJAutoProxy(exposeProxy = true)
public class HmDianPingApplication { ... }
```

```java
// IVoucherOrderService.java —— 方法必须声明在接口上，代理才能调用
public interface IVoucherOrderService extends IService<VoucherOrder> {
    Result seckillVoucher(Long voucherId);
    void createVoucherOrder(VoucherOrder voucherOrder);  // 新增
}
```

```java
// VoucherOrderServiceImpl.java
private void handleVoucherOrder(VoucherOrder voucherOrder) {
    Long userId = voucherOrder.getUserId();   // 修正
    RLock lock = redissonClient.getLock("lock:order:" + userId);
    boolean isLock = lock.tryLock();
    if (!isLock) {
        log.error("不允许重复下单");
        return;
    }
    try {
        proxy.createVoucherOrder(voucherOrder);
    } finally {
        lock.unlock();
    }
}
```

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

## 一句话总结

**「服务器异常」是兜底异常的假象，真实原因是 `@Transactional` 自调用失效后试图通过 `AopContext.currentProxy()` 取代理，却没开 `exposeProxy`；而开这个开关又牵出 aspectjweaver 缺失的启动问题。三个错误链式出现，但只有第一个会以「服务器异常」的形式暴露给调用方。**
