# Human-in-the-Loop Tool Approval

## Overview
When a tool call needs approval, AI AssistView pauses the run (phase `awaiting_approval`) and asks the user to allow or deny it before the tool runs. Destructive tools (connector tool `destructive: true`, set by the host only) open a modal approval dialog; other tools show inline approval controls in the tool-call card. Users can edit tool arguments before approving, deny with a reason, or choose "always allow" (stores an `allow` permission for that tool).

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| allowToolArgumentEditing | boolean | true | Users can edit arguments before approving |
| enablePermissionMode | boolean | false | Adds permission-mode button (see auto-bypass-modes.md) |
| connectors | Connector[] | [] | Tool `permission` (`allow`/`ask`/`block`), `effect`, `destructive` decide whether approval is asked |

## Events
- `toolApproval` (`AssistEventArgs`): `eventName` = `'toolApproval'`, `payload` = `{ tool, server, toolName, toolCallId, decision, edited, args, reason }`. `decision` is `'allow once'`, `'always allow'` or `'denied'`.
- `assistEvent`: also receives `approvalRequested` with `payload` `{ tool, connector, toolName, toolCallId, destructive, fromPhase }`.

## Methods
- `registerClientAction(name, handler, options?)`: `options.requireApproval` asks the user before a client action runs; returns an unregister function.
- `executeTool(name, args?)`: Promise; runs a registered client tool for the response (denied calls resolve as `denied`).

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const connectors = [{
  id: 'files', name: 'Files',
  tools: [
    { id: 'read_file', effect: 'read' },
    { id: 'delete_file', effect: 'destructive', destructive: true, permission: 'ask' }
  ]
}];

export default function App() {
  return (
    <AIAssistViewComponent
      connectors={connectors}
      allowToolArgumentEditing={true}
      toolApproval={(args) => console.log(args.payload.toolName, args.payload.decision, args.payload.edited)}
    />
  );
}
```

## Default behaviour
Tools without their own permission follow the permission mode (default `manual`: read runs freely, write/destructive ask). Argument editing is on.

## Edge cases
- `toolApproval` fires after the decision, not before; it cannot cancel.
- Only `destructive: true` opens the modal; it is not inferred from the tool name or `effect`.
- A tool with permission `block` is denied without prompting.
- Multiple pending approvals queue; the thread view can approve all.

## Restrictions
- No `cancel` on `toolApproval`.
- UG vs source: UG says "event fires for each approval decision" - matches; payload field names come from source only.

## Best practices
Mark truly irreversible tools `destructive`; log `toolApproval` for audit; keep `allowToolArgumentEditing` on unless arguments are security-sensitive.
