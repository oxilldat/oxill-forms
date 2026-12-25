<p align="center"><img src="https://img.shields.io/badge/Obsidian-1.13%2B-4169E1?logo=obsidian&amp;logoColor=white" alt="Obsidian 1.13+"></p>

<p align="center">
  <img src="docs/readme/cover.png" alt="Oxill Forms for Obsidian" width="100%">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a><br>
<a href="#演示">演示</a> · <a href="#快速开始入门">快速开始：入门</a> · <a href="#快速开始进阶">快速开始：进阶</a> · <a href="#支持">支持</a> · <a href="LICENSE">MIT 许可证</a></p>

只需配置一次表单，之后填写即可。Oxill Forms 可以在 Obsidian 中创建笔记、更新属性或插入文本。

## 演示

<p align="center"><img src="docs/readme/demo.gif" alt="Oxill Forms demonstration" width="100%"></p>

## 快速开始：入门

先来创建演示中的 Daily note 表单。

### 1. 安装插件

打开 **设置 → 第三方插件 → 浏览**。

找到 Oxill Forms，安装并启用。

### 2. 创建表单

打开 Oxill Forms 设置，点击创建表单。

填写以下设置：


- **标识符：** `demo_daily_note`（内部名称）。
- **标题：** `Daily note`（显示在表单中）。
- **添加命令：** 启用。
- **操作：** 创建新笔记。
- **笔记文件夹：** `Demo Notes`（先创建文件夹）。
- **笔记名称：** `{{title}}`，Title 字段的内容将成为文件名。
- **结果格式：** 笔记属性中的 YAML。


暂时留空笔记模板，点击创建。

<p align="center"><img src="docs/readme/shot-settings.svg" alt="Oxill Forms 设置" width="720"></p>

<p align="center"><img src="docs/readme/shot-basics.svg" alt="表单属性" width="720"></p>

### 3. 添加字段

在表单列表中找到 Daily note，打开字段设置并添加字段。

按照下表添加五个字段。标识符用于属性和模板，标签显示在屏幕上。

| 标识符 | 标签 | 类型 | 设置 |
|---|---|---|---|
| `title` | Title | 文本 | 必填 |
| `date` | Date | 日期 | 默认：`{{today}}` |
| `mood` | Mood | 单选 | Focused、Calm、Energetic |
| `tags` | Tags | 多选 | learning、ideas、planning |
| `summary` | Summary | 多行文本 | 可选 |

为 Mood 和 Tags 选择固定列表作为来源，然后逐个添加选项。标签是表单中显示的文字，值是实际保存的内容。例如标签 `Learning`，值 `learning`。Mood 的标签和值可以相同。

<p align="center"><img src="docs/readme/shot-fields.svg" alt="字段设置" width="720"></p>

### 4. 创建第一篇笔记

保存表单。通过 `Ctrl+P` 或 `Cmd+P` 打开命令面板，选择 Daily note 的填写命令。

输入 `Morning ideas`，选择心情和两个标签，填写摘要，然后提交。

打开 `Demo Notes/Morning ideas.md`。答案已写入笔记属性，完成！

<p align="center"><img src="docs/readme/shot-filled.svg" alt="已填写表单" width="720"></p>

结果截图还使用了自定义笔记模板。如果想得到相同的正文，请将进阶部分的模板示例添加到笔记模板。不使用模板时，答案仍然会保存为笔记属性。

<p align="center"><img src="docs/readme/shot-result.svg" alt="新建笔记" width="720"></p>

## 快速开始：进阶

### 表单属性

从表单卡片打开 **表单属性**。在这里设置外观、打开方式以及提交后的操作。

| 设置 | 作用 |
| --- | --- |
| 标识符 | 唯一内部名称。以拉丁字母开头，后面可使用拉丁字母、数字和 `_`。 |
| 标题 | 在表单和命令面板中显示的名称。 |
| 文件夹 / 图标 | 在表单浏览器中整理表单并选择图标。 |
| 添加命令 | 在 Obsidian 中注册填写表单命令。 |
| 操作 | 创建新笔记、在光标处插入文本或编辑当前笔记的属性。 |
| 结果格式 | 笔记属性中的 YAML、行内 `key:: value` 字段或项目列表。模板为空时使用。 |
| 笔记文件夹 | 新笔记的保存位置。空值表示仓库根目录，支持占位符。 |
| 笔记名称 | 文件名，支持占位符；空值使用表单标题。 |
| 打开笔记的位置 | 当前标签页、新标签页、分栏或不打开。 |
| 笔记模板 | 自定义 Markdown 内容，优先于默认结果格式。 |

### 字段类型

在字段设置中添加需要的字段。不同类型用于收集不同的数据。

| 类型 | 收集内容 / 设置 |
| --- | --- |
| 文本 | 单行文本。 |
| 多行文本 | 较长文本，例如摘要。 |
| 电子邮件 | 校验电子邮件格式。 |
| 电话 | 校验电话号码格式。 |
| 数字 | 整数或小数，可设置最小值和最大值。 |
| 滑块 | 在数值范围内选择，支持最小值、最大值和步长。 |
| 开关 | 开启或关闭。 |
| 日期 | 日历日期。 |
| 时间 | 时间。 |
| 日期和时间 | 日期与时间。 |
| 单选 | 从固定列表或笔记文件夹选择一个选项。 |
| 多选 | 从固定列表、笔记文件夹或 Dataview 查询选择多个选项。 |
| 标签 | 已有或新标签；可以排除不需要的建议。 |
| Dataview 查询列表 | 从查询结果选择选项；首先在高级设置中启用该类型。 |
| 文件夹中的笔记 | 从指定文件夹或整个仓库选择笔记。 |
| 文件夹 | 选择仓库中的文件夹，可以限制选择范围。 |
| 图片 | JPEG、PNG 或 WebP 附件，保存至仓库。 |
| 文件 | 保存附件，可限制文件扩展名。 |
| 分组 | 用于组织字段的标题，不收集答案。 |

