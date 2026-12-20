---
title: 黑马点评
published: 2026-12-18
description: 黑马点评问题记录
tags: [项目，总结]
category: 知识
draft: false
slug: questions
---
**1、第一轮压测之后马上进行第二次压测显示库存不足**  
因为你改的是*数据库里的库存*，而秒杀判定读的是*Redis 里的库存*，我是直接在datagrip里改的数据库库存，但没改redis库存。  

**2、redis库存正确扣除但数据库里没有**   
是我进行过压测，那有一部分用户已经抢到了券，然后我又进行，会和一人一单形成冲突，行了，这个无解，突然又没问题了服了    

**jmeter请求头填写token**   
![Alt text](./screenshot/jmeter1.png) 
![Alt text](./screenshot/jmeter2.png) 