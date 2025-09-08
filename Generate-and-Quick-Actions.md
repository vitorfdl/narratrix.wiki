# Generation

The Generation panel is your main input area. Type a message and press your configured send shortcut (set in [[Settings]]) to post as the user. NarratrixAI immediately applies the active [[Chat Template]]: it composes the final prompt with your [[Prompt Format Template]], [[Lorebooks]], and inference parameters, then sends it to the selected model.

> Tip  
> Press the `Up Arrow` when the input is empty to cycle through your input history.

The bottom bar shows your Quick Actions. These are global across chats. Right‑click any action to edit or delete it. Clicking an action runs its configured prompt immediately using its assigned template and output type.

> Tip  
> Create a Quick Action that posts “as a participant” if you want to speak as another character without switching roles manually.

<p align="center">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/37ee604e-18fb-4979-be27-6f9c6e8a5bee" />
</p>

---

## Creating a Quick Action

1. Click the + button in the Generation bar.  
2. Enter an Action Name and choose an icon.  
3. Pick an Output Type (how the model’s result should be delivered).  
4. Write the User Prompt that instructs the model.  
   - Use `{{input}}` to inject your current Generation text.  
5. Select a [[Chat Template]] for the action (model, format, lore, limits).  
   - Optionally set a System Prompt Override to keep the same template but swap only the system prompt.  
6. Click Save.

Use the action to run fast utilities (summaries, rewrites, commands) without changing your main chat flow.

<p align="center">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/2a0fdc7b-94e6-4a76-9225-7382cb0c965d" />
</p>

---

## Output Types

Choose how the LLM’s response is delivered when the action runs.

| Output Type | What happens | Typical use |
|---|---|---|
| Stream to Generation Input | Streams output into the input box instead of posting a message. | Drafting text, rewrite suggestions, code generation you’ll edit before sending. |
| Stream as User | Posts the result directly as a user message in the chat. | Commands, narrative beats where you speak in first person. |
| Stream as Participant | Posts as the next speaking participant (auto‑selected). You can post as a New Message or Swap the Last message if it’s from the same participant. | Let an NPC/Character respond using a specialized template. |

---

## User Prompt and Input

Quick Actions send a private User Prompt to the model. It is not added to the chat transcript. These actions support extra placeholders:

| Placeholder | Meaning |
|---|---|
| `{{input}}` | The current text in the Generation input box at the moment you click the action. |
| `{{character.message}}` | The most recent message from the active participant in the chat history. |
| `{{user.message}}` | The most recent user message in the chat history. |

Combine these with standard placeholders from [[Text Placeholders]] and context values from [[Chapters]], [[Characters|Setting Up Characters]], and your [[Prompt Format Template]].

Example (rewrite utility):
- User Prompt: “Rewrite the following in a concise, professional tone. Return only the revised text: {{input}}”
- Output Type: Stream to Generation Input

---

## Working With Chat Templates

- Each Quick Action can use a different [[Chat Template]] than the main chat. This lets you run tools with strict parameters (low temperature, tight Response Length) while keeping your story template creative.  
- Use System Prompt Override for small variants without cloning templates (e.g., “Write only bullet points”).  
- Debug actions with the [[Debugging Tool]] to inspect Payload, Parameters, and the raw Response.