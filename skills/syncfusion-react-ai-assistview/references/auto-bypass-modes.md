# Auto and Bypass Permission Modes

## Overview
With `enablePermissionMode` true, a permission button appears at the right end of the composer toolbar. The mode decides which tool effects run without asking.

| Mode | Runs without asking | Asks before |
|---|---|---|
| auto | read, write | destructive |
| manual (runtime default) | read | write, destructive |
| bypass | read, write, destructive | nothing |

Source type: `PermissionMode = 'auto' | 'manual' | 'bypass'`. Per-tool `permission` (`allow`/`ask`/`block`) is applied before the mode.

## Properties
| Name | Type | Default |
|---|---|---|
| enablePermissionMode | boolean | false |
| allowToolArgumentEditing | boolean | true |

Tool fields (`ConnectorTool`): `id`, `description?`, `effect?` (`read`/`write`/`destructive`), `permission?`, `untrusted?`, `destructive?`.

## Events
`toolApproval` fires per approval decision (see human-in-the-loop-approval.md). No dedicated mode-change event in source; the selected mode is stored in preferences (`Config.permissionMode`).

## Methods
None public for mode.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return <AIAssistViewComponent enablePermissionMode={true} />;
}
```

## Default behaviour
Disabled: no button. Enabled: initial mode `manual` unless a saved preference exists.

## Edge cases
- The property is runtime-updatable (`onPropertyChanged`).
- Bypass still respects per-tool `block`.
- UG vs source: some source comments mention a `plan` permission mode in `Config.permissionMode`, but the type `PermissionMode` has only auto/manual/bypass; follow the type.

## Restrictions
Mode is a UI preference, not server-side security; enforce authorization on your backend.

## Best practices
Default to manual; offer bypass only in trusted sandboxes.
