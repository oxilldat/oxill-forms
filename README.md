<p align="center"><img src="https://img.shields.io/badge/Obsidian-1.13%2B-4169E1?logo=obsidian&amp;logoColor=white" alt="Obsidian 1.13+"></p>

<p align="center">
  <img src="docs/readme/cover.png" alt="Oxill Forms for Obsidian" width="100%">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a><br>
<a href="#demo">Demo</a> · <a href="#get-started-beginner">Get started: Beginner</a> · <a href="#get-started-advanced">Get started: Advanced</a> · <a href="#support">Support</a> · <a href="LICENSE">MIT License</a></p>

Create a form once. Fill it in whenever you need a note. Oxill Forms can create notes, update their properties, or insert text right where you're working in Obsidian.

## Demo

<p align="center"><img src="docs/readme/demo.gif" alt="Oxill Forms demonstration" width="100%"></p>

## Get started: Beginner

Let's make the Daily note form from the demo.

### 1. Install the plugin

Open **Settings → Community plugins → Browse**.

Find Oxill Forms. Click **Install**, then **Enable**.

### 2. Create a form

In Oxill Forms settings, click **Create form**.

Enter these settings:


- **Identifier:** `demo_daily_note` (the internal name of your form).
- **Title:** `Daily note` (the name you'll see).
- **Add a command:** on.
- **What it does:** Create a new note.
- **Folder for notes:** `Demo Notes` (create the folder first).
- **Note name:** `{{title}}`. The answer in the Title field becomes the file name.
- **Result format:** YAML in note properties.


Leave the note template empty. Click **Create**.

<p align="center"><img src="docs/readme/shot-settings.svg" alt="Open Oxill Forms settings" width="720"></p>

<p align="center"><img src="docs/readme/shot-basics.svg" alt="Form properties" width="720"></p>

### 3. Add fields

Open **Form list → Daily note → Field setup → Add a field**.

Add the five fields below. The identifier is used in your properties and template. The label is what appears on screen.

| Identifier | Label | Type | Settings |
|---|---|---|---|
| `title` | Title | Text | Required |
| `date` | Date | Date | Default: `{{today}}` |
| `mood` | Mood | Select | Fixed: Focused, Calm, Energetic |
| `tags` | Tags | Multi-select | Fixed: learning, ideas, planning |
| `summary` | Summary | Multiline text | Optional |

For Mood and Tags, choose **Source → Fixed list**, then **Add an option** for each item. **label** is what you see in the form; **value** is what gets saved. For example, label `Learning` and value `learning`. For Mood, use the same text for both.

<p align="center"><img src="docs/readme/shot-fields.svg" alt="Field setup" width="720"></p>

### 4. Create your first note

Save the form. Open the command palette (`Ctrl+P` or `Cmd+P`) and choose **Fill in: Daily note**.

Enter `Morning ideas`, choose a mood and two tags, and write a summary. Click **Submit**.

Open `Demo Notes/Morning ideas.md`. Your answers are already in the note's properties. Done.

<p align="center"><img src="docs/readme/shot-filled.svg" alt="Filled form" width="720"></p>

The result screenshot also shows a custom note template. To reproduce it, add the template from the Advanced section to **Note template**. With the template empty, the answers are still saved in the note's properties.

<p align="center"><img src="docs/readme/shot-result.svg" alt="Created note" width="720"></p>

## Get started: Advanced

### Form properties

Open **Form properties** from a form's card. These settings control how the form looks, how you open it and what happens after submission.

| Setting | What it does |
| --- | --- |
| Identifier | Unique internal name. Starts with a Latin letter, followed by Latin letters, digits or `_`. |
| Title | Name shown in the form and command palette. |
| Folder / Icon | Organize forms inside the form browser and choose an icon. |
| Add a command | Registers a `Fill in: <title>` command in Obsidian. |
| What it does | Create a new note; insert text at the cursor; or edit properties of the current note. |
| Result format | YAML in note properties, inline `key:: value` fields, or a bullet list. Used when the note template is empty. |
| Folder for notes | Destination folder for new notes. Empty means the vault root. Supports placeholders. |
| Note name | File name for new notes. Supports placeholders; empty means the form title. |
| Where to open the note | Current tab, new tab, split pane, or do not open. |
| Note template | Custom Markdown content. Takes precedence over the default result format. |

### Field types

In **Field setup**, add the fields that your form needs. Each type collects a different kind of answer.

| Type | What it collects / options |
| --- | --- |
| Text | One line of text. |
| Multiline text | Longer text, such as a summary. |
| Email | Email address with format validation. |
| Phone | Phone number with format validation. |
| Number | Whole or fractional number; minimum and maximum. |
| Slider | Number selected on a scale; minimum, maximum and step. |
| Toggle | On or off. |
| Date | Calendar date. |
| Time | Time of day. |
| Date and time | Date and time together. |
| Select | One option from a fixed list or a folder of notes. |
| Multi-select | Several options from a fixed list, notes in folders, or a Dataview query. |
| Tags | Existing vault tags or new ones. Exclude unwanted suggestions. |
| List from a Dataview query | An option from a query result. Enable the type in Advanced settings first. |
| Note from a folder | An existing note selected from a folder or the entire vault. |
| Folder | A folder in your vault; optionally limit the selection to a branch. |
| Image | JPEG, PNG or WebP attachment saved to the vault. |
| File | Attachment saved to the vault; optionally restrict file extensions. |
| Section | A heading that groups fields. It does not collect an answer. |

### Field settings and validation

Open a field's settings to configure its behavior. Options vary by field type.

| Setting | What it does |
| --- | --- |
| Identifier / Label | Internal property key and the visible caption. |
| Description / Hint inside the field | Explain what to enter and show example text. |
| Default value | Prefill an answer; for example, `{{today}}` fills in the current date. |
| Required | Prevents submission until an answer is entered. |
| Hidden | Collect a value without displaying the field. Useful for values passed through the API. |
| Show condition | Show a field when another field meets a condition. For a section, hide or show all fields until the next section. |
| Validation | Limit a number, text length or number of selected values; check a regular expression and provide a custom error message. |
| Sources and options | Assign labels and values to fixed options, choose one or more source folders, or use a Dataview query where supported. |
| Attachments | Choose a save folder, file name template, and allowed file extensions for files. Shared defaults live in plugin settings. |

<p align="center"><img src="docs/readme/shot-properties.svg" alt="Result settings and note template" width="720"></p>

### Dynamic names, folders and templates

Placeholders insert an answer or the current date into a file name, destination folder or note template. `{{title}}` means the value entered into a field whose identifier is `title`. For example, if Title is `Morning ideas`, `{{title}}` produces `Morning ideas`.

For dates, `{{date:YYYY}}` is the current four-digit year. Enter `Diary/{{date:YYYY}}` as Folder for notes and a note created on December 25, 2026 goes into `Diary/2026`. You can add `{{date:MM}}` for monthly folders.

| Placeholder | Result |
| --- | --- |
| `{{field}}` | Answer from the field with that identifier. |
| `{{frontmatter}}` | All form answers as YAML properties; put it between `---` lines in a note template. |
| `{{cursor}}` | Position where the cursor lands after opening the note. |
| `{{today}}` / `{{now}}` / `{{datetime}}` | Current date / time / date and time. |
| `{{date:FORMAT}}` | Custom current date/time format: `YYYY`, `YY`, `MM`, `DD`, `HH`, `mm`, `ss`. |

Example note template:

```markdown
---
{{frontmatter}}
---

# {{title}}

{{summary}}
{{cursor}}
```

### Transform answers

Use `{{ field | transformation }}` when you want to format an answer instead of inserting it as-is.

| Transformation | Result |
| --- | --- |
| `upper` / `lower` | UPPERCASE / lowercase. |
| `capitalize` | Capitalizes the first letter. |
| `trim` | Removes surrounding spaces. |
| `slug` / `snake` | Turns text into a file-name or property-key format. |
| `link` | Creates an Obsidian wikilink. |
| `list` | Turns multiple values into a bullet list. |

### Manage forms and notes

- The **Form browser** lets you organize, edit, duplicate, export and delete forms. Form folders are organizational labels, not vault folders.
- **Import forms** accepts JSON; **Export all forms** copies the bundle to the clipboard or creates an export note.
- If a field identifier changes, **Notes → Scan the vault** finds notes created by the form that use the old property. You can review and apply updates, or enable automatic updates in settings.
- On phones and tablets, dragging is unavailable. Use arrow buttons to reorder fields and change the form folder through Form properties.

### Plugin settings

- **Language:** English, Russian, German, French, Spanish or Chinese.
- **Attachments:** shared folders for images and files.
- **Advanced:** hide All forms when grouped, skip the discard confirmation, enable Dataview fields or Templater processing, and change the API variable name.
- **Notes:** automatically update renamed properties or scan and update notes on demand.

### Integrations and API

- **Dataview:** query results can supply options and depend on other form answers. The feature runs JavaScript and is disabled by default. Enable only queries you trust.
- **Templater:** enable Process templates with Templater. Oxill Forms substitutes its own placeholders before Templater runs.
- **Other plugins:** launch a registered form command from a button, macro or another plugin.
- **JavaScript API:** open an existing form or build one in code. Access the result through `get`, `getData`, `asFrontmatter`, `asString` and `link`. Prefill it using `values` or `fromNote: true`. Check `result.ok` before using the answers.

```js
const result = await OxillForms.openForm("demo_daily_note");
if (result.ok) {
  console.log(result.getData());
}
```



## Support

- [GitHub Issues](https://github.com/oxilldat/oxill-forms/issues) — report a bug or suggest a feature.
- [Telegram](https://t.me/oxilldat) — news and updates.
- [Boosty](https://boosty.to/oxilldat) — support development.
- [YouTube](https://www.youtube.com/@oxilldat) — videos.
