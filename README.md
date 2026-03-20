# md-to-wechat

将 Markdown 文章转换为可直接粘贴到微信公众号编辑器的富文本 HTML（Claude Code 自定义命令）

## 功能特点

- 基于 Claude Code 自定义命令（slash command），一键转换
- 严格遵循微信公众号 HTML 兼容性规范（纯 section + inline style，无 div/flex/grid/pre）
- 内置完整组件库：深色头部、PART 章节、引用块、代码块（语法高亮）、表格、列表等
- 自动生成发布指南（备选标题、摘要、操作步骤）
- 代码块使用浅色背景 HTML 模拟，确保微信粘贴后保留格式

## 使用方法

1. 克隆本仓库到本地
2. 在 Claude Code 中打开本项目（或将 `.claude/commands/convert.md` 复制到你项目的 `.claude/commands/` 下）
3. 执行 `/convert path/to/your-article.md`
4. 在浏览器中打开生成的 `*_公众号版.html`
5. 从"正文开始"处选中到文末 → Ctrl+C → 粘贴到微信公众号编辑器

## 微信兼容性

| 类别 | 兼容 | 不兼容 |
|------|------|--------|
| 容器 | section | div |
| 布局 | inline style | flex / grid |
| 列表 | 手动模拟 | ul / ol / li |
| 代码 | section + br | pre |
| 样式 | inline | style 块 / class |

## 项目结构

```
md-to-wechat/
├── .claude/
│   └── commands/
│       └── convert.md              # 转换命令定义（组件库 + 规范）
├── skills/
│   └── wechat-publish/
│       ├── SKILL.md                # Claude Code Plugin Skill 定义
│       └── references/
│           └── html-format-guide.md  # HTML 格式规范 + 骨架模板
├── plugin.json                     # Plugin 元数据
├── CLAUDE.md                       # Claude Code 项目说明
├── README.md                       # 项目说明
└── LICENSE                         # MIT 许可证
```

## Plugin Skill（`/wechat-publish`）

除 `/convert` 命令外，本项目也提供 Claude Code Plugin Skill，封装了完整的微信内容生产流程（封面图 + 正文 HTML）。

安装方式：将 `skills/` 目录复制到 `~/.claude/plugins/cache/local/wechat-content/1.0.0/`，并在 `~/.claude/settings.json` 的 `enabledPlugins` 中添加 `"wechat-content@local": true`。

详见 `skills/wechat-publish/SKILL.md`。

## 自定义

- 修改 `.claude/commands/convert.md` 中的色板、字号、组件样式来适配你的品牌
- 当前默认使用深蓝（#0d1b2a）+ 白色设计风格

## License

MIT
