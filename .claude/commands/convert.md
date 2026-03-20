# 命令说明

将指定的 Markdown 文件转换为微信公众号可直接粘贴的富文本 HTML。

输入：用户提供的 markdown 文件路径（通过 $ARGUMENTS 获取）
输出：在同目录生成 `{原文件名}_公众号版.html`

# 转换流程

1. 读取 markdown 文件全部内容
2. 分析文章结构（标题、章节、代码块、表格、引用等）
3. 按照下方模板和组件库生成微信兼容 HTML
4. 写入输出文件

# 微信公众号 HTML 兼容性规范

## 必须遵守

1. **只用 inline style**，不用 `<style>` 块或 CSS class
2. **容器用 `<section>`**，不用 `<div>`（微信可能剥离 div）
3. **表格必须加属性** `cellpadding="0" cellspacing="0" border="0"`，用 inline style 控制样式
4. **不用语义标签** `<header>/<footer>/<nav>/<article>/<ul>/<ol>/<li>`
5. **列表用 section 或 p 模拟**，手动加 `·` 或数字前缀
6. **不用 `<pre>` 标签**，代码块用 section 模拟等宽排版
7. **所有边框/背景/间距** 只通过 inline style 实现
8. **正文容器** 宽度 `max-width:375px;margin:0 auto;`

## 绝对不能用

- `display:flex` / `display:grid`
- `position:absolute` / `position:relative`
- `clip-path` / `transform`
- CSS 变量 / `@import` / `<link>` 外部样式
- `<script>` / JavaScript
- `<ul>/<ol>/<li>`（微信渲染不一致）
- `<div>`（用 `<section>` 替代）
- `<pre>`（用 section + br + nbsp 替代）
- Media queries / 伪类

## 安全可用的 CSS 属性

```
font-size, font-weight, font-style, font-family, color,
background, background-color,
padding, margin,
border, border-left, border-right, border-top, border-bottom, border-radius,
line-height, letter-spacing, text-align, text-decoration, text-indent,
width, max-width, height,
display: inline / inline-block / block / none,
vertical-align, white-space, word-break, overflow: hidden,
box-shadow (有限支持), opacity
```

# HTML 输出结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{文章标题}</title>
</head>
<body style="margin:0;padding:0;background:#fff;">

<!-- 发布指南（此区域不要复制到公众号） -->
<section style="margin:20px;padding:20px;background:#fffbe6;border:2px dashed #e6a23c;border-radius:8px;font-size:14px;line-height:1.8;color:#333;">
  <strong style="font-size:16px;color:#e6a23c;">发布指南（此区域不要复制）</strong><br><br>
  <strong>备选标题：</strong><br>
  1. {标题方案1}<br>
  2. {标题方案2}<br>
  3. {标题方案3}<br><br>
  <strong>作者：</strong>{作者名}<br><br>
  <strong>摘要：</strong>{文章摘要，100字以内}<br><br>
  <strong>操作步骤：</strong><br>
  1. 在浏览器中打开本文件<br>
  2. 从下方"正文开始"处选择到文末 → Ctrl+C 复制<br>
  3. 粘贴到微信公众号编辑器<br>
  4. 预览确认后发布
</section>

<!-- ========== 正文开始 ========== -->
<section style="max-width:375px;margin:0 auto;background:#ffffff;font-family:-apple-system,'PingFang SC','Hiragino Sans GB','Microsoft YaHei',sans-serif;">

  <!-- 深色头部 -->
  <section style="background:#0d1b2a;padding:40px 24px 32px;color:#ffffff;">
    <p style="font-size:11px;letter-spacing:4px;color:#7a8fa6;margin:0 0 16px;">系列名 · 篇目</p>
    <p style="font-size:24px;font-weight:700;line-height:1.4;margin:0 0 12px;color:#fff;">{主标题}</p>
    <p style="font-size:15px;color:#a0b4c8;margin:0 0 24px;line-height:1.6;">{副标题/关键词}</p>
    <table cellpadding="0" cellspacing="0" border="0">
      <tr>
        <td style="width:36px;height:36px;border-radius:50%;background:#2a4a6b;text-align:center;vertical-align:middle;color:#fff;font-size:15px;font-weight:700;">{作者首字}</td>
        <td style="padding-left:12px;">
          <p style="font-size:14px;color:#fff;margin:0;">{作者名}</p>
        </td>
      </tr>
    </table>
  </section>

  <!-- 正文内容区 -->
  <section style="padding:32px 24px 20px;">
    {正文内容，使用下方组件库}
  </section>

  <!-- 页脚 -->
  <section style="background:#f7f6f3;padding:30px 24px;text-align:center;">
    <p style="font-size:17px;font-weight:bold;color:#0d1b2a;margin:0 0 8px;">{作者名}</p>
    <p style="font-size:12px;color:#8a8a7a;letter-spacing:2px;margin:0;">{标语}</p>
  </section>

