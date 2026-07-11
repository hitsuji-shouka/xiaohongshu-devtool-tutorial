# TMUX 完整轮播案例

这是软件工具 Skill 的完整 8 页案例，而不是单张封面。

1. [封面与总览](01-cover-and-overview.png)
2. [TMUX 是什么](02-what-is-tmux.png)
3. [四个常用命令](03-four-commands.png)
4. [远程任务流程](04-workflow.png)
5. [窗口和分屏](05-windows-and-panes.png)
6. [快捷键速查](06-shortcuts.png)
7. [新手避坑](07-pitfalls.png)
8. [一页记住](08-summary.png)

每张图都是可发布的完整知识卡，包含场景、命令、流程和避坑结论，不是插画底图或提示词预览。

配套的可直接发布文案保存在 [`xiaohongshu-copy.md`](xiaohongshu-copy.md)，实际生成时也应与 PNG 放在同一目录。

## 发布文案

**标题：**SSH断了，任务别跟着没了：TMUX一篇入门🧑‍💻

备选标题：

- 远程跑训练必会：TMUX 8 页入门🚀
- 服务器断连后任务还在吗？TMUX 帮你兜底🛟

**简介（可直接发布）：**

在服务器上跑训练、下载或编译，最怕的就是 SSH 一断，任务也跟着没了。😵‍💫

📌 TMUX 这套图帮你一次搞懂：
✅ 创建、查看、退出和重新连接 session
✅ 断开 SSH 后，任务为什么还能继续跑
✅ window、pane 和分屏怎么用
✅ `detach` 和 `exit` 到底有什么区别⚠️

🧪 最小流程：`tmux new -s train` → 运行任务 → `Ctrl+b`、`d` → `tmux attach -t train`
💾 建议收藏，远程服务器出问题时直接翻出来照着做！

**标签：**#tmux #Linux #SSH #开发工具 #远程服务器 #程序员 #效率工具 #终端
