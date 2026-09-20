A Prompt Format Template is part of a [[Chat Template]]. It controls how NarratrixAI builds and post‑processes messages before sending them to the LLM. The template shapes the final prompt with your chosen structure, sections, separators, and optional reasoning wrappers. This lets you tune behavior per [[Model|Setting Up Models]] without rewriting chats.

When the LLM replies as a [[Character|Setting Up Characters]] or you trigger [[Quick Buttons|Generate and Quick Actions]], NarratrixAI formats the input and injects sections into the model’s System Prompt according to this template.

> Note  
> The UI includes (?) help markers for each field. This page focuses on how the pieces fit together, not every individual toggle.

<p align="center">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/42d44225-fd91-42bf-9ee0-820c44724558" />
</p>

---

## Text Cleanup

Rules here normalize the history before sending it to the model. Examples include trimming incomplete sequences, collapsing lines, and squashing consecutive user/assistant messages. Turn options on/off to balance cleanliness with fidelity of the original transcript.

---

## System Prompts

The System Prompt sets the model’s baseline behavior—tone, rules, and constraints. The model’s adherence depends on the provider, but a well‑written system prompt strongly guides replies.

### Sections

The template supports multiple sections that can be conditionally injected. You can enable/disable sections and drag to reorder them; their order appears in the final system prompt, separated by your Context Separator.

<p align="center">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/0612ec37-570b-42e0-8123-3a7bad494d3a" />
</p>


| Field               | Description                                                                                                   |
|---------------------|---------------------------------------------------------------------------------------------------------------|
| Context             | Always included.                                                                                               |
| Chapter Context     | Included when the active Chapter provides a scenario or instructions.                                          |
| Character Context   | Included when the speaking character has a Personality/Description.                                            |
| User-context        | Included when you have a [[User Character Sheet]] (speak-as-user).                                             |
| Character-memory    | Not yet available. Will include memory for the speaking character.                                             |
| User-memory         | Not yet available. Will include memory for the user character.                                                 |
| Lorebook-top        | Inserts [[Lorebooks]] content targeted to the “top” region.                                                    |
| Lorebook-bottom     | Inserts [[Lorebooks]] content targeted to the “bottom” region.                                                 |
| Custom Field        | Always available, free‑form content.                                                                           |

You can rename any section by clicking its title—useful for labeling house rules, content boundaries, or style guides.

### Placeholders

Sections support dynamic placeholders that NarratrixAI resolves at runtime. Common examples:
- `{{char}}` — character name
- `{{user}}` — user name or persona
- `{{char.personality}}` — character Personality / Description
- `{{chapter.title}}`, `{{chapter.scenario}}`, `{{chapter.instructions}}`
- `{{char.sheet}}`, `{{char.section_key}}`, `{{char.section_key.field_key}}` — content from the character's [[Character Sheets|Character Sheet]]; `{{user.…}}` reads your persona's sheet

See [[Text Placeholders]] for the full list.

---

## Separators

Separators define how sections and lore entries are joined.

- Context Separator — inserted between System Prompt sections.
- Lorebook Separator — inserted between [[Lorebooks]] entries.

Example

- Context: You’re the roleplay master.
- Character: Here are your character details: `{{char.personality}}`
- Context Separator: `\n---\n`

Final system prompt:

```
You’re the roleplay master.
---
Here are your character details: {{char.personality}}
```

> Tip  
> You can use `\n` for breaking lines.

---

## Miscellaneous: Reasoning

For models that natively support reasoning, NarratrixAI displays thinking separately. For others, you can emulate the behavior by setting a Prefix and Suffix (for example, `<think>` and `</think>`). The UI will sectionize everything between them in the [[Messages]] panel so the “thinking” block stays readable or can be hidden in the transcript.