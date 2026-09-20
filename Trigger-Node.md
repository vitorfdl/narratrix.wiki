Every agent workflow must have a **Trigger** node. It defines *when* your agent runs and provides basic context (like which participant or chat triggered it) to downstream nodes.

## Outputs

| Output | Description |
|--------|-------------|
| **Participant ID** | The ID of the participant related to the trigger event. What this refers to depends on the trigger type (see below). |
| **Chat ID** | The ID of the chat where the event occurred. |

A **Tool** trigger has its own outputs — see [Tool](#tool) below.

## Trigger Types

Click the settings icon on the Trigger node to choose when your agent fires.

<!-- IMAGE: Screenshot of the Trigger configuration dialog showing the grouped trigger type list with timing badges (Before/After/Manual/etc.) visible. -->

### Tool

| Type | When it fires | Outputs |
|------|--------------|---------|
| **Tool** | Whenever the chat's AI decides to call it while writing a reply. | One output per parameter you define, plus Chat ID. |

A Tool agent doesn't sit in the participant list waiting for its turn. It becomes an ability the model can call on demand, and you attach it to a chat from the [[Tools picker|Chat Template]]. We reach for this when we want the AI to look something up or run a check in the middle of a sentence rather than at a fixed moment in the round.

Setting one up:

1. Pick **Tool** in the Trigger config, then click **Define Tool**.
2. Give it a **title** and **description**. The title is the name the AI sees; the description tells it when to call the tool, so write it the way you'd brief a player: "Look up a location in the campaign atlas. Call it when the party travels somewhere new."
3. Add your **parameters**. Each one becomes an output on the Trigger node, filled with whatever the AI supplies when it calls the tool.
4. Wire the workflow as usual and end it with a **Tool Response** node. Whatever you connect to its Result input is sent back to the AI, which then continues its reply.

<!-- IMAGE: Screenshot of a Tool trigger with two parameter outputs wired into a Javascript node, ending in a Tool Response node. -->

Things we tripped over the first time:

- **[[Chat Message Node]]s do nothing in a Tool agent.** The AI is already mid-reply; a tool returns data, it doesn't post. Use Tool Response instead.
- **Only the first Tool Response counts.** Keep one per agent.
- Tool agents live under the **Tools** filter on the [[Agents page|Setting Up Agents]].

### Flow Control

| Type | When it fires | Participant ID gives you |
|------|--------------|--------------------------|
| **Manual** | When it's the agent's turn in participant order, or when you click the run button in the Participants panel. | The agent's own participant ID. |
| **After All Participants** | Once every participant has finished their messages for the round. | *(No participant output)* |
| **Every X Messages** | After every N messages in the chat (from anyone). You set the count in the config. | The agent's own participant ID. |

### User Messages

| Type | When it fires | Participant ID gives you |
|------|--------------|--------------------------|
| **After User Message** | Right after the user sends a message, before characters respond. | The user's persona character ID. |
| **Before User Message** | Before the user's message is created. **Blocks the chat** until the workflow finishes. | The user's persona character ID. |

### Character Messages

| Type | When it fires | Participant ID gives you |
|------|--------------|--------------------------|
| **After Character Message** | After a character finishes generating their response. | The character's participant ID. |
| **Before Character Message** | Before a character starts generating. **Blocks that character's generation** until complete. | The character's participant ID. |

### Any Message

| Type | When it fires | Participant ID gives you |
|------|--------------|--------------------------|
| **After Any Message** | After any user or character message is created. | The participant who sent the message. |
| **Before Any Message** | Before any message is created. **Blocks the chat** until complete. | The participant who is about to send. |

## Important Notes

- **"Before" triggers are blocking** — the chat pauses until your workflow finishes. Keep these fast or the user will notice a delay.
- **Manual triggers** work like characters in participant order. The agent takes its "turn" when reached.
- **Every X Messages** uses a counter that increments on every message. Once the threshold is hit, it fires and resets the counter.
- An agent always needs exactly one Trigger node, but it doesn't need to be connected to anything — it can stand alone while other nodes run independently.

## Common Patterns

- **Manual + Chat Message**: The agent acts like a character, generating and posting a response when it's their turn.
- **After User Message + Prompt Injection**: The agent injects context or instructions after the user speaks, before characters generate.
- **Every X Messages + JavaScript**: Periodic cleanup or summary tasks that run on a schedule.
- **Tool + JavaScript + Tool Response**: A lookup or rules check the AI can run whenever it needs one, like consulting a [[lorebook|Lorebooks]] or resolving a skill roll against a [[character sheet|Character Sheets]].
