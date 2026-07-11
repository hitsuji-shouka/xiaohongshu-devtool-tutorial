# xiaohongshu-devtool-tutorial

把开发工具、命令行工具和软件使用流程做成中文小红书教学轮播的 Codex Skill。

## 适合什么

适合做程序员效率工具和软件使用教程，例如：

- tmux
- Git
- Docker
- Conda
- SSH
- Vim
- Maven
- Homebrew
- Linux 命令

这个 Skill 的重点是：从痛点场景切入，用心智模型解释工具，再给必会命令、实战流程和避坑速查。

## 默认输出

- 小红书标题选项
- 6-8 页软件工具教程结构
- 每页命令、文案和视觉分镜
- 每页生图提示词
- 小红书正文与标签
- 与配图同目录的 `xiaohongshu-copy.md`
- 命令准确性检查报告

## 视觉风格

默认采用小红书软件教学风：

- 3:4 竖版
- 白底黑色手绘线稿
- 少量红蓝橙强调
- 把抽象工具画成可操作的物理空间
- 命令和快捷键优先后期排版，避免生图文字错误

视觉方法参考并署名 `helloianneo/ian-xiaohei-illustrations`，见 `NOTICE.md`。

## 输出文件

每次成品会把所有 PNG 和可直接发布的文案放进同一个主题目录。文案固定保存为 `xiaohongshu-copy.md`，包含标题、备选标题、正文简介、标签、页数、比例和检查结果。

## 安装

```bash
mkdir -p ~/.agents/skills
cp -R xiaohongshu-devtool-tutorial ~/.agents/skills/
```

也可以放到项目级：

```text
.agents/skills/xiaohongshu-devtool-tutorial/
```

## 示例

```text
$xiaohongshu-devtool-tutorial
把 tmux 做成 8 页小红书工具教学，面向刚接触服务器的学生。
```

## 目录结构

```text
xiaohongshu-devtool-tutorial/
├── SKILL.md
├── README.md
├── LICENSE
├── NOTICE.md
└── references/
    ├── devtool-template.md
    ├── tmux-example.md
    ├── qa-checklist.md
    ├── visual-style.md
    ├── xiaohongshu-layout.md
    └── attribution.md
```
