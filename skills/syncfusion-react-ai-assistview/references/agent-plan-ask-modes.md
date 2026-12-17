# Agent, Plan and Ask Modes

## Overview
`agentModeSettings` shows a mode button in the composer with built-in modes (`InteractionMode.Agent`, `Plan`, `Ask`) and optional custom agents. The model can also ask clarifying questions (`askUser`) and keep a multi-step plan (`planning`).

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| agentModeSettings.enable | boolean | false | Show the mode button |
| agentModeSettings.customAgents | CustomAgentItemModel[] | [] | `id, name, description, iconCss, tools, instructions`; name Agent/Ask/Plan replaces the built-in item |
| agentModeSettings.selectedMode | InteractionMode \| string | InteractionMode.Agent | Built-in or custom agent **name** (case-insensitive; ids not accepted) |
| askUser | boolean | null | `ask_user` function; null uses provider option |
| planning | boolean \| { approval?: boolean } | null | `update_plan` function; `{approval:true}` waits for approval of first plan |
| showPlanProgress | boolean | true | Plan progress above the composer |

## Events
- `agentModeChange`: payload `{ threadId, agentMode, agentId }`; built-in ids `agent`, `ask`, `plan`.
- `questionAnswered`: payload `{ questionId, selected, labels, text, skipped }`.
- `planChanged`: `eventName` `planUpdated` or `planDecision` (approved/edited/rejected).

## Methods
None dedicated. `getRuntime()` exposes the runtime; use properties for state.

## React TSX
```tsx
import { AIAssistViewComponent, InteractionMode } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      agentModeSettings={{
        enable: true,
        selectedMode: InteractionMode.Plan,
        customAgents: [{ id: 'rev', name: 'Reviewer', description: 'Reviews code', tools: [], instructions: 'Review only.' }]
      }}
      askUser={true}
      planning={{ approval: true }}
      showPlanProgress={true}
      planChanged={(e) => console.log(e.eventName, e.payload)}
      agentModeChange={(e) => console.log(e.payload)}
    />
  );
}
```

## Default behaviour
Button hidden; assistant acts in Agent behaviour; plan function remains available in Agent and Plan.

## Edge cases
- `selectedMode` with an agent id does nothing; use the name.
- Custom agents run as `agent` internally with `selectedAgentId`.
- Empty `tools` on a custom agent means no tools.

## Restrictions
Ask mode: answers without editing files or running commands (behaviour is instruction-based).

## Best practices
Use `planning.approval` for risky multi-step work; pair with checkpoints.
