# JavaScript Node

The JavaScript node runs custom code inside an agent workflow. Use it to transform data, query or modify chats, characters, and lorebooks, perform calculations, or expose logic as a tool the AI can call mid-conversation.

Every script runs as an **async function** — you can use `await` freely. Your script must `return` a value to produce output. If you return nothing, the output is an empty string.

```js
const messages = await stores.chat.fetchChatMessages();
return messages.length;
```

> **Always `await` async calls.** All `stores.*` functions return Promises. Forgetting `await` means your script continues before the data arrives.

---

## Modes

The JavaScript node operates in one of two modes. Choose the one that matches how you want the code to run.

### Script Mode

Your code runs immediately when the workflow reaches the node. The `return` value becomes the output passed to the next connected node.

**When to use it:**

- Transform or filter data passing through the workflow
- Fetch or modify chat messages, character data, or lorebook entries
- Perform calculations whose result drives a downstream node

### Tool Mode

Your code is exposed as a callable tool for an Agent node. The AI decides when to invoke it and passes arguments that match the **Input Schema** you define. The `return` value is sent back to the AI as the tool result.

**When to use it:**

- Let the AI roll dice or run game mechanics
- Give the AI the ability to look up character details on demand
- Allow the AI to create or update data in response to the story

> **Return a string from Tool mode.** The AI receives your return value as text. Use `utils.jsonStringify()` when returning structured data.

---

## The `input` Variable

`input` carries data from the nodes connected upstream.

| Scenario | What `input` contains |
|---|---|
| **Single connection** | The raw value from that node (a string, an array, etc.) |
| **Multiple connections** | An object with named keys derived from each source handle |
| **No connection** | `undefined` |

```js
// Single connection
console.log(input); // e.g. "Hello!"

// Multiple connections
console.log(input.chatHistory);   // array of messages
console.log(input.participantId); // a character ID string
```

### Input Schema (Tool Mode only)

When the node is in **Tool** mode, you define an Input Schema that tells the AI what parameters your script accepts. Each field in the schema becomes a property of the `input` object.

You can set types (`string`, `number`, `boolean`), descriptions, and default values. The schema **title** becomes the tool's name in the AI's tool list.

```js
// Schema defines: "attribute" (number), "difficulty" (number), "modifier" (number)
const { attribute = 10, difficulty = 15, modifier = 0 } = input ?? {};

const roll = Math.floor(Math.random() * 20) + 1;
const total = roll + Math.floor((attribute - 10) / 2) + modifier;

return utils.jsonStringify({
  roll,
  total,
  success: total >= difficulty,
  result: total >= difficulty ? "Success" : "Failure",
});
```

---

## Connecting Nodes

The JavaScript node has one input handle that accepts **any** data type.

- Connect a single node's output to pass its value directly as `input`.
- Connect **multiple** nodes to the same input handle and `input` becomes an object with named keys (e.g. `input.chatHistory`, `input.participantId`).

---

## `stores` — Data Access API

The `stores` object gives you read and write access to all of Narratrix's data, organized into four sub-stores. All functions automatically scope to the current profile — you never need to pass a profile ID.

### `stores.chat`

Interact with chats, messages, chapters, memories, and participants.

#### Messages

| Function | Description |
|---|---|
| `fetchChatMessages(chatId?, chapterId?)` | Returns the message array for the active (or specified) chat and chapter. |
| `addChatMessage(params)` | Adds a new message to the current chat. |
| `updateChatMessage(messageId, params)` | Updates an existing message. |
| `deleteChatMessage(messageId)` | Deletes a message by ID. |

<details>
<summary><strong>Message object shape</strong></summary>

| Field | Type | Notes |
|---|---|---|
| `chat_id` | string | The chat this message belongs to |
| `chapter_id` | string | The chapter this message belongs to |
| `character_id` | string \| null | `null` for user messages |
| `type` | `"user"` \| `"character"` \| `"system"` | The message role |
| `messages` | string[] | Array of message variants (usually one entry) |
| `message_index` | number | Which variant is currently shown |
| `position` | number | Ordering within the chapter (100, 200, 300…) |
| `disabled` | boolean | Whether the message is excluded from context |

