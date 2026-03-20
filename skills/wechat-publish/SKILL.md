---
name: wechat-publish
description: This skill should be used when the user asks to "生成微信封面", "制作公众号首图", "生成封面图", "md转公众号格式", "md转微信格式", "公众号排版", "转换为公众号文章", "wechat cover", "wechat format", or wants to produce content for WeChat Official Account (微信公众号). Covers both cover image generation via the wechat-cover-generator project and markdown-to-WeChat HTML formatting.
version: 0.1.0
---

本 skill 封装了微信公众号内容生产的完整工作流，包含两个子流程：**封面图生成（Workflow A）**和 **Markdown 转公众号 HTML（Workflow B）**。用户可单独触发任一流程，也可组合执行。

---

## Workflow A：封面图生成

**项目路径**：`/Users/bytedance/Documents/组织行为学与Agent设计/wechat-cover-generator/`

**生成单张封面**（跳过 AI 配图，直接用 SVG 图标）：
```bash
cd /Users/bytedance/Documents/组织行为学与Agent设计/wechat-cover-generator
python3 scripts/generate_single.py --id XX --skip-ai --open
```
- `--id XX`：文章编号，如 `00`、`03`、`07`
- `--skip-ai`：跳过 AI 图片生成，使用 `templates/icons/XX_xxx.svg`
- `--open`：生成后自动在浏览器预览

**批量生成所有封面**：
```bash
python3 scripts/generate_all.py --skip-ai
```

**文章列表配置**：`config/articles.json`（当前 ID 00–07）

每条记录包含：`id`、`title_zh`、`title_en`、`series_index`、`core_question`、`case_ref`、`theme_color`、`ai_prompt`、`icon_file`

**新增文章时的步骤**：
1. 在 `config/articles.json` 末尾追加新条目（`id` 按序递增）
2. 在 `templates/icons/` 创建对应 SVG 文件（命名格式：`XX_描述.svg`）
3. 运行 `generate_single.py --id XX --skip-ai --open` 验证

**输出位置**：`output/covers/XX-title.jpg`（1175×500px JPG）

---

## Workflow B：MD → 公众号 HTML

**输入**：项目根目录的 `XX-标题.md`
- 路径：`/Users/bytedance/Documents/组织行为学与Agent设计/XX-标题.md`

**输出**：同目录下的 `XX-标题_公众号版.html`

**格式规范**：详见 `references/html-format-guide.md`

**关键约束**：
- 全部使用 inline CSS，不引用外部样式表或字体
- 正文区最大宽度 375px，居中显示
- 不使用任何外部依赖（无 CDN、无 JS 框架）
- 微信编辑器不支持 `<style>` 标签，所有样式必须写在元素的 `style=""` 属性中

**执行步骤**：
1. 读取 `XX-标题.md` 的完整内容
2. 解析文章结构（标题、PART 分节、段落、引用框等）
3. 根据 `html-format-guide.md` 中的骨架模板生成 HTML
4. 将输出写入 `XX-标题_公众号版.html`
5. 告知用户文件路径，提示在浏览器打开确认排版

---

## Combined：封面 + 正文一体化

当用户说"帮我把第 XX 篇做好准备发布"时，按顺序执行：

1. **先执行 Workflow B**：将 `XX-标题.md` 转为 `_公众号版.html`
2. **再执行 Workflow A**：`python3 scripts/generate_single.py --id XX --skip-ai --open`
3. **输出物确认后**，向用户提示发布步骤：
   - 在浏览器打开 `_公众号版.html`
   - 从"正文开始"处选中到文末 → Ctrl+C 复制
   - 打开微信公众号编辑器 → 粘贴 → 预览 → 发布
   - 封面图上传：`output/covers/XX-title.jpg`

---

## 快速参考

| 场景 | 命令 / 操作 |
|------|------------|
| 生成单篇封面 | `python3 scripts/generate_single.py --id 03 --skip-ai --open` |
| 批量生成封面 | `python3 scripts/generate_all.py --skip-ai` |
| 转换单篇 MD | 读取 MD → 按规范生成 HTML → 写入 `_公众号版.html` |
| 新增文章 | 更新 `articles.json` + 创建 SVG icon + 运行生成命令 |
