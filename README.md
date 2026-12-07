# CleanMyText

> 一键清洗从网页、PDF、微信里复制出来的脏文字。纯前端，不上传，不留痕。

**Live Demo:** https://timwu172.github.io/clean-my-text/

粘贴一段文字，右边立刻得到干净的版本。没有广告，不用登录，不用安装。

---

## 它解决什么问题

从网页、PDF、微信公众号、聊天记录里复制一段文字，粘到编辑器里，你大概会看到这些：

- 每行开头带着全角空格，删都删不干净
- 段落之间隔着四五个空行
- 一行话被硬换行拆成两截，中间断在半句话上
- 里面混着零宽字符，肉眼看不见但会让搜索失效
- `English words` 和中文挤在一起，`A.I.` 和 `2026` 前后没有空格
- 全角标点 `，。！` 混在需要半角的代码或配置里

手工处理这些要花好几分钟。这个工具里，勾几个开关，零点几秒。

## 功能

| 选项 | 作用 |
|---|---|
| **去行首尾空格** | 清掉每行开头和结尾的空白，包括全角空格 |
| **去首尾空行** | 文档开头和结尾不再有多余空行 |
| **合并连续空行** | 多个空行压成一个 |
| **移除不可见字符** | 零宽字符、BOM、软连字符、方向控制符 |
| **全角转半角** | `ＡＢＣ１２３，。！？（）【】` → `ABC123,.!?()` |
| **引号转直引号** | `“ ” ‘ ’` → `" '` |
| **中英文加空格** | `English words混在中文里` → `English words 混在中文里` |
| **合并硬换行** | 把被换行拆断的句子接回去（智能跳过列表、标题、代码块） |
| **合并多余空格** | 行内连续空格压成一个 |
| **去重复行** | 删除内容完全相同的行 |

### 安全边界

所有破坏性操作（合并空行、合并空格、去重、全角转换）都会**自动跳过 ``` 代码块**，不会破坏代码缩进和内容。表格行（含 `|`）和带缩进的行也不会被压缩空格。

URL 和邮箱在加空格时会被保护，不会被拆开。emoji 的零宽连接符（ZWJ）会保留，不会把 👨‍👩‍👧 拆成三个人。

### 其他

- **文件导入**：把 `.txt` / `.md` 文件拖进左边，或点「导入文件」
- **选项记忆**：勾选状态存在本地，刷新不丢
- **主题切换**：跟随系统 / 浅色 / 深色
- **写回**：把清洗结果写回左边，方便分批处理
- **大文本保护**：内容超过 100 万字符时不自动处理，避免卡顿

## 更新日志

### v1.1.0

**修复**

- 代码块（```）内的内容不再被合并硬换行、去重、压缩空格破坏
- Markdown 表格的对齐空格不再被压缩
- emoji 零宽连接符（U+200D）不再被当作不可见字符删除
- URL 和邮箱在「中英文加空格」时不再被拆开
- 连续空行合并时，代码块内的空行不再被误删
- 选项切换不再依赖 CSS `:has()`，旧版 Firefox/Safari 也能正确高亮

**新增**

- 文件导入（拖放或选择 `.txt` / `.md`）
- 选项记忆（localStorage）
- 主题切换（跟随系统 / 浅色 / 深色）
- 「写回」按钮：结果写回输入框，支持多次清洗
- 大文本保护与处理耗时提示
- 减少字符数统计（显示清洗掉了多少字符）

### v1.0.0

- 首个版本：10 个清洗选项、实时预览、一键复制

## 为什么不用现成的

同类在线工具大致是这三种：

- 夹在广告站里，页面一半是弹窗
- 功能单一，只干一件事，处理不了组合场景
- 要求注册、登录，或者上传文件到服务器

这个工具是**一个 HTML 文件**：打开即用，断网也能用，所有处理都在你的浏览器里完成。**你的文字不会被发送到任何服务器**，因为没有服务器。

---

## English

**CleanMyText** cleans up text you copy from web pages, PDFs, chat apps, and word processors.

No sign-up, no ads, no uploads. It is a single HTML file with zero dependencies — everything runs locally in your browser, and it works offline.

**The problem.** Copy a paragraph from a web page and paste it into your editor, and you get: leading ideographic spaces, four or five blank lines between paragraphs, sentences broken by hard wraps mid-phrase, invisible zero-width characters that silently break search, `English` jammed against 中文 without a space, and full-width punctuation `，。！` where you need ASCII.

**The fix.** Flip a few switches, get clean text in under a second.

**Features**

| Option | What it does |
|---|---|
| Trim lines | Removes leading/trailing whitespace on every line, including ideographic spaces |
| Trim document | Strips blank lines at the start and end |
| Collapse blank lines | Turns runs of empty lines into a single blank line |
| Remove invisible chars | Zero-width characters, BOM, soft hyphens, directional marks |
| Full-width → half-width | `ＡＢＣ１２３，。！？（）【】` → `ABC123,.!?()` |
| Straighten quotes | `“ ” ‘ ’` → `" '` |
| CJK/Latin spacing | `English混在中文里` → `English 混在中文里` |
| Merge hard wraps | Rejoins sentences split by line breaks, while skipping lists, headings and code blocks |
| Collapse extra spaces | Multiple spaces → one |
| Deduplicate lines | Drops lines with identical content |

**Why not use an existing tool?** Most alternatives sit inside ad-heavy pages, do only one job, or ask you to upload your text to a server. This one is a single file: open it, use it, close it. Nothing leaves your machine.

**Run it locally**

```bash
git clone https://github.com/timwu172/clean-my-text.git
cd clean-my-text
# then open index.html in your browser
```

No `npm install`, no build step.

**How it works.** All cleaning logic lives in a set of pure functions — take a string, return a string:

```js
addCjkSpace("English中文") // => "English 中文"
toHalfWidth("ＡＢＣ，。")     // => "ABC,."
mergeHardWrap("one line\ncontinued") // => "one line continued"
```

---

## 使用

**在线版：** 打开 [Live Demo](https://timwu172.github.io/clean-my-text/)

**本地版：**

```bash
git clone https://github.com/timwu172/clean-my-text.git
cd clean-my-text
# 双击 index.html，或者
python -m http.server 8000
```

不需要 `npm install`，没有构建步骤。

## 开发

整个应用就是一个 `index.html`，包含 HTML、CSS 和 JavaScript，没有任何第三方依赖。

清洗逻辑是一组纯函数（`stripInvisible`、`toHalfWidth`、`addCjkSpace`、`mergeHardWrap` 等），输入字符串，输出字符串，可以单独测试。

```js
// 每个函数都是纯的：
addCjkSpace("English中文") // => "English 中文"
toHalfWidth("ＡＢＣ，。")     // => "ABC,."
```

## 键盘快捷键

- `Ctrl + Enter` — 复制结果

## License

[MIT](LICENSE) © 2026

---

如果这个工具帮你省了时间，点个 ⭐ 是最好的支持。