</section>
</body>
</html>
```

# 组件库

## PART 大标题

```html
<section style="margin-bottom:10px;">
  <p style="font-size:12px;letter-spacing:3px;color:#8a8a7a;margin:0 0 8px;">PART {N}</p>
  <p style="font-size:21px;font-weight:700;color:#0d1b2a;margin:0;">{标题}</p>
</section>
<section style="height:1px;background:#d0cec7;margin:18px 0 24px;"></section>
```

## 子标题（对应 markdown ### ）

```html
<p style="font-size:18px;font-weight:700;color:#0d1b2a;margin:28px 0 16px;">{子标题}</p>
```

## 正文段落

```html
<p style="font-size:16px;line-height:1.9;color:#2c2c2c;margin:0 0 20px;">{段落文字，<strong style="color:#0d1b2a;">加粗重点</strong>}</p>
```

## 引用块（重要观点）

```html
<section style="background:#f7f6f3;border-left:4px solid #0d1b2a;padding:18px 20px;margin:0 0 24px;border-radius:0 6px 6px 0;">
  <p style="font-size:15px;line-height:1.8;color:#2c2c2c;margin:0;">{引用文字}</p>
</section>
```

## 危险/警告引用（红色）

```html
<section style="background:#fef5f5;border-left:4px solid #c0392b;padding:18px 20px;margin:0 0 24px;border-radius:0 6px 6px 0;">
  <p style="font-size:15px;line-height:1.8;color:#2c2c2c;margin:0;">{警告内容}</p>
</section>
```

## 成功/积极引用（绿色）

```html
<section style="background:#e8f5e9;border-left:4px solid #2d6a4f;padding:18px 20px;margin:0 0 24px;border-radius:0 6px 6px 0;">
  <p style="font-size:15px;line-height:1.8;color:#2c2c2c;margin:0;">{积极内容}</p>
</section>
```

## 案例/故事卡片

```html
<section style="background:#f7f6f3;border-left:4px solid #0d1b2a;padding:18px 20px;margin:0 0 16px;border-radius:0 6px 6px 0;">
  <p style="font-size:15px;line-height:1.8;color:#2c2c2c;margin:0 0 8px;"><strong style="color:#0d1b2a;">{案例名}</strong></p>
  <p style="font-size:15px;line-height:1.8;color:#2c2c2c;margin:0;">{案例内容}</p>
</section>
```

## 代码块（用 section 模拟，浅色背景）

```html
<section style="background:#f7f8fa;padding:16px;margin:0 0 24px;border-radius:4px;overflow-x:auto;">
  <section style="font-family:Menlo,Consolas,'Courier New',monospace;font-size:13px;color:#333;line-height:1.7;">
    代码第一行<br>
    &nbsp;&nbsp;&nbsp;&nbsp;缩进用4个 &amp;nbsp;<br>
    <span style="color:#6a9955;">// 注释用绿色</span><br>
    <span style="color:#0000ff;">关键字</span> 用蓝色<br>
    <span style="color:#a31515;">"字符串"</span> 用红色<br>
    <span style="color:#098658;">数字</span> 用青色
  </section>