</details>

```js
// Fetch and inspect
const messages = await stores.chat.fetchChatMessages();
console.log(`Total messages: ${messages.length}`);

// Add a system message
await stores.chat.addChatMessage({
  type: "system",
  messages: ["The weather turns stormy."],
});

// Edit the last user message
const userMsgs = messages.filter(m => m.type === "user");
const last = userMsgs.at(-1);
if (last) {
  await stores.chat.updateChatMessage(last.id, {
    messages: ["Updated message text"],
  });
}

// Delete all disabled messages
for (const msg of messages.filter(m => m.disabled)) {
  await stores.chat.deleteChatMessage(msg.id);
}
```

#### Chapters

| Function | Description |
|---|---|
| `fetchChatChapters(chatId)` | Returns all chapters for a chat. |
| `addChatChapter(params)` | Creates a new chapter in the current chat. |
| `updateChatChapter(chapterId, params)` | Updates a chapter's title, scenario, instructions, or start message. |
| `duplicateChatChapter(chapterId)` | Copies a chapter (including messages) and makes it the active chapter. |
| `deleteChatChapter(chapterId)` | Deletes a chapter. Cannot delete the only remaining chapter. |
| `switchChatChapter(chapterId)` | Makes an existing chapter the active chapter. |

<details>
<summary><strong>Chapter object shape</strong></summary>

| Field | Type | Notes |
|---|---|---|
| `title` | string | Display name |
| `sequence` | number | Order within the chat |
| `scenario` | string \| null | Scene-setting text |
| `instructions` | string \| null | Persistent instructions |
| `start_message` | string \| null | Intro message shown at chapter start |

</details>

```js
const chapters = await stores.chat.fetchChatChapters(input);
return chapters.map(c => `${c.sequence}. ${c.title}`).join("\n");

await stores.chat.addChatChapter({
  title: "Act 2",
  scenario: "The heroes arrive at the castle.",
});
```

#### Short-Term Memory

| Function | Description |
|---|---|
| `updateShortMemory(role, content)` | Writes a note to short-term memory for the given role. |
| `getShortMemoryContent(role)` | Returns the current short-term memory content for the given role. |

```js
await stores.chat.updateShortMemory("user", "The player chose to ally with the bandits.");
return stores.chat.getShortMemoryContent("user");
```

#### Participants & Chat Management

| Function | Description |
|---|---|
| `addParticipant(participant)` | Adds a participant to the current chat. |
| `removeParticipant(participantId)` | Removes a participant by ID. |
| `updateParticipant(participantId, data)` | Updates a participant's data. |
| `toggleParticipantEnabled(participantId)` | Enables or disables a participant. |
| `fetchChatList()` | Returns an array of `{ id, name }` for all chats. |
| `setSelectedChatById(id)` | Switches the active chat. |
| `updateSelectedChat(data)` | Updates the current chat's settings. |
| `createChat(params)` | Creates a new chat. |
| `deleteChat(id)` | Deletes a chat and all its data. |

---

### `stores.characters`

Read and write character data.

| Function | Description |
|---|---|
| `getCharacterById(id)` | Returns the character object, or `null` if not found. |
| `fetchCharacters(filter?)` | Loads characters into memory. Optional filter: `{ type?, name?, page?, limit? }`. Does not return the list directly — use `getCharacterById` for individual lookups. |
| `updateCharacter(id, data)` | Partially updates a character's fields. |
| `createCharacter(data)` | Creates a new character. |
| `deleteCharacter(id)` | Permanently deletes a character. |

<details>
<summary><strong>Character object shape (key fields)</strong></summary>

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `name` | string | |
| `type` | `"character"` | |
| `lorebook_id` | string \| null | Linked lorebook, if any |
| `avatar_path` | string \| null | Path to the avatar image |
| `custom.personality` | string \| null | Free-form personality text |
| `tags` | string[] | |
| `expressions` | array | List of expressions with image paths |

</details>

```js
const character = await stores.characters.getCharacterById(String(input));
if (!character) return "Character not found";
return character.custom?.personality ?? "No personality set";
```

---

### `stores.lorebook`

Read and write lorebooks and their entries.

