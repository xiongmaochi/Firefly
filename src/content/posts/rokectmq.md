---
title: rocketmq
published: 2026-12-18
description: rocketmq学习记录
tags: [Java, 工具]
category: 记录
draft: false
slug: questions
---
**一、rocketmq、rabbitmq、kafka的不同点和相同点**   
相同点：都是传递消息的，就像是微信一样。   
不同点：优缺点不同，因为每款产品的研发的起始原因不同    
kafka：优点是吞吐量达，但是对消息的准确性没有严格保证   
rabbitmq：消息可靠性高，功能全面（因为是很早的一批），但吞吐量较低，erlang语言不好定制   
rocketmq：前两个有点都有，并且是java开发的，方便定制，但是服务加载比较慢   
不管是什么产品都是为了传递消息用的，为什么有这么多产品，因为没有完美的解决方案，所以导致每款产品侧重点不同   
总结来说：3大作用：1、异步；2、解耦；3、削峰    

**二、rocketmq的运行架构和消息模型**  
架构：  
![Alt text](./screenshot/rocketmq_structure.png)  
nameserver:像是前台，生产者和消费者都可以直接连接它来获得所需的broker，它也会及时更新来对应broker   
broker：真正处理消息的地方   
nameserver只要有1台在运行整个mq都能正常运行，但broker是集群模式的，当运行结点少于一半时，无法再选主节点了，mq就会停  
模型：   
![Alt text](./screenshot/rocketmq_model.png)    
这个就是整体看消息是怎么传递的   
生产者和消费者都会选择一个topic，这样就不会传错消息，但topic只是一个逻辑概念，它补存储任何消息。  
![Alt text](./screenshot/mq_messagequeue.png)     
真正传递消息的时messagequeue，如上图，如果消息太多messagequeue会删除前面的消息    

**三、客户端消息确认机制**   
1、消费者确认消费成功：消费完后返回CONSUME_SUCCESS;   
2、生产者确认消息发送成功：生产者收到broker的发送结果。    

**四、广播模式**   
集群模式 | 广播模式  
组内一个消费者消费 | 每个消费者都消费  
由broker维护 | 保存在本地  
所以广播消息不由broker维护，我们在可视化平台看到的位点可能不对

**五、消息过滤机制**   
除了指定topic之外，还能指定tag或是SQL92过滤（Tag最常用，使用时不用考虑性能，因为其性能特别好）   

**六、顺序消息机制**   
rocketmq是把需要顺序传递的（比如下单流程，不能打乱顺序消费）的一组消息放到一个messagequeue中，然后消费者是一个队列一个队列去取（也是取一批），而不是同时取多个队列，因为消费者是先取完在消费，如果上一轮有没消费完的，下一轮又到了，可能导致本来1先完成在消费2，导致了2先完成了。   
还有如果处理一个队列时，有个消息处理失败，平时是直接跳过，但在顺序消息处理时不能这样，而是先不处理这个队列了，过一段时间再来处理