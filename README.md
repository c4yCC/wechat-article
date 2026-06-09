# WeChat Article Toolkit

一个用于管理公众号文章素材和排版工具的轻量仓库。

## 目录结构

```text
.
├── articles/
│   └── codex-self-media-workflow.md
├── tools/
│   └── wechat-editor/
│       └── wechat-article-editor.html
└── README.md
```

## 包含内容

- `articles/codex-self-media-workflow.md`
  - 文章原稿：《我用 Codex + 3 个 CLI 工具，搭了一套自媒体全自动工作流》
- `tools/wechat-editor/wechat-article-editor.html`
  - 一个本地可打开的公众号排版 HTML 工具
  - 支持直接编辑正文内容
  - 支持复制 HTML 内容后粘贴进公众号编辑器

## 使用方式

### 打开排版工具

直接用浏览器打开：

`tools/wechat-editor/wechat-article-editor.html`

### 替换成你的文章

如果要把新的文章放进排版工具里，直接编辑 HTML 中 `#article` 节点里的正文内容即可。

### 复制到公众号后台

1. 在浏览器中打开排版工具
2. 点击右上角 `编辑`
3. 修改正文
4. 点击 `复制全文 -> 粘贴进公众号`
5. 回到公众号编辑器粘贴

## 后续建议

- 可以继续新增更多文章到 `articles/`
- 可以把不同风格的排版模板继续放到 `tools/` 下
- 如果后续需要，也可以补一个脚本把 Markdown 自动转成公众号样式 HTML