| Function | Description |
|---|---|
| `loadLorebooks()` | Loads all lorebooks for the current profile. |
| `loadLorebookEntries(lorebookId)` | Loads and returns all entries for a specific lorebook. |
| `createLorebook(params)` | Creates a new lorebook. |
| `updateLorebook(id, params)` | Updates a lorebook's settings. |
| `deleteLorebook(id)` | Deletes a lorebook. |
| `createLorebookEntry(params)` | Adds a new entry to a lorebook. |
| `updateLorebookEntry(id, params)` | Updates an existing entry. |
| `deleteLorebookEntry(id, lorebookId)` | Deletes an entry by ID. |

<details>
<summary><strong>Lorebook entry object shape (key fields)</strong></summary>

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `lorebook_id` | string | Parent lorebook |
| `comment` | string | Entry title / internal label |
| `content` | string | The text injected into context |
| `keywords` | string[] | Trigger keywords |
| `enabled` | boolean | Whether this entry is active |
| `constant` | boolean | If `true`, always injected regardless of keywords |
| `priority` | number | Higher priority entries are preferred when space is limited |
| `insertion_type` | string | `"lorebook_top"`, `"lorebook_bottom"`, `"user"`, or `"assistant"` |

</details>

```js
const character = await stores.characters.getCharacterById(String(input));
if (!character?.lorebook_id) return "No lorebook found";

await stores.lorebook.createLorebookEntry({
  lorebook_id: character.lorebook_id,
  comment: "New clue",
  content: "The key is hidden under the floorboard.",
  keywords: ["key", "floorboard"],
  enabled: true,
});

return "Entry added!";
```

---

### `stores.models`

Access and manage AI model configurations.

| Function | Description |
|---|---|
| `fetchModels(filter?)` | Loads all models. Optional filter by `profile_id` or `type`. |
| `getModelById(id)` | Returns a model object by ID, or `null`. |
| `getModelsByProfileGroupedByType(profileId)` | Returns models grouped by type (`chat`, `image`, etc.). |
| `createModel(params)` | Creates a new model configuration. |
| `updateModel(id, data)` | Updates a model's settings. |
| `deleteModel(id)` | Deletes a model configuration. |

---

## `utils` — Helper Functions

| Function | Description |
|---|---|
| `utils.delay(ms)` | Pauses execution for `ms` milliseconds. Returns a Promise. |
| `utils.jsonParse(text)` | Parses a JSON string safely. Returns `null` on failure — never throws. |
| `utils.jsonStringify(value)` | Serializes a value to a JSON string. |

```js
await utils.delay(1000);

const data = utils.jsonParse(input);
if (!data) return "Invalid JSON received";

return utils.jsonStringify({ roll: 17, success: true });
```

---

## `console` — Debugging

Log messages that appear in the **Chat Live Inspector** panel (Logs tab). These do **not** print to your browser or system console.

| Function | Output |
|---|---|
| `console.log(...values)` | Standard log |
| `console.warn(...values)` | Prefixed with `[WARN]` |
| `console.error(...values)` | Prefixed with `[ERROR]` |
| `console.info(...values)` | Prefixed with `[INFO]` |

Objects are automatically serialized to JSON in the log output.

```js
console.log("input received:", input);
console.warn("Character not found, using fallback");
console.error("Something went wrong:", error.message);
```

---

## Examples

### Log and pass through the current input

```js
console.log("input:", input);
return input;
```

### Get a character's personality

```js
// Connect: Trigger → Participant ID → this node
const character = await stores.characters.getCharacterById(String(input));
if (!character) return "Character not found";
return character.custom?.personality ?? "";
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

### Add a lorebook entry from a participant

```js
// Connect: Trigger → Participant ID → this node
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

### Dice roll tool (Tool Mode)

Define an input schema with `attribute`, `difficulty`, and `modifier` fields.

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

- **Script mode output is coerced to a string.** If you return an object, it is automatically JSON-serialized before reaching the next node.
- **Use the Snippets button** in the code editor to insert ready-made examples you can customize.
- **Use the Logs tab to debug.** `console.log()` output appears in the Chat Live Inspector, so you can inspect exactly what your script receives and produces.