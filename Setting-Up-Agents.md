Agents are the automation backbone of Narratrix. An agent is a visual workflow — a collection of **nodes** on a canvas that you wire together to make things happen automatically during a chat. Agents can generate AI responses, manage messages, inject prompts, run custom code, and more.

## How Agents Work

When you open the Agents page, you get a canvas where you can drag in nodes from the sidebar and connect them with wires.

<p align="center">
<img height="450" alt="image" align="center" src="https://github.com/user-attachments/assets/646e48e0-c09b-4fec-b4be-5a78d4d21980" />
</p>

**The key ideas:**

- **Nodes** are the building blocks. Each node does one thing — fetch chat history, call an LLM, post a message, etc.
- **Connections** (wires) pass data between nodes. When you connect one node's output to another node's input, the first node runs before the second, and its result flows into it.
- **Unconnected nodes run in parallel.** If two nodes have no wires between them, they run at the same time. Only connected nodes wait for each other.
- **Every agent needs a Trigger node.** The Trigger tells Narratrix *when* to run this workflow — after a user message, before a character responds, on a timer, etc.

## Creating an Agent

1. Go to the **Agents** page from the sidebar.
2. Click the **+** button to create a new agent.
3. Give your agent a name.
4. Drag a **Trigger** node from the sidebar onto the canvas — this is required.
5. Add other nodes as needed and wire them together.

## How Execution Works

When a trigger fires, Narratrix looks at your workflow and figures out the order to run things:

1. Nodes with **no incoming connections** run first (including the Trigger itself).
2. A node with incoming connections **waits** until all nodes feeding into it have finished.
3. If two nodes are completely independent (no wires between them), they **run at the same time**.

Think of it like a pipeline: data flows from left to right through your wires, and anything not in the pipeline runs simultaneously.

## Adding an Agent to a Chat

To use an agent in a chat, you need to add it as a **participant**:

1. Open a chat.
2. In the **Participants** panel, add your agent.
3. The agent will trigger based on its Trigger configuration.

Agents with a **Manual** trigger act like characters — they take their turn in participant order. Agents with event-based triggers (like "After User Message") fire automatically when that event occurs.

Agents with a **Tool** trigger work differently: the chat's AI calls them on its own while writing. See [[Trigger Node]].

## Debugging Your Agent

The easiest way to understand what your agent is doing:

- **Use a Chat Message or Prompt Injection node** as output — this lets you see the results directly in the chat.
- **Open the [[Live Inspector|Debugging]]** in the chat view, then go to the **Agents** tab. You'll see the input and output of every node that ran, making it easy to trace data flow and spot issues.
- **Use `console.log()`** inside JavaScript nodes — output appears in the Live Inspector Logs tab.

<!-- IMAGE: Screenshot of the Live Inspector open on the Agents tab, showing a completed workflow run with node inputs/outputs expanded. -->

## Node Categories

Agents come with several types of nodes. Here's a quick overview:

### Trigger
- [[Trigger Node]] — Required. Defines *when* your workflow runs.

### Tool
- **Tool Response** — Sends a result back to the AI that called this agent as a tool. Covered in [[Trigger Node]].

### Inference
- [[LLM Agent Node]] — Calls an AI model to generate a response.

### Chat
- [[Chat History Node]] — Retrieves messages from the current chat.
- [[Chat Message Node]] — Posts a message into the chat.
- [[Prompt Injection Node]] — Injects dynamic text into the AI's context.
- [[Participant Picker Node]] — Selects a participant from the chat.
- [[User Choice Node]] — Pauses and asks the user to pick from options.
- [[Delete Message Node]] — Removes messages from the chat.
- [[Disable Message Node]] — Hides messages from the AI context without deleting them.

### Utility
- [[Text Node]] — Outputs a fixed piece of text.
- [[Javascript Node]] — Runs custom code for advanced logic.

## Quick Example: A Simple Responding Agent

Here's a minimal agent that generates and posts an AI response:

1. **Trigger** (set to "Manual") → outputs a Participant ID
2. **Chat History** → retrieves the last 20 messages
3. **LLM Agent** → takes the Chat History and Participant ID, generates a response
4. **Chat Message** → takes the LLM Agent's response and the Participant ID, posts it to the chat

Wire them up: Trigger → Chat History → LLM Agent → Chat Message, with the Trigger's Participant ID also connecting to both the LLM Agent and Chat Message.

## Tips

- **Start simple.** Begin with a Trigger, an LLM Agent, and a Chat Message. Add complexity as you understand the flow.
- **Use the [[Live Inspector|Debugging]].** It shows exactly what each node received and produced — invaluable for debugging.
- **Agents don't trigger other agents.** An agent's messages won't cause other event-based agents to re-fire, preventing infinite loops.
- **"Before" triggers block the chat.** If you use a "Before User Message" or "Before Character Message" trigger, the chat waits until your agent finishes before continuing. Keep these workflows fast.
- **You can have multiple agents** in the same chat, each with different triggers and purposes.
