# 示例主题：tmux

## 主题定位

tmux 适合讲“远程任务和终端会话管理”。默认面向刚接触服务器的学生、实习生和初级开发者。

## 8 页建议

| 页码 | 标题 | 核心结论 | 视觉隐喻 |
| --- | --- | --- | --- |
| 1 | SSH 断了，任务别跟着没了 | tmux 解决远程断连痛点 | 小人看着断开的网线，服务器任务还亮着 |
| 2 | tmux 是什么？ | 服务器里的后台终端管理器 | 终端房间放在服务器里 |
| 3 | session 像一个终端房间 | 人离开，房间里的任务继续跑 | 小人关门离开，程序仍运行 |
| 4 | 必会 4 个命令 | new、detach、ls、attach | 小人拿着四张命令卡 |
| 5 | detach 不是 exit | detach 是离开，exit 是结束 | 离开房间 vs 关掉房间 |
| 6 | window 和 pane | 一个会话里可开多个窗口和分屏 | 工作台被切成多个区域 |
| 7 | 跑训练的完整流程 | 创建会话、运行、离开、回来 | 小人把 `python train.py` 放进房间 |
| 8 | 新手速查表 | 记住 5 个动作就够用 | 小人递出 tmux 速查卡 |

## 必会命令

```bash
tmux new -s train
tmux ls
tmux attach -t train
```

快捷键：

```text
Ctrl + b，然后按 d    detach，离开会话但任务继续
Ctrl + b，然后按 c    新建窗口
Ctrl + b，然后按 n    下一个窗口
Ctrl + b，然后按 p    上一个窗口
Ctrl + b，然后按 %    左右分屏
Ctrl + b，然后按 "    上下分屏
```

## 关键区别

- `detach`：离开 tmux session，任务继续运行。
- `exit`：结束当前 shell；如果窗口里 shell 结束，相关窗口或会话可能关闭。
- `tmux attach -t train`：重新进入名为 `train` 的会话。
- `tmux ls`：查看已有会话。
