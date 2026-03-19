
The **Participant Picker** node selects a participant from the current chat. Use it when you need to reference a specific character or the user, rather than relying on the Trigger's participant output.

## Inputs

This node has no inputs. It reads from the current chat state.

## Outputs

| Output | Description |
|--------|-------------|
| **Participant ID** | The ID of the selected participant. |

## Configuration

Click the settings icon to choose how the participant is selected:

| Mode | What it picks |
|------|--------------|
| **User** | Always returns the user. |
| **Last Message Character** | The character who sent the most recent message in the chat. |
| **Previous Character** | The character participant listed *before* this agent in the participant order. |
| **Next Character** | The character participant listed *after* this agent in the participant order. |

## How It Works

1. The node looks at the current chat's participant list.
2. Based on the selected mode, it finds the right participant.
3. It outputs that participant's ID.

For **Previous/Next Character**, the node finds this agent's position in the participant list and then looks backwards or forwards for the nearest character (skipping other agents).

## Tips

- **Use "Previous Character"** to make an agent that always responds as the character right before it in the order — great for shared workflows.
- **"Last Message Character"** is useful for agents that need to know who spoke last, regardless of participant order.
- **Connect the output** to a Chat Message node, LLM Agent's Participant input, or Chat History's filter input.
