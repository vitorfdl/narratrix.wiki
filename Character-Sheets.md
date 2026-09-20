Character Sheets give your [[Characters|Setting Up Characters]] structured, trackable data: stats, inventories, relationships, moods — anything that changes over the course of a story. We built this because personality text alone never survived a long campaign; five chapters in, nobody remembers if the rogue had 3 or 4 healing potions. A sheet keeps those facts in one place, and your prompts can read them at any time.

A sheet is built from a **Sheet Template** — the layout of sections and fields — and **values**, which are what you actually fill in. Templates are shared: every character using the same template gets the same layout, while each character (and each chat) keeps its own values.

You'll find the Character Sheet tab when editing any character. When you open a character from the [[Participants]] panel inside a chat, the sheet is the first tab you see.

---

## Creating a Sheet Template

1. Open a character and go to the Character Sheet tab.
2. Use the template picker to create a new template (or duplicate one to iterate on a design you like).
3. Click **Edit Template** to enter the layout editor.

> Caution
> Template changes save immediately and apply to **all** characters using that template. Values are safe — editing the layout never touches what anyone has filled in.

The first time we designed a DnD-style sheet, we did it once in the template editor and reused it across the whole party. That's the intended workflow: one template per game system or story format, many characters on top of it.

---

## Sections and Layout

The sheet is a four-column grid, and each section is a block on it:

- **Drag** a section by its grip handle to reposition it. Free space in a row lights up as a drop target sized to the gap.
- **Resize** a section by dragging its right edge — it snaps to grid columns.
- **Rename** by clicking the title. The section key follows the title until you change the key yourself (field keys are stricter — they lock after their first rename).

Inside a section, fields lay out on their own column grid (1–4 columns, set in the section's settings). Fields drag and resize exactly like sections, and dashed guides show where columns start and end while you're arranging things.

---

## Fields

Add fields from the **Add Field** button inside a section:

| Type | What it's for |
|------|----------------|
| Text / Multi-line Text | Names, notes, backstory snippets |
| Number | Plain numeric stat |
| Number with Steppers | Stats you nudge up/down mid-chat (HP, ammo) |
| Dropdown | One choice from a fixed list (class, alignment) |
| Multi-Select | Several choices from a list (proficiencies) |
| List | Free-form items added while playing |
| Table | Rows and columns (inventory, spellbook) |

Every field has a **key**, shown in monospace next to its label. Keys are how expressions and prompts reference the field, so keep them short and readable. The key auto-derives from the label until you rename the field once — after that it stays put so saved values aren't lost.

Open a field's settings (the ⋯ actions, then the pencil) to set min/max/step for numbers, options for dropdowns, a default value, or an expression.

### Tables

Tables come in two modes:

- **Dynamic** — the template defines the columns; rows get added while filling the sheet. Good for inventories.
- **Static** — rows are fixed in the template: you edit them in Edit Template mode, not while filling the sheet. Good for rule references or fixed stat blocks.

A column can have its own expression, computed per row — handy for a weight column that multiplies quantity automatically.

---

## Computed Fields (Expressions)

Give a field an expression and it becomes read-only, calculated from other fields (no relation to the [[Expressions]] image panel):

- `${sheet.key}` — another field's value
- `${row.column_label}` — a sibling cell, inside table columns
- `${name}` — the character's name
- Arithmetic is evaluated: `10 + ${sheet.level} * 2`
- Functions: `floor()`, `ceil()`, `round()`, `abs()`, `min()`, `max()`

Our favorite trick: a `Modifier` field with `floor((${sheet.strength} - 10) / 2)` next to each ability score. Change the score, the modifier updates itself. The bundled **DnD 5E Character** and **Novel Protagonist** templates that ship with NarratrixAI are built this way — duplicate one and tweak it instead of starting from scratch.

---

## Styles

Each section has a visual style, set in its settings:

- **Clean** — minimal modern card
- **Tome** — serif and warm paper, with underlined write-in fields; our go-to for classic TTRPG sheets
- **Grimoire** — dark panel with gilt corner brackets, for dark fantasy
- **Arcane** — soft glow, for magic and psionics
- **Novel** — rounded and pastel, made for visual-novel style stories

On top of the base style you can pick an **Accent** and **Background** color — the whole section recolors to match, fields included. Once one section looks right, **Apply Style to All Sections** copies its style across the template so you don't repeat the work.

---

## Filling the Sheet

With **Edit Template** off, you're in fill mode: type values, add list items and table rows.

Where values are saved depends on where you opened the sheet:

- From the Characters page: values become the character's **defaults**.
- From the [[Participants]] panel in a chat: values belong to **that chat only**. The character's defaults stay untouched, so the same character can be at full health in one story and on their last legs in another.

> Tip
> In fill mode, hover a field or section title to reveal its key — click it to copy the ready-to-paste prompt placeholder.

---

## Using Sheets in Prompts

This is where sheets pay off. Your [[Prompt Format Template]] and [[custom prompts|Chat Template]] can pull sheet content with placeholders:

- `{{char.sheet}}` — the character's entire sheet
- `{{char.section_key}}` — one section
- `{{char.section_key.field_key}}` — a single field
- The `{{user.…}}` equivalents read your persona's sheet (see [[User Character Sheet]]), and `{{character.…}}` works as a longer spelling of `{{char.…}}`

We usually inject `{{char.sheet}}` into a Character Context section of the template so the model always knows current stats. If a placeholder shows up unreplaced in the [[Debugging]] view, the key didn't match — hover the field in fill mode and copy the exact placeholder from there.

---

## Letting the AI Keep the Sheet

Placeholders are one-way: the model reads, you update. If you'd rather the AI track HP and loot itself, enable **Read Character Sheet** and **Update Character Sheet** under Tools in the [[Chat Template]]. Its changes land in the chat's values, same as when you fill the sheet from the Participants panel (see [Filling the Sheet](#filling-the-sheet)). We still keep `{{char.sheet}}` in the prompt alongside the tools; it saves the model a lookup for the common case.