### 字段设置与验证

打开字段设置。可用选项因字段类型而异。

| 设置 | 作用 |
| --- | --- |
| 标识符 / 标签 | 内部属性键与显示名称。 |
| 描述 / 提示 | 说明输入要求并显示示例。 |
| 默认值 | 预填答案，例如 `{{today}}` 为当前日期。 |
| 必填 | 未填写时阻止提交。 |
| 隐藏 | 不显示字段但保留结果值，适用于 API 传入的数据。 |
| 显示条件 | 根据另一字段的值显示该字段。分组条件会影响下一个分组之前的所有字段。 |
| 验证 | 限制数字范围、文本长度或选项数量；匹配正则表达式并提供自定义错误提示。 |
| 来源与选项 | 配置固定选项的标签和值、一个或多个笔记文件夹，或使用受支持的 Dataview 查询。 |
| 附件 | 设置保存文件夹、文件名模板和文件扩展名；共享默认值在插件设置中配置。 |

<p align="center"><img src="docs/readme/shot-properties.svg" alt="结果与模板设置" width="720"></p>

### 动态名称、文件夹与模板

占位符会将表单答案或当前日期插入文件名、文件夹或模板。`{{title}}` 表示标识符为 `title` 的字段答案。例如 Title 输入 `Morning ideas`，占位符就变成 `Morning ideas`。

`{{date:YYYY}}` 表示当前四位年份。将笔记文件夹设为 `Diary/{{date:YYYY}}`，2026 年 12 月 25 日创建的笔记会保存到 `Diary/2026`。可再添加 `{{date:MM}}` 按月份归档。

| 占位符 | 结果 |
| --- | --- |
| `{{field}}` | 该标识符对应的字段答案。 |
| `{{frontmatter}}` | 所有答案的 YAML 属性；在模板中放在两个 `---` 行之间。 |
| `{{cursor}}` | 打开笔记后光标所在的位置。 |
| `{{today}}` / `{{now}}` / `{{datetime}}` | 当前日期 / 时间 / 日期和时间。 |
| `{{date:FORMAT}}` | 自定义当前日期时间格式：`YYYY`、`YY`、`MM`、`DD`、`HH`、`mm`、`ss`。 |

笔记模板示例：

```markdown
---
{{frontmatter}}
---

# {{title}}

{{summary}}
{{cursor}}
```

### 转换答案

使用 `{{ field | transformation }}` 在插入前改变答案格式。

| 转换 | 结果 |
| --- | --- |
| `upper` / `lower` | 大写 / 小写。 |
| `capitalize` | 首字母大写。 |
| `trim` | 去掉首尾空格。 |
| `slug` / `snake` | 转换为文件名或属性键格式。 |
| `link` | 创建 Obsidian 双向链接。 |
| `list` | 将多个值转换成项目列表。 |

### 管理表单与笔记

- **表单浏览器：** 整理、编辑、复制、导出和删除。表单文件夹仅用于分类，不是真实仓库文件夹。
- **导入表单** 接受 JSON；**导出全部表单** 将数据复制到剪贴板或保存为笔记。
- 字段标识符变更后，在笔记设置中扫描仓库，找出该表单创建且使用旧属性的笔记。可检查后更新，也可启用自动更新。
- 手机和平板不支持拖拽。使用箭头调整字段顺序，并通过表单属性修改所属文件夹。

### 插件设置

- **语言：** 英语、俄语、德语、法语、西班牙语或中文。
- **附件：** 图片与文件的共享保存文件夹。
- **高级：** 隐藏已归类的全部表单、跳过未保存关闭确认、启用 Dataview 或 Templater、修改 API 变量名。
- **笔记：** 自动更新已重命名的属性，或手动扫描并更新笔记。

### 插件集成与 API

- **Dataview：** 查询结果可提供字段选项，并依赖其他表单答案。此功能会执行 JavaScript，默认关闭；仅启用可信查询。
- **Templater：** 启用通过 Templater 处理模板。Oxill Forms 先替换自己的占位符，然后运行 Templater。
- **其他插件：** 通过按钮、宏或其他插件运行已注册的表单命令。
- **JavaScript API：** 打开现有表单或通过代码创建表单。使用 `get`、`getData`、`asFrontmatter`、`asString`、`link` 获取结果。通过 `values` 或 `fromNote: true` 预填，使用答案前检查 `result.ok`。

```js
const result = await OxillForms.openForm("demo_daily_note");
if (result.ok) {
  console.log(result.getData());
}
```



## 支持

- [GitHub Issues](https://github.com/oxilldat/oxill-forms/issues) — 报告问题或建议功能。
- [Telegram](https://t.me/oxilldat) — 新闻与更新。
- [Boosty](https://boosty.to/oxilldat) — 支持开发。
- [YouTube](https://www.youtube.com/@oxilldat) — 视频。