</section>
```

注意代码块规则：
- 缩进用 `&nbsp;` 模拟（4个 = 一级缩进）
- 换行用 `<br>`
- 语法高亮用 `<span style="color:...">` 实现
- 背景用浅色 #f7f8fa（深色背景在微信粘贴中可能丢失）

## 表格

```html
<table cellpadding="0" cellspacing="0" border="0" style="width:100%;border-collapse:collapse;font-size:13px;margin:0 0 24px;">
  <thead>
    <tr style="background:#0d1b2a;">
      <th style="padding:12px 10px;border:1px solid #f0eeea;color:#fff;text-align:center;">{表头}</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background:#fff;">
      <td style="padding:12px 10px;border:1px solid #f0eeea;text-align:center;color:#2c2c2c;">{内容}</td>
    </tr>
    <tr style="background:#f7f6f3;">
      <td style="padding:12px 10px;border:1px solid #f0eeea;text-align:center;color:#2c2c2c;">{交替行}</td>
    </tr>
  </tbody>
</table>
```

## 分隔线

```html
<section style="height:1px;background:#d0cec7;margin:30px 0;"></section>
```

## 列表项（无序）

不用 ul/li，改用段落模拟：

```html
<p style="font-size:16px;line-height:1.9;color:#2c2c2c;margin:0 0 10px;padding-left:16px;">· {列表项内容}</p>
```

## 列表项（有序）

```html
<p style="font-size:16px;line-height:1.9;color:#2c2c2c;margin:0 0 10px;padding-left:16px;">1. {列表项内容}</p>
```

## Markdown → HTML 映射规则

| Markdown 元素 | HTML 处理方式 |
|---|---|
| `# 一级标题` | 映射为 PART 标题 |
| `## 二级标题` | 映射为 PART 标题（如果文章用 ## 做主章节） |
| `### 三级标题` | 映射为子标题 |
| `**加粗**` | `<strong style="color:#0d1b2a;">` |
| `*斜体*` | `<em>` |
| `> 引用` | 引用块组件 |
| ``` 代码块 ``` | 代码块组件（section 模拟） |
| `- 列表` | 列表项组件（手动 ·） |
| `1. 有序列表` | 有序列表组件 |
| `| 表格 |` | table 组件 |
| `---` | 分隔线（可选用于 PART 分隔） |
| `$公式$` | 转纯文本展示 |
| `[链接](url)` | 仅保留文字，微信不支持外链 |
| `![图片](path)` | `<img>` 标签，需手动上传 |

# 色板

| 用途 | HEX |
|---|---|
| 深色头部背景 | #0d1b2a |
| 标题/强调色 | #0d1b2a |
| 正文色 | #2c2c2c |
| 次要文字 | #8a8a7a |
| 辅助标签 | #7a8fa6 |
| 危险/红色 | #c0392b |
| 危险背景 | #fef5f5 |
| 成功/绿色 | #2d6a4f |
| 成功背景 | #e8f5e9 |
| 引用/卡片背景 | #f7f6f3 |
| 代码块背景 | #f7f8fa |
| 分隔线 | #d0cec7 |
| 页面背景 | #ffffff |

# 字号体系

| 元素 | 字号 | 行高 |
|---|---|---|
| 头部主标题 | 24px, weight 700 | 1.4 |
| 头部副标题 | 15px | 1.6 |
| PART 标签 | 12px, letter-spacing 3px | - |
| PART 标题 | 21px, weight 700 | - |
| 子标题 | 18px, weight 700 | - |
| 正文 | 16px | 1.9 |
| 引用/卡片 | 15px | 1.8 |
| 代码 | 13px, monospace | 1.7 |
| 页脚 | 12px, letter-spacing 2px | - |

# 执行指令

1. 读取 `$ARGUMENTS` 指定的 markdown 文件
2. 如果未提供参数，提示用户指定文件路径
3. 分析文章结构，识别标题层级、章节划分
4. 生成3个备选标题
5. 提取或生成100字以内摘要
6. 按照上述模板和组件库，将 markdown 内容转换为微信兼容 HTML
7. 代码块需做语法高亮处理（关键字蓝色、字符串红色、注释绿色、数字青色）
8. LaTeX 公式转为纯文本
9. 输出文件名为 `{原文件名去掉.md}_公众号版.html`，保存在同目录
10. 完成后告知用户文件路径，并提醒操作步骤
