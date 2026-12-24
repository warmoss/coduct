# 仓库概览

本仓库是《软件开发指南》(Coduct: The Software Development Guide) 的源文件, 一本使用 **AsciiDoc** 编写的**简体中文**技术书籍, 汇总作者多年的开发经验与实践.

- 书籍入口文档: [软件开发指南.adoc](../软件开发指南.adoc)
- 各章节按主题分目录存放, 每个目录有一个 `index.adoc` 汇编文件
- 图片统一放在 `assets/` 目录
- 章节写作的完整规范见 [.github/skills/write/SKILL.md](skills/write/SKILL.md), 编写或修改章节前先阅读

# 通用规则

以下规则适用于本书所有章节正文, 必须严格遵守:

- 所有输出使用**简体中文**, 除非原文是专有名词或代码
- 章节正文使用 **AsciiDoc** 语法, 禁止使用 Markdown
- 章节正文标题层级从二级标题 (`==`) 开始, 禁止使用一级标题 (`=`); 各目录的 `index.adoc` 汇编文件除外
- 所有标点使用**英文半角**格式 (, . " 等), 英文标点后需加一个半角空格
- 不得修改文件中已有的内容, 只新增或修改正在编写的部分
- 涉及软件版本时必须使用最新稳定版
- 禁止使用不支持的字符, 如 `≡`

# 目录结构

```text
软件开发指南.adoc        # 书籍主文档, include 各分类目录的 index.adoc
meta/                   # 文档元数据 (meta.adoc)
<分类目录>/              # 如 Java, Web, 数据库, 大模型 ...
    index.adoc          # 分类汇编文件, include 本分类下的所有文章
    <主题>讲解.adoc      # 单篇文章
    <子目录>/            # 更细粒度的子主题 (如 Java/jdk, Web/node)
        index.adoc
        ...
assets/                 # 图片, 按主题目录组织 (assets/<主题目录>/xxx.png)
```

分类目录包括: Java, Web, python, rust, desktop, 数据库, 缓存, 网络, 图形学, 操作系统, 安全算法, 数学, 算法, 业务, 大模型, 硬件, 运维, 管理, 其他.

# 文章结构与命名

每篇文章遵循以下基本结构:

1. 引言/开场 - 简述本文解决的问题或核心主题
2. 参考 (可选) - 交叉引用相关文章的延伸阅读
3. 概念定义 - 解释"是什么", 必要时用定义列表
4. 核心特性/原理 - 分点阐述, 配合代码/公式/图表
5. 工作流程/过程 - 如有必要, 用编号步骤或流程图说明
6. 总结/注意事项 - 要点归纳、常见误区和最佳实践

命名规范:

- 文件名与首行标题保持一致, 采用 `<主题>讲解.adoc` 或 `<主题>原理讲解.adoc`
- 文章级锚点 `[[...]]` 放在首行标题的上一行, 锚点 ID 使用英文小写连字符 (如 `[[sentinel-principles]]`)

# 格式速查

- 代码块: `[source,语言]` + `----`; 常用语言 `java`, `json`, `xml`, `shell`, `yaml`, `sql`, `c`, `python`; 需要行号用 `[source,java,linenums]`
- 公式: AsciiMath, 行内 `stem:[...]`, 独立公式 `[stem]` + `++++` 块
- 图表: 用例图/流程图/时序图使用 PlantUML, 内联格式 `[plantuml, "图标题", format=png]`
- 图片: `image::主题目录/xxx.png["替代文本", "标题"]`, 路径相对 `assets/` 目录, 不要带 `assets/` 前缀
- 提示块: `NOTE:`, `TIP:`, `WARNING:`, `CAUTION:`, `IMPORTANT:`; 多段内容用 `[WARNING]` + `====` 块
- 引用块: `[quote]`
- 定义列表: `术语:: 解释`, 二级定义列表 `术语::: 解释`
- 表格: `[cols="..."]` + `|===`
- 锚点与交叉引用: `[[锚点ID]]` 定义, `<<路径#锚点ID, 显示文本>>` 引用
- 复用片段: `include::路径[leveloffset=+1]`, 避免重复编写

# 新增/修改文章流程

1. 分析上下文, 检查项目中是否已有相关文章, 有则通过 `include::` 或 `<<...>>` 复用
2. 规划结构, 列出提纲
3. 新建 `<主题>讲解.adoc`, 首行写 `==` 标题, 其上一行加文章级锚点
4. 逐节编写, 遵循所有格式与风格要求
5. 在所在目录的 `index.adoc` 中追加 `include::<文件名>.adoc[]`; 必要时更新上层 `index.adoc` 或主文档 `软件开发指南.adoc`
6. 按下方检查清单逐项核对

# 质量检查清单

- AsciiDoc 语法: 代码块 `----` 闭合, `stem:[` 括号匹配, `[stem] ++++` 块闭合, admonition `====` 与 `[quote]` 块闭合
- `include::` 路径有效, `<<交叉引用>>` 锚点可解析, `image::` 图片路径存在 (且相对 `assets/` 目录)
- 无繁体中文混入
- 文章级标题以 `==` 开头, 文件名与标题一致, 首行标题上一行有锚点
- 新文章已注册到所在目录的 `index.adoc`

# 构建与产物

本书使用 Asciidoctor 渲染 (asciidoctor-diagram 插件生成 PlantUML 图, asciidoctor-pdf 生成 PDF). 以下产物已被 `.gitignore` 忽略, 不应提交到仓库: `*.html`, `*.pdf`, `stem-*.png`, `stem-*.svg`, `assets/*.png`, `.asciidoctor/`, `reveal.js/`.