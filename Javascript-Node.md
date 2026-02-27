Run custom code inside an agent workflow. Use it to transform data, query or modify your chats, characters, and lorebooks, perform calculations, or expose logic as a tool the AI can call mid-conversation.

Every script runs as an **async function** — you can use `await` freely. Your script must `return` a value to produce output. If you return nothing, the output is an empty string.

```js
const messages = await stores.chat.fetchChatMessages();
return messages.length;
```

> **Always `await` store calls.** All `stores.*` functions return Promises. Forgetting `await` means your script continues before data arrives.

---

## Modes

| Mode | How it runs | `input` comes from | Output goes to |
|---|---|---|---|
| **Script** | Runs immediately when the workflow reaches it | Connected upstream nodes | The next connected node |
| **Tool** | Exposed as a callable tool for an Agent node | The AI, based on your Input Schema | Back to the AI as the tool result |

**Script mode** is for transforming data, fetching or modifying records, and driving downstream nodes with calculated results.

**Tool mode** lets the AI decide when to call your code — useful for dice rolls, lookups, or creating data in response to the story. Define an **Input Schema** (with types, descriptions, and defaults) so the AI knows what arguments to pass. The schema title becomes the tool name in the AI's tool list.

> **Tool mode:** Always return a string. Use `utils.jsonStringify()` to convert objects so the AI can read them.

---

## Input

The `input` variable holds data flowing into the node.

| Scenario | `input` value |
|---|---|
| Single connection | The raw value from that node (string, array, etc.) |
| Multiple connections | An object with named keys (e.g. `input.chatHistory`, `input.participantId`) |
| No connection | `undefined` |
| Tool mode | An object matching your Input Schema fields |

You can connect **any** node's output to the JavaScript node's single input handle, and you can connect **multiple** nodes to it.

---

## API Reference

Four built-in objects are available in every script: `input`, `stores`, `utils`, and `console`.

### `stores.chat`

Interact with chats, messages, chapters, memories, and participants. All functions apply to the current profile automatically.

#### Messages

| Function | Description |
|---|---|
| `fetchChatMessages(chatId?, chapterId?)` | Returns messages for the active (or specified) chat and chapter. |
| `addChatMessage(params)` | Adds a message to the current chat. |
| `updateChatMessage(messageId, params)` | Updates an existing message. |
| `deleteChatMessage(messageId)` | Deletes a message. |

**Message object shape:**

| Field | Type | Notes |
|---|---|---|
| `chat_id` | string | |
| `chapter_id` | string | |
| `character_id` | string \| null | `null` for user messages |
| `type` | `"user"` \| `"character"` \| `"system"` | |
| `messages` | string[] | Array of variants (usually one entry) |
| `message_index` | number | Currently shown variant |
| `position` | number | Order within the chapter (100, 200, 300…) |
| `disabled` | boolean | Excluded from context when `true` |

#### Chapters

| Function | Description |
|---|---|
| `fetchChatChapters(chatId)` | Returns all chapters for a chat. |
| `addChatChapter(params)` | Creates a new chapter. |
| `updateChatChapter(chapterId, params)` | Updates title, scenario, instructions, or start message. |
| `duplicateChatChapter(chapterId)` | Copies a chapter (with messages) and makes it active. |
| `deleteChatChapter(chapterId)` | Deletes a chapter (cannot delete the only one). |
| `switchChatChapter(chapterId)` | Makes an existing chapter active. |

**Chapter object shape:**

| Field | Type | Notes |
|---|---|---|
| `title` | string | Display name |
| `sequence` | number | Order within the chat |
| `scenario` | string \| null | Scene-setting text |
| `instructions` | string \| null | Persistent instructions |
| `start_message` | string \| null | Intro message at chapter start |

#### Participants & Chat Management

| Function | Description |
|---|---|
| `addParticipant(participant)` | Adds a participant to the current chat. |
| `removeParticipant(participantId)` | Removes a participant. |
| `updateParticipant(participantId, data)` | Updates participant data. |
| `toggleParticipantEnabled(participantId)` | Toggles a participant on/off. |
| `fetchChatList()` | Returns `{ id, name }[]` for all chats. |
| `setSelectedChatById(id)` | Switches the active chat. |
| `updateSelectedChat(data)` | Updates current chat settings. |
| `createChat(params)` | Creates a new chat. |
| `deleteChat(id)` | Deletes a chat and all its data. |

#### Short-Term Memory

| Function | Description |
|---|---|
| `updateShortMemory(role, content)` | Writes a memory note. |
| `getShortMemoryContent(role)` | Reads memory content back. |

---

### `stores.characters`

| Function | Description |
|---|---|
| `getCharacterById(id)` | Returns the character object, or `null`. |
| `fetchCharacters(filter?)` | Loads characters into memory. Filter: `{ type?, name?, page?, limit? }`. Does **not** return the list directly — use `getCharacterById` for lookups. |
| `updateCharacter(id, data)` | Partially updates a character. |
| `createCharacter(data)` | Creates a new character. |
| `deleteCharacter(id)` | Permanently deletes a character. |

