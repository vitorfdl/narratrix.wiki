Use the Participants panel to assemble who is present in a Chat / World: your User, one or more [[Characters|Characters]], and optional [[Agents]]. This controls who can speak, who can be addressed by placeholders, and who auto‑responds when you post a message.

- Your User is always present and cannot be removed.
- Click the + icon to add characters or agents from your library.
- Click a participant’s avatar to open the editor and update that character or agent.

> Tip  
> You can trigger a single participant to speak by clicking the Play button on their row.

<p align="center">
<img width="440" alt="image" src="https://github.com/user-attachments/assets/86ca50a4-06d1-4326-b8c4-a5b4e3b904fe" />
</p>

---

## Enabling and Disabling Participants

Each participant has an enable toggle:
- Enabled: participates in automatic turns and appears in placeholders like `{{groups}}` and lists used by your [[Prompt Format Template]] or [[Text Placeholders]].
- Disabled: does not auto‑respond and is hidden from group placeholders, which keeps prompts clean when a character is “off stage.”

Use this to stage scenes, pause an NPC, or temporarily remove an agent from decision loops.

---

## Automatic Responses

When you send a message from the [[Generation]] panel:
- NarratrixAI triggers participants in the order shown in the panel (top to bottom).
- Each enabled Character or Agent generates one turn using the active [[Chat Template]] and its model settings.
- You can reorder participants to control who speaks first.

Manual override:
- Click the Play button on a participant to force a response without advancing others.
- Combine with disabled state for one‑off reactions.

---

## Adding Participants

1. Open the Participants panel.  
2. Click the + button to open the selector.  
3. Choose from All, Characters, or Agents.  
4. The selected participant appears in the list with controls to enable/disable, delete, and trigger Play.

Behind the scenes:
- Characters use their own persona, [[Expressions]] pack, and any linked [[Lorebooks]].
- Agents can run specialized logic (rules, tools) when enabled.

---

## Placeholders and Templates

Participants affect several template features:
- `{{groups}}`, `{{participants}}`, or character‑scoped placeholders resolve based on enabled entries.
- The order of participants can influence formatting sections in your [[Prompt Format Template]] such as “Current Cast.”
- Quick Actions configured to “Stream as Participant” will post as the next speaking participant or swap the last message from that same participant. See [[Generation|Generate and Quick Actions]] for Output Types.

---

## Settings and Roadmap

A Settings panel for Participants is in development. Planned capabilities:
- Configure how Automatic Responses are sequenced (round‑robin, priority, or conditional).  
- Agent-controlled casting: let an Agent invite or dismiss characters dynamically from a predefined roster.  
- Multiplayer: mark a Chat / World joinable so other user players can participate with their own User characters.