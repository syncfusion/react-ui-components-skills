# Plans and Checkpoints

## Overview
A checkpoint is a restore point attached to a response (for example before an edit). With `showCheckpoints` true, responses show it with a Restore action. Plan steps and tool calls that change files pair with checkpoints and diff decisions.

## Properties
| Name | Type | Default |
|---|---|---|
| showCheckpoints | boolean | false |
| showPlanProgress | boolean | true |
| planning | boolean \| { approval?: boolean } | null |

## Events
- `checkpointRestore` (`CheckpointRestoreEventArgs`): `messageId`, `checkpointId`, `label`, `cancel`. Fires before restoring; undo your changes here; `cancel = true` keeps current state.
- `diffDecision`: payload `{ messageId, diffId, accepted, path }`.
- `planChanged`: see agent-plan-ask-modes.md.

## Methods
- `restoreCheckpoint(checkpointId: string): Promise<boolean>`: true when restored.
- `ResponseWriter.addCheckpoint(label?, checkpointId?) => string` (own backend, inside `promptRequest`); `addDiff(diff)` adds a proposed change.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      showCheckpoints={true}
      promptRequest={(args) => {
        args.responseWriter?.addCheckpoint('Before README edit', 'cp1');
      }}
      checkpointRestore={(e) => { if (!canUndo(e.checkpointId)) e.cancel = true; }}
      diffDecision={(e) => console.log(e.payload)}
    />
  );
}
declare function canUndo(id: string): boolean;
```
`PromptRequestEventArgs.responseWriter` is the `ResponseWriter` that exposes `addCheckpoint`.

## Default behaviour
Checkpoints hidden.

## Edge cases
- Restoring does not undo your data: you do it in `checkpointRestore` or provider `restoreCheckpoint`.
- Unknown id resolves `false`.

## Restrictions
Component records only the label/id; state snapshot is host-owned.

## Best practices
Create a checkpoint before every write-effect action; make restore idempotent.