**Character object shape (key fields):**

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `name` | string | |
| `type` | `"character"` | |
| `lorebook_id` | string \| null | Linked lorebook |
| `avatar_path` | string \| null | |
| `custom.personality` | string \| null | Free-form personality text |
| `tags` | string[] | |
| `expressions` | array | List of expressions with image paths |

---

### `stores.lorebook`

| Function | Description |
|---|---|
| `loadLorebooks()` | Loads all lorebooks for the current profile. |
| `loadLorebookEntries(lorebookId)` | Returns all entries for a lorebook. |
| `createLorebook(params)` | Creates a new lorebook. |
| `updateLorebook(id, params)` | Updates lorebook settings. |
| `deleteLorebook(id)` | Deletes a lorebook. |
| `createLorebookEntry(params)` | Adds an entry to a lorebook. |
| `updateLorebookEntry(id, params)` | Updates an entry. |
| `deleteLorebookEntry(id, lorebookId)` | Deletes an entry. |

**Lorebook entry object shape (key fields):**

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `lorebook_id` | string | Parent lorebook |
| `comment` | string | Title / internal label |
| `content` | string | Text injected into context |
| `keywords` | string[] | Trigger keywords |
| `enabled` | boolean | Whether this entry is active |
| `constant` | boolean | Always injected regardless of keywords |
| `priority` | number | Higher = preferred when space is limited |
| `insertion_type` | string | `"lorebook_top"`, `"lorebook_bottom"`, `"user"`, or `"assistant"` |

---

### `stores.models`

| Function | Description |
|---|---|
| `fetchModels(filter?)` | Loads all models. Optional filter by `profile_id` or `type`. |
| `getModelById(id)` | Returns a model object, or `null`. |
| `getModelsByProfileGroupedByType(profileId)` | Returns models grouped by type (`chat`, `image`, etc.). |
| `createModel(params)` | Creates a new model configuration. |
| `updateModel(id, data)` | Updates a model's settings. |
| `deleteModel(id)` | Deletes a model configuration. |

---

### `utils`

| Function | Description |
|---|---|
| `utils.delay(ms)` | Pauses execution for `ms` milliseconds. |
| `utils.jsonParse(text)` | Parses JSON safely — returns `null` on failure (never throws). |
| `utils.jsonStringify(value)` | Serializes a value to a JSON string. |

---

### `console`

Log messages to the [[Chat Live Inspector|Debugging]] panel. Objects are auto-serialized to JSON.

| Function | Output |
|---|---|
| `console.log(...)` | Standard log |
| `console.warn(...)` | `[WARN]` prefix |
| `console.error(...)` | `[ERROR]` prefix |
| `console.info(...)` | `[INFO]` prefix |

> `console.log` inside the JavaScript node does **not** print to your browser or system console — it only appears in the Narratrix Logs tab.

---

## Examples

### Get a character's personality

```js
// Connect: Trigger → Participant ID → this node
const character = await stores.characters.getCharacterById(String(input));
if (!character) return "Character not found";
return character.custom?.personality ?? "";
```

### Add a lorebook entry from a character

```js
const character = await stores.characters.getCharacterById(String(input));
if (!character) return "Character not found";
if (!character.lorebook_id) return `"${character.name}" has no lorebook`;

await stores.lorebook.createLorebookEntry({
  lorebook_id: character.lorebook_id,
  comment: "New discovery",
  content: "The ancient ruins are located north of the village.",
  keywords: ["ruins", "north", "village"],
  enabled: true,
});

return "Entry added!";
```

### Filter and delete blank messages

```js
const messages = await stores.chat.fetchChatMessages();
const blank = messages.filter(m => !m.messages[m.message_index]?.trim());

for (const msg of blank) {
  await stores.chat.deleteChatMessage(msg.id);
}

return `Deleted ${blank.length} blank messages`;
```

### Update short-term memory

```js
await stores.chat.updateShortMemory("user", "The player chose to ally with the bandits.");
return stores.chat.getShortMemoryContent("user");
```

### Dice roll (Tool mode)

Define an Input Schema with `attribute` (number), `difficulty` (number), and `modifier` (number) fields.

```js
const { attribute = 10, difficulty = 15, modifier = 0 } = input ?? {};

const roll = Math.floor(Math.random() * 20) + 1;
const attrMod = Math.floor((attribute - 10) / 2);
const total = roll + attrMod + modifier;
const success = total >= difficulty;

return utils.jsonStringify({
  roll,
  attribute_modifier: attrMod,
  modifier,
  total,
  difficulty,
  success,
  result: success ? "Success" : "Failure",
});
```

---

## Tips

- **Use the Snippets button** in the code editor to insert ready-made examples you can customize.
- **Use the Logs tab to debug.** `console.log()` output appears in the Chat Debugger panel — inspect what your script receives and produces.
- **Script mode output is coerced to a string.** If you return an object, it is automatically JSON-serialized before being passed to the next node.