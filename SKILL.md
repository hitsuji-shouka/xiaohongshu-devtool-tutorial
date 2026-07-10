---
name: xiaohongshu-devtool-tutorial
description: Use when creating Chinese Xiaohongshu tutorials for developer tools, command-line tools, software usage, Linux workflows, terminal workflows, editors, package managers, containers, SSH, Git, Docker, tmux, Vim, Conda, Maven, or Nginx.
---

# 小红书软件工具教学 Skill

将开发工具、命令行工具或软件使用流程转化为中文小红书图文轮播。默认 6-8 页，适合讲清楚痛点、心智模型、常用命令、实战流程和常见坑。

## 先读共享规范

制作前读取：

- `references/visual-style.md`
- `references/xiaohongshu-layout.md`
- `references/attribution.md`

必须遵守：3:4 竖版、白底、黑色手绘线稿、少量红蓝橙强调、角色参与核心动作。

## 默认输出

除非用户另有要求，输出：

1. 3-5 个小红书标题
2. 6-8 页轮播结构表
3. 每页文案和视觉分镜
4. 每页生图提示词或生成图说明
5. 小红书正文
6. 标签
7. 命令准确性检查报告

## 默认结构

```text
1. 封面：痛点或收益
2. 它是什么：一句话定义
3. 心智模型：用一个隐喻理解工具
4. 必会命令：最小命令集合
5. 核心功能一：第一个高频操作
6. 核心功能二：第二个高频操作
7. 实战流程：从开始到完成
8. 避坑速查：错误操作、区别、记忆表
```

需要更短时压缩为 6 页：封面、定义、命令、实战、避坑、速查。

## 工作流程

1. 先识别用户真实使用场景：远程服务器、项目管理、容器、编辑器或系统运维。
2. 查询或确认命令是否版本敏感。
3. 把工具抽象成一个可记忆的心智模型。
4. 只选择新手真正需要的第一组命令。
5. 区分“离开”“关闭”“删除”“停止”等容易混淆的动作。
6. 把准确命令和快捷键列为后期排版文字。

## 必须读取的参考

- 软件工具轮播规则：`references/devtool-template.md`
- tmux 示例：`references/tmux-example.md`
- 工具 QA：`references/qa-checklist.md`

## 技术检查

交付前必须检查：

- 命令拼写和参数是否准确
- 快捷键是否准确
- 操作系统差异是否说明
- 版本差异是否说明
- 工具生命周期是否讲清楚
- 避坑页是否真的解决新手误操作

## 禁止

- 编造命令或参数。
- 把教程做成安装说明堆砌。
- 让生图模型直接生成长命令表。
- 把命令页画成拥挤终端截图。
- 未经用户要求使用 16:9。
