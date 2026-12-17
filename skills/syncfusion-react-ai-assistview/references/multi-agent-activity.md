# Multi-Agent Activity

## Overview
The model can delegate tasks to sub-agents (built-in `delegate_to_agent` function). Each agent run renders as an agent card with its own text, reasoning and tool calls; handoffs between agents are shown and reported through `agentActivity`.

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| agents | Info[] | [] | Display info `{ id, name, description, glyph, color }` for agent runs/handoffs |
| subAgents | ProviderAgent[] | [] | Delegation targets; replaces provider `subAgents`; names/badges are added to `agents` |

`ProviderAgent`: `id`, `name`, `description` (model reads it to pick), `instructions?`, `tools?` (page tool names; `web_search` gives OpenAI web search), `color?`, `glyph?` (two-letter badge).

## Events
`agentActivity` (`AssistEventArgs`), `payload` by `eventName`:
- `agentStarted`: `{ agentRunId, agentId, task }`
- `agentCompleted`: `{ agentRunId, agentId, status }` (also raised for runs still open at response end)
- `agentHandoff`: `{ from, to, reason }`

## Methods
For own backends the `ResponseWriter` (from `promptRequest`) offers `startAgentRun`, `appendAgentText`, `addAgentToolCall`, `completeAgentRun(agentRunId, status?, summary?)`, `handoffTo(agentId, reason?)`, `setResponseAgent(agentId)`.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const subAgents = [
  { id: 'researcher', name: 'Researcher', description: 'Finds facts', glyph: 'RS', color: '#0a7' },
  { id: 'writer', name: 'Writer', description: 'Drafts text', instructions: 'Write concisely.' }
];

export default function App() {
  return (
    <AIAssistViewComponent
      subAgents={subAgents}
      agentActivity={(e) => console.log(e.eventName, e.payload)}
    />
  );
}
```

## Default behaviour
No agents; no delegation function offered.

## Edge cases
- `subAgents` replaces (not merges with) the provider list.
- `status` may be `complete`, `error`, `cancelled`.

## Restrictions
Delegation needs a provider that supports tool calling.

## Best practices
Write precise `description` values; give each agent a minimal `tools` list.
