---
title: 面试问题
published: 2026-12-18
description: 一些面试问题的总结
tags: [面试，总结]
category: 知识
draft: false
pinned: true
slug: questions
---
**1、做一个可以重试的接口，要考虑哪些东西**  
1、幂等性（最重要）  
重试的前提是幂等，否则重试会造成数据错乱  
2、重试策略  
1）重试触发条件  
✅ 应该重试：网络超时、连接断开、503/502、限流(429)
❌ 不应重试：400参数错误、401鉴权失败、404不存在、业务逻辑拒绝  
2）退避策略  
3）重试次数上限
3、超时控制  

**2、sse是怎么实现的**  
**SSE（Server-Sent Events）**是浏览器原生支持的一种「服务器单向推送」机制，直接跑在 HTTP 上。它的本质是一条**不结束的 HTTP 响应**：服务器保持连接打开，不断往响应体里写文本片段，浏览器边收边解析。  
SSE通过HTTP长连接实现服务器向客户端的单向实时数据推送，浏览器通过EventSource对象解析消息并支持自动重连。
![Alt text](src\content\posts\screenshot\sse.png)
