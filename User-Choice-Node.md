
The **User Choice** node pauses the workflow and presents the user with a set of options to choose from. It has two modes: **Script** (pauses the workflow directly) and **Tool** (lets the AI decide when to ask).

## Modes

### Script Mode

The workflow pauses at this node and shows a selection popup to the user. Once the user picks an option, the selected value flows to the next connected node.

<p align="center">
<img width="450" alt="image" src="https://github.com/user-attachments/assets/7b329f62-db8a-40a8-b01b-e8b878e6031b" />
</p>

**Inputs (Script mode):**

| Input | Type | Required | Description |
|-------|------|----------|-------------|
| **Prompt** | String | No | The question to show the user. Overrides the default prompt in config. |
| **Choices (JSON Array)** | String | No | A JSON string of choices. Overrides the default choices in config. |

**Output (Script mode):**

| Output | Description |
|--------|-------------|
| **Selected Choice** | The value the user selected. |

### Tool Mode

Instead of pausing immediately, the node exposes itself as a callable **tool** for an LLM Agent. The AI decides when to invoke it, supplying its own prompt and choices dynamically.

> Tip  
> You don't need an agent just to let the chat's AI ask you questions. The same ability is built into the [[Chat Template]] as **Ask the User** under Tools; tick it and you're done. We use that for plain roleplay and only reach for this node when the answer has to feed later nodes in a workflow.

**Output (Tool mode):**

| Output | Description |
|--------|-------------|
| **Toolset** | A tool definition that can be connected to an LLM Agent's Toolset input. |

## Configuration

Click the settings icon to configure:

- **Mode** — Script or Tool.
- **Default Prompt** (Script mode) — The question shown to the user if no Prompt input is connected.
- **Default Choices** (Script mode) — The options presented if no Choices input is connected. Add, remove, and reorder options.
- **Tool Name** (Tool mode) — The name the AI sees for this tool (e.g., `userChoice`).
- **Tool Description** (Tool mode) — Explains to the AI what this tool does and when to call it.
- **Timeout** — How long to wait for the user to respond (0 = wait forever). If the timeout expires, the choice is cancelled.

## Choices Format (Script Mode Input)

When connecting a string to the Choices input, provide a JSON array in one of these formats:

**Simple strings:**
```json
["Option A", "Option B", "Option C"]
```

**Label/value pairs:**
```json
[{"label": "Go left", "value": "left"}, {"label": "Go right", "value": "right"}]
```

## Tips

- **Script mode** is great for interactive agents where you want the user to make decisions at specific points in the workflow.
- **Tool mode** lets the AI decide when a choice is needed — useful for RPG-style interactions where the AI might want to offer options during conversation.
- **The timeout** prevents workflows from getting stuck. If the user walks away, the workflow can cancel gracefully.
- **A sound notification** plays when the choice popup appears (if enabled in your profile settings).
