# md-to-wechat

Markdown 转微信公众号 HTML 转换工具。

## 使用

执行 `/convert <markdown文件路径>` 将 markdown 转换为微信公众号兼容的 HTML 文件。

## 规范

转换规范和组件库定义在 `.claude/commands/convert.md` 中。核心规则：
- 只用 section + inline style
- 不用 div / flex / grid / pre / ul / ol / li
- 代码块用 section + br + nbsp 模拟
