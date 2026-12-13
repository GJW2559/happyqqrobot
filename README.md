# happyqqrobot
这是一个QQ Bot，采用Java编写，有记忆系统，后台管理系统，用glm，开源,GPL2.0。
###特点###
这个ai的qqbot可以像人一样，记忆：
记忆为一个抽象的概念，当新增记忆，那么写入数据库，记忆强度：30
每当用户提起，哪个记忆强度+1，一天没提起-1，变40就是长期记忆了
这个也有自动请求GLM免费模型：
填入API Key，请求到Glm-4-flash，然后把回复发到机器人里面
这个在各大系统皆可运行，只要有Java Runtime
他的名字叫做Zhitan，然后可以一键编译
###English###
This AI QQ bot can behave like a human and remember things:
Memory is an abstract concept. When a new memory is added, it is written to the database with a memory strength of 30.
Whenever the user mentions it, that memory's strength increases by 1; if it is not mentioned for a day, it decreases by 1. Once it reaches 40, it becomes a long-term memory.
It also automatically requests the free GLM model:
Enter the API Key, request GLM-4-Flash, and then send the reply to the bot.
It can run on all major systems, as long as there is a Java Runtime.
Its name is Zhitan, and it supports one-click compilation.
