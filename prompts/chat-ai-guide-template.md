# 给日常聊天 AI 的引导词模板（Chat AI Guide Prompt）

当你的应用完成改造后，应用内的「一键复制 AI 引导词」按钮可以复制类似下面这段文本，发给 ChatGPT / Claude / 豆包 / DeepSeek 等聊天 AI：

```text
接下来我们一起讨论并打磨任务方案。当我们确认好最终提示词与参数后，请除了展示正文外，额外为我生成一条可点击的工作台唤醒链接，格式如下：

[👉 点击在工作台打开](https://meiyoutou.github.io/ai-task-handoff/open/?prompt=<URL编码后的提示词>&size=<尺寸>&model=<模型>&auto=0)

要求：
1. 所有参数值必须经过标准 UTF-8 URL 编码（percent-encoding），确保链接在 Markdown 中可直接点击。
2. 默认加上 auto=0（仅填入输入框，由我确认后再执行）；只有在我明确要求「直接执行」时才设为 auto=1。
3. 如果本次任务需要参考图或本地附件，不要尝试将图片数据塞进 URL，请在链接下方的正文中提醒我：「唤醒工作台后请手动添加参考图/粘贴剪贴板图片」。
```
