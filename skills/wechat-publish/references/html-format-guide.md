# 微信公众号 HTML 格式规范

基于现有 8 篇 `_公众号版.html` 提炼的格式规范，可直接用于生成新文章。

---

## 色彩常量

| 变量用途 | 色值 |
|---------|------|
| 深色背景（头部）| `#0d1b2a` |
| 主标题白色 | `#ffffff` |
| 英文副标题 / 次要文字 | `#a0b4c8` |
| 元信息 / 标签 | `#7a8fa6` |
| 正文主色 | `#2c2c2c` 或 `#333` |
| 强调色（深色）| `#0d1b2a` |
| 强调色（红色警示）| `#c0392b` |
| 引用框背景 | `#f7f8fa` |
| 引用框左边框 | `#1a3a5c` |
| 分割线 | `#e8e8e8` |
| 页脚背景 | `#f7f8fa` |

---

## 字体栈

```
-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif
```

等宽字体（代码块）：`Menlo, Consolas, 'Courier New', monospace`

---

## 整体结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>标题</title>
</head>
<body style="margin:0;padding:0;background:#fff;">

  <!-- 1. 发布指南（黄底虚边框，不复制） -->
  <section style="...黄色区域...">...</section>

  <!-- 2. 正文区（max-width:375px） -->
  <section style="max-width:375px;margin:0 auto;...">

    <!-- 2.1 深色头部 -->
    <section style="padding:40px 24px 32px;background:#0d1b2a;">...</section>

    <!-- 2.2 开篇引用（可选） -->
    <section style="padding:32px 24px 24px;">...</section>

    <!-- 2.3 分割线 -->
    <section style="padding:0 24px;">
      <section style="height:1px;background:#e8e8e8;margin:0;"></section>
    </section>

    <!-- 2.4 PART 1 标题 + 内容 -->
    <!-- 2.5 分割线 -->
    <!-- 2.6 PART 2 标题 + 内容 -->
    <!-- ... 重复 PART + 分割线 ... -->

    <!-- 2.N Next article CTA（可选） -->
    <!-- 2.N+1 Footer -->

  </section>

</body>
</html>
```

---

## 各区块详细规范

### 1. 发布指南区块

黄色背景、虚线边框，提醒作者此区域不要复制到微信编辑器。

```html
<section style="margin:20px;padding:20px;background:#fffbe6;border:2px dashed #e6a23c;border-radius:8px;font-size:14px;line-height:1.8;color:#333;">
  <strong style="font-size:16px;color:#e6a23c;">发布指南（此区域不要复制）</strong><br><br>
  <strong>备选标题：</strong><br>
  1. [标题选项1]<br>
  2. [标题选项2]<br>
  3. [标题选项3]<br><br>
  <strong>作者：</strong>逆共识<br><br>
  <strong>摘要：</strong>[100–150字摘要]<br><br>
  <strong>操作步骤：</strong><br>
  1. 在浏览器中打开本文件<br>
  2. 从下方"正文开始"处选择到文末 → Ctrl+C 复制<br>
  3. 粘贴到微信公众号编辑器<br>
  4. 预览确认后发布
</section>

<!-- ========== 正文开始 ========== -->
```

### 2. 正文区容器

```html
<section style="max-width:375px;margin:0 auto;background:#ffffff;font-family:-apple-system,'PingFang SC','Hiragino Sans GB','Microsoft YaHei',sans-serif;color:#1a1a1a;padding:0;">
```

### 3. 深色头部

```html
<section style="padding:40px 24px 32px;background:#0d1b2a;color:#ffffff;">
  <!-- 系列标签 -->
  <section style="font-size:11px;letter-spacing:4px;color:#7a8fa6;margin:0 0 20px;">PART XX &middot; 系列标签文字</section>
  <!-- 大标题 -->
  <section style="font-size:24px;font-weight:700;line-height:1.4;margin:0 0 16px;color:#ffffff;">文章大标题</section>
  <!-- 英文副标题 -->
  <section style="font-size:15px;color:#a0b4c8;line-height:1.6;margin:0 0 24px;">English subtitle or 中文副标题</section>
  <!-- 作者卡片（用 table 兼容微信） -->
  <table cellpadding="0" cellspacing="0" border="0" style="border:none;">
    <tr>
      <td style="width:36px;height:36px;border-radius:50%;background:#2a4a6b;text-align:center;vertical-align:middle;font-size:14px;font-weight:600;color:#ffffff;border:none;">逆</td>
      <td style="padding-left:12px;vertical-align:middle;border:none;">
        <section style="font-size:14px;color:#ffffff;font-weight:500;margin:0;">逆共识</section>
        <section style="font-size:12px;color:#7a8fa6;margin:0;">独立商业分析</section>
      </td>
    </tr>
  </table>
</section>
```

### 4. PART 标题

```html
<section style="padding:32px 24px 0;">
  <section style="text-align:center;margin:0 0 24px 0;">
    <section style="font-size:12px;color:#888;letter-spacing:4px;margin-bottom:8px;">PART 1</section>
    <section style="font-size:20px;font-weight:700;color:#1a3a5c;">章节标题</section>
  </section>
