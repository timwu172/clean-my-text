# CleanMyText

[![tests](https://github.com/timwu172/clean-my-text/actions/workflows/test.yml/badge.svg)](https://github.com/timwu172/clean-my-text/actions/workflows/test.yml)

> 一键清洗从网页、PDF、微信里复制出来的脏文字。纯前端，不上传，不留痕。

**在线使用（国内可访问）:** https://clean-my-text-tim.pages.dev/

**GitHub Pages:** https://timwu172.github.io/clean-my-text/

![CleanMyText 界面截图](docs/screenshot.png)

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

- **预设**：一键套用「网页复制 / PDF 复制 / 代码粘贴」三套常用组合
- **文件导入**：把 `.txt` / `.md` 文件拖进左边，或点「导入文件」
- **编码识别**：UTF-8 失败时自动按 GBK 读取，中文记事本文件不会变乱码
- **选项记忆**：勾选状态存在本地，刷新不丢
- **主题切换**：跟随系统 / 浅色 / 深色
- **写回 / 撤销**：清洗结果写回左边继续处理，随时可以撤销
- **大文本保护**：内容超过 100 万字符时不自动处理，避免卡顿

## 更新日志

### v1.2.1

**修复 / 打磨**

- 撤销栈加了总字符上限（8 MB），粘贴超大文本后不会把内存吃满
- 结果区不再对读屏软件逐字播报，改为操作后播报一次（复制 / 写回 / 撤销 / 预设）
- 文本框关闭移动端自动大写与自动纠错，输入英文时不会首字母自动大写
- 补充 `color-scheme` 声明，深色模式下表单控件跟随主题

### v1.2.0

**修复**

- 标题行（`#` 开头）不再被并入正文
- 短行（少于 8 字）不再被猜测合并，避免把标签拼成句子
- 以分号、冒号、逗号结尾的行现在会参与合并——中文里这三种标点通常表示话没说完
- URL 后的中文句号不再被吞进链接
- ZWNJ（U+200C）不再被删除，避免破坏波斯语、印地语文本
- 未闭合的代码块同样受保护
- 大文本处理异常不再导致界面空白，改为显示错误信息

**新增**

- **三套预设**：网页复制 / PDF 复制 / 代码粘贴，一键套用
- **撤销**：写回之后可以回退，最多 20 步
- **英文词统计**
- **编码自动识别**：UTF-8 严格解码失败时回退到 GBK
- 导入非文本文件前会二次确认
- `noscript` 提示，禁用 JavaScript 时不再是白屏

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

**在线版：** 打开 [clean-my-text-tim.pages.dev](https://clean-my-text-tim.pages.dev/)（国内可直接访问）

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
- `Ctrl + Shift + Enter` — 写回输入框

### 测试

```bash
npm test
```

测试直接从 `index.html` 里抽取核心逻辑（`CORE START` / `CORE END` 标记之间）来跑，**测的就是线上发布的那份代码**，不需要构建或打包。

覆盖范围：不可见字符、emoji 连接符、全角转换、中英空格、URL 保护、代码块保护、表格对齐、边界情况，共 **34 项**。

每次 push 到 `main`，GitHub Actions 会自动跑一遍，结果就是标题下面那个徽章。

## License

[MIT](LICENSE) © 2026

---

如果这个工具帮你省了时间，点个 ⭐ 是最好的支持。
