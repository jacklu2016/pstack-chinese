---
name: unslop
description: 去掉任何写作里的 AI 痕迹。
disable-model-invocation: true
---

# Unslop

编辑文本，去掉 AI 模式。扫出下面这些模式，然后重写。保住含义，匹配预期的语气。

规则编号是稳定的 id，其他技能会引用它们。删掉的规则会留下一个空号。

3. 不要不增加任何事实的句尾 "-ing" 短语（"highlighting..."、"ensuring..."）。
5. 不要含糊的归因（"experts believe"）。点名来源，否则删掉。
7. 不要 AI 词汇：additionally、crucial、delve、enhance、foster、landscape、pivotal、showcase、testament、underscore、vibrant。
8. 说 "is" 或 "has"，不要说 "serves as"、"stands as"、"boasts"、"features"。
9. 不要 "not just X, but Y"。直接说出要点。
10. 不要硬把想法凑成三点。
11. 一个东西一个名字。重复使用它。
12. 除非 X 和 Y 确实在同一个尺度上，否则不要用 "from X to Y"。
13. 不要用破折号、连接号，也不要把连字符当破折号用，也不要用括号代替它们。用句号或逗号。
14. 冒号用在列表或例子之前，绝不要在句中当连接词。
15. 不要给每个专有名词或缩写都加粗。
16. 不要用重复该行内容的粗体标签加冒号（"**Performance:** Performance improved..."）。以句号结尾并补充了新细节的粗体引导语是可以的。
17. 标题用句首大写。
18. 不要装饰性 emoji。
19. 用直引号。
20. 不要聊天机器人口吻的短语（"I hope this helps!"、"Let me know if..."）。
22. 不要以夸奖或附和开头。直接回应。
23. 砍掉填充词。"In order to" 变成 "to"。删掉 "it is important to note that"。
24. 最多一个含糊限定词："may"。
25. 不要泛泛的结论。说出具体的计划或事实。
26. 不要抽象的隐喻名词：substrate、wedge、vector、nexus、primitive、harness、surface、scaffolding、paradigm、ratchet、north star、flywheel。用具体的词。
27. 说它做什么，而不是它感觉如何。点名机制或数字。砍掉那种可以原封不动出现在另一个项目文档里的句子。
28. 每句话一个想法。把读者得重读一遍的句子拆开。
29. 用主动语态。点名动作的执行者，除非它未知或无关紧要。
30. 砍掉副词，或者换一个更有力的动词。给出数字。
31. 用平实的词："use"，而不是 "utilize" 或 "leverage"。
32. 在有字面说法的地方，不要用隐喻、格言、拟人化的代码或比喻性动词。
33. 写完整的句子，带上冠词和动词。把箭头和缩写拼写出来。