</section>
```

### 5. 正文段落

```html
<section style="padding:0 24px 24px;">
  <section style="font-size:16px;line-height:1.8;color:#333;margin-bottom:20px;">
    正文内容，<strong style="color:#0d1b2a;">重要概念加粗深色</strong>，普通文字 #333。
  </section>
</section>
```

### 6. 引用/标注框

蓝色左边框引用（正文强调）：
```html
<section style="border-left:4px solid #1a3a5c;background:#f7f8fa;padding:16px 16px 16px 20px;margin:0 0 24px;border-radius:0 4px 4px 0;">
  <section style="font-size:16px;line-height:1.8;color:#1a3a5c;font-weight:600;">
    引用内容，<strong style="color:#0d1b2a;">核心词深色加粗</strong>。
  </section>
</section>
```

红色左边框引用（警示/危险）：
```html
<section style="border-left:4px solid #e74c3c;background:#fff5f5;padding:14px 16px;margin:0 0 10px 0;border-radius:6px;">
  <section style="font-size:15px;line-height:1.7;color:#333;">
    <strong style="color:#c0392b;">警示标签：</strong>内容描述
  </section>
</section>
```

绿色左边框引用（结论/成功）：
```html
<section style="background:#e8f5e9;border-left:4px solid #2d6a4f;padding:16px 16px 16px 20px;margin:0 0 24px;border-radius:0 4px 4px 0;">
  <section style="font-size:16px;line-height:1.8;color:#333;font-weight:600;">
    <strong style="color:#2d6a4f;">结论标签</strong>：内容
  </section>
</section>
```

### 7. 卡片列表（目录/条目）

```html
<section style="background:#f7f8fa;padding:14px 16px;margin:0 0 10px 0;border-radius:6px;border-left:4px solid #1a3a5c;">
  <section style="font-size:12px;letter-spacing:2px;color:#888;margin-bottom:8px;">标签 &middot; 副标签</section>
  <section style="font-size:16px;font-weight:700;color:#0d1b2a;line-height:1.5;margin-bottom:8px;">卡片主标题</section>
  <section style="font-size:14px;color:#666;line-height:1.6;"><strong style="color:#c0392b;">关键词</strong>：描述文字</section>
</section>
```

### 8. 代码块

```html
<section style="background:#f7f8fa;padding:16px;margin:0 0 20px 0;overflow-x:auto;">
  <section style="font-family:Menlo,Consolas,'Courier New',monospace;font-size:13px;color:#333;line-height:1.7;">
    代码内容（空格用 &nbsp; 代替，换行用 <br>）
  </section>
</section>
```

### 9. 分割线

```html
<section style="padding:0 24px;">
  <section style="height:1px;background:#e8e8e8;margin:0;"></section>
</section>
```

### 10. Next Article CTA

```html
<section style="padding:32px 24px;">
  <section style="padding:24px;background:#0d1b2a;text-align:center;">
    <section style="font-size:12px;letter-spacing:3px;color:#7a8fa6;margin-bottom:12px;">NEXT ARTICLE</section>
    <section style="font-size:18px;font-weight:700;color:#ffffff;line-height:1.5;margin-bottom:8px;">第X篇 &middot; 下篇标题</section>
    <section style="font-size:15px;color:#a0b4c8;line-height:1.6;">下篇副标题</section>
  </section>
</section>
```

### 11. Footer

```html
<section style="padding:24px;background:#f7f8fa;text-align:center;">
  <section style="font-size:15px;font-weight:700;color:#0d1b2a;margin-bottom:4px;">逆共识</section>
  <section style="font-size:12px;color:#999;letter-spacing:1px;">组织智慧 &middot; 映射AI &middot; 逆向思考</section>
