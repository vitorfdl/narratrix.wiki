
**\`input\` variable** 

The value of \`input\` depends on how many nodes are connected:

- **No connections** — \`undefined\`
- **Single connection** — the raw value from that node (e.g. a string, array of messages, or an ID)
- **Multiple connections** — a named object with one key per connected node:

| Source handle | Key in \`input\` |
|---------------|-----------------|
| Chat History → Chat History | \`chatHistory\` |
| Trigger → Chat ID | \`chatId\` |
| Trigger → Participant ID | \`participantId\` |
| Any text/string output | \`text\` |
| Any toolset output | \`toolset\` |

If two nodes produce the same key, the values are collected into an array.

---

**\`stores.chat\`**
- \`fetchChatMessages(chatId?, chapterId?)\`
- \`addChatMessage({ content, role, ... })\`
- \`deleteChatMessage(messageId)\`
- \`fetchChatList(profileId)\`

**\`stores.characters\`**
- \`getCharacterById(id)\`
- \`createCharacter(data)\`
- \`updateCharacter(profileId, id, data)\`
- \`deleteCharacter(id)\`
- \`fetchCharacters(profileId)\`

**\`stores.lorebook\`**
- \`loadLorebooks(profileId)\`
- \`createLorebook(data)\` / \`deleteLorebook(id)\`
- \`createLorebookEntry(data)\` / \`deleteLorebookEntry(profileId, id, lorebookId)\`

---

**\`utils\`**

| Function | Returns |
|----------|---------|
| \`utils.delay(ms)\` | \`Promise<void>\` |
| \`utils.jsonParse(text)\` | \`unknown \\| null\` |
| \`utils.jsonStringify(value)\` | \`string\` |