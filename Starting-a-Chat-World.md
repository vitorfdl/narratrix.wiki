# Chat / Worlds

NarratrixAI’s Chat / Worlds is where you roleplay, plan scenes, and run campaigns. A “chat” can be a simple one‑to‑one conversation with a character or a full world with multiple participants, chapters, and prompts. As development continues, more world‑building features will land here.

> Tip  
> Press Ctrl+T to create a new chat. Press Ctrl+W to close the current chat and return to it later.

<p align="center">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/e5887a31-b38a-4e31-bbbb-93b8004534f4" />
</p>


## Prerequisites

Before creating your first session, make sure you have:
- Integrated a model in NarratrixAI
- Created at least one character

Then click Create New Chat to start a blank session.

---

## Getting Started

Once you create a chat, configure these panels first:

1. [[Chat Template]] — required to start chatting. Pick your model, format (e.g., Basic Chat Experience), and set context size, response length, and other inference fields. Attach lorebooks if needed.
2. [[Participants]] — add at least one [[character|Setting Up Characters]] participant who can reply to you.
3. Optionally, configure a [[Chapter|Chapters]] for your session.
4. Optionally, configure the [[User Character Sheet]] to impersonate a character as your persona.

From there, type your first message in Generate and click Send. Use the quick buttons to:
- Impersonate a character for the next message
- Create summaries and breakpoints
- Rework a response if it misses the tone or detail you need

> If something doesn't work properly, use the [[Debugging]] Tool to visualize LLM's details by pressing **CTRL + `** in your keyboard

---

## Chat Sidebar

When you unpin a panel, it moves to the chat’s sidebar for quick access. Use this to keep the canvas clean while keeping important tools one click away.

---

## Tabs
You can keep multiple chats open in the Chat/World tabs.
- You can drag and drop the table to move its position.
- Right-click a tab to rename, duplicate, or delete it.
- Click the `+` button to add a new tab or reopen an existing one.

---

## Panels

Chat / Worlds uses a movable, resizable grid of panels. You can dock panels anywhere or unpin them to the chat sidebar.

- [[Chat Template]]: The core configuration for how the model responds (context size, response length, lorebook budget, format, inference settings).
- [[Messages]]: Shows all user, assistant, and system messages in the session.
- [[Generate and Quick Actions]]: Your compose area. Type messages, trigger actions, and use quick buttons like Impersonate or Summary.
- [[Participants]]: Lists all participants in the chat/world. Add or remove participants and trigger specific participant replies.
- [[User Character Sheet]]: Lets you impersonate an existing character to speak as that persona. Future versions will add inventory and more per‑character controls.
- [[Chapters]]: Breaks the session into segments with distinct context. Chapters can inject scenario prompts into the Chat Template to shift tone, rules, or location.
- [[Expressions]]: Dynamically shows an image for the most recent character response. Requires the character to have Expressions configured.

> Note  
> The position of your panels are shared across all your Chat/Worlds.