</section>
```

---

## 完整 HTML 骨架模板

将 `[占位符]` 替换为实际内容后即可使用：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[系列名]：[文章标题]</title>
</head>
<body style="margin:0;padding:0;background:#fff;">

<!-- 发布指南 -->
<section style="margin:20px;padding:20px;background:#fffbe6;border:2px dashed #e6a23c;border-radius:8px;font-size:14px;line-height:1.8;color:#333;">
  <strong style="font-size:16px;color:#e6a23c;">发布指南（此区域不要复制）</strong><br><br>
  <strong>备选标题：</strong><br>
  1. [标题1]<br>
  2. [标题2]<br>
  3. [标题3]<br><br>
  <strong>作者：</strong>逆共识<br><br>
  <strong>摘要：</strong>[摘要]<br><br>
  <strong>操作步骤：</strong><br>
  1. 在浏览器中打开本文件<br>
  2. 从下方"正文开始"处选择到文末 → Ctrl+C 复制<br>
  3. 粘贴到微信公众号编辑器<br>
  4. 预览确认后发布
</section>

<!-- ========== 正文开始 ========== -->
<section style="max-width:375px;margin:0 auto;background:#ffffff;font-family:-apple-system,'PingFang SC','Hiragino Sans GB','Microsoft YaHei',sans-serif;color:#1a1a1a;padding:0;">

  <!-- 深色头部 -->
  <section style="padding:40px 24px 32px;background:#0d1b2a;color:#ffffff;">
    <section style="font-size:11px;letter-spacing:4px;color:#7a8fa6;margin:0 0 20px;">[SERIES TAG] &middot; [系列标签]</section>
    <section style="font-size:24px;font-weight:700;line-height:1.4;margin:0 0 16px;color:#ffffff;">[文章大标题]</section>
    <section style="font-size:15px;color:#a0b4c8;line-height:1.6;margin:0 0 24px;">[副标题]</section>
    <table cellpadding="0" cellspacing="0" border="0" style="border:none;">
      <tr>
        <td style="width:36px;height:36px;border-radius:50%;background:#2a4a6b;text-align:center;vertical-align:middle;font-size:14px;font-weight:600;color:#ffffff;border:none;">逆</td>
        <td style="padding-left:12px;vertical-align:middle;border:none;">
          <section style="font-size:14px;color:#ffffff;font-weight:500;margin:0;">逆共识</section>
          <section style="font-size:12px;color:#7a8fa6;margin:0;">独立商业分析</section>
        </td>
      </tr>
    </table>
  </section>

  <!-- 开篇引用（可选） -->
  <section style="padding:32px 24px 24px;">
    <section style="border-left:4px solid #1a3a5c;background:#f7f8fa;padding:16px 16px 16px 20px;margin:0 0 24px;border-radius:0 4px 4px 0;">
      <section style="font-size:16px;line-height:1.8;color:#1a3a5c;font-weight:600;">[开篇引用文字]</section>
    </section>
  </section>

  <!-- 分割线 -->
  <section style="padding:0 24px;"><section style="height:1px;background:#e8e8e8;margin:0;"></section></section>

  <!-- PART 1 标题 -->
  <section style="padding:32px 24px 0;">
    <section style="text-align:center;margin:0 0 24px 0;">
      <section style="font-size:12px;color:#888;letter-spacing:4px;margin-bottom:8px;">PART 1</section>
      <section style="font-size:20px;font-weight:700;color:#1a3a5c;">[章节标题]</section>
    </section>
  </section>

  <!-- PART 1 内容 -->
  <section style="padding:0 24px 24px;">
    <section style="font-size:16px;line-height:1.8;color:#333;margin-bottom:20px;">[正文段落]</section>
  </section>

  <!-- 分割线 -->
  <section style="padding:0 24px;"><section style="height:1px;background:#e8e8e8;margin:0;"></section></section>

  <!-- PART 2 标题 -->
  <section style="padding:32px 24px 0;">
    <section style="text-align:center;margin:0 0 24px 0;">
      <section style="font-size:12px;color:#888;letter-spacing:4px;margin-bottom:8px;">PART 2</section>
      <section style="font-size:20px;font-weight:700;color:#1a3a5c;">[章节标题]</section>
    </section>
  </section>

  <!-- PART 2 内容 -->
  <section style="padding:0 24px 24px;">
    <section style="font-size:16px;line-height:1.8;color:#333;margin-bottom:20px;">[正文段落]</section>
  </section>

  <!-- 分割线 -->
  <section style="padding:0 24px;"><section style="height:1px;background:#e8e8e8;margin:0;"></section></section>

  <!-- Next Article CTA（可选） -->
  <section style="padding:32px 24px;">
    <section style="padding:24px;background:#0d1b2a;text-align:center;">
      <section style="font-size:12px;letter-spacing:3px;color:#7a8fa6;margin-bottom:12px;">NEXT ARTICLE</section>
      <section style="font-size:18px;font-weight:700;color:#ffffff;line-height:1.5;margin-bottom:8px;">[下篇标题]</section>
      <section style="font-size:15px;color:#a0b4c8;line-height:1.6;">[下篇副标题]</section>
    </section>
  </section>

  <!-- Footer -->
  <section style="padding:24px;background:#f7f8fa;text-align:center;">
    <section style="font-size:15px;font-weight:700;color:#0d1b2a;margin-bottom:4px;">逆共识</section>
    <section style="font-size:12px;color:#999;letter-spacing:1px;">组织智慧 &middot; 映射AI &middot; 逆向思考</section>
  </section>

</section>
</body>
</html>
```

---

## 常见注意事项

1. **不用 `<style>` 标签**：微信编辑器会剥离 `<style>` 块，所有样式必须写在 `style=""` 属性中
2. **不用外部字体**：不引入 Google Fonts 等外部资源
3. **表格用于布局**：圆形头像 + 作者名的并排布局，必须用 `<table>` 实现（微信不支持 flex 排列）
4. **空格处理**：代码块中的空格用 `&nbsp;`，中文破折号用 `&middot;`
5. **图片**：公众号版 HTML 一般不内嵌图片，代码展示用等宽字体文本代替
6. **颜色一致性**：深色系统色 `#0d1b2a` 贯穿全文，不要随意引入其他强调色
