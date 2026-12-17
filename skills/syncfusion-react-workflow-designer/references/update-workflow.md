# Update Workflow Reference

## Table of Contents
- [Overview](#overview)
- [Add workflow items](#add-workflow-items)
- [Update workflow items](#update-workflow-items)
- [Remove workflow items](#remove-workflow-items)
- [Respond to changes](#respond-to-changes)
- [See also](#see-also)

## Overview

Methods change the workflow from code without export/import. Items (steps, connections, sticky notes) are identified by unique `id`.

| Method | Description |
|---|---|
| `addWorkflowItem` | Adds a step, connection, or sticky note; returns `true` when added. |
| `updateWorkflowItem` | Changes properties of an existing item; returns `true` when updated. |
| `removeWorkflowItem` | Removes an item (and the connections of a removed step); returns `true` when removed. |

Each successful call triggers `workflowChanged`, whose `changeType` identifies the change (e.g. `StepAdded`, `ConnectionRemoved`). See [host-integration.md](host-integration.md#edit-time-events).

## Add workflow items

Item type is detected from its properties:
- Object with `stepType` → step.
- Object with `sourceStepId` and `targetStepId` → connection.
- Any other object → sticky note.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function addNotification(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        const added: boolean = designer.addWorkflowItem({
            id: 'notifyRequester',
            stepType: 'Notify',
            label: 'Notify requester',
            position: { x: 760, y: 200 },
            props: { channel: 'Email', to: 'requester@contoso.com', subject: 'Request approved', message: 'Your request was approved.' }
        });

        if (added) {
            designer.addWorkflowItem({ id: 'toNotify', sourceStepId: 'approve', sourcePort: 'approved', targetStepId: 'notifyRequester' });
            designer.addWorkflowItem({ id: 'notifyNote', content: 'Sends the approval email.', position: { x: 760, y: 80 } });
        }
    }

    return (
        <>
            <button type="button" onClick={addNotification}>Add notification</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

Add a step before connections that use it (a connection is added only when both steps exist). New steps receive [`getStepDefaults`](appearance.md#step-defaults) values; new connections receive [`getConnectionDefaults`](appearance.md#connection-defaults) values.

Returns `false` and ignores the item when:
- The workflow is read-only.
- `id` is missing, already used, or contains characters other than letters, digits, `_`, `-`. See [workflow-steps.md](workflow-steps.md#identifier-rules).
- A connection can't be added (e.g. source/target step doesn't exist).

> Only identifiers and connection endpoints are checked. Call `validateWorkflow` afterward ([validation.md](validation.md)).

## Update workflow items

`updateWorkflowItem(id, changes, silent?)`:

| Argument | Type | Description |
|---|---|---|
| `id` | `string` | Identifier of the item to update. |
| `changes` | `Partial<WorkflowStep>`, `Partial<WorkflowConnection>`, or `Partial<WorkflowStickyNote>` | Properties to change; omitted properties keep their values. |
| `silent` | `boolean` | Optional. When `true`, `workflowChanged` isn't triggered; item is still updated. |

### Update a step

```tsx
function updateOrder(): void {
    const designer = workflowInstance.current;
    if (!designer) {
        return;
    }

    const updated: boolean = designer.updateWorkflowItem('getOrder', {
        label: 'Get order details',
        props: { method: 'GET', url: 'https://api.mycompany.com/orders/1' }
    });
    if (!updated) {
        console.error('The workflow item could not be updated.');
    }
}
```

> The update is shallow: a nested object such as `props` or `position` replaces the existing value, not merged. Include every nested value you want to keep.

### Update a connection

```tsx
function updateConnection(): void {
    const designer = workflowInstance.current;
    if (!designer) {
        return;
    }

    designer.updateWorkflowItem('toApproved', { label: 'Approved', type: 'Straight' });
}
```

### Update a sticky note

```tsx
function updateNote(): void {
    const designer = workflowInstance.current;
    if (!designer) {
        return;
    }

    designer.updateWorkflowItem('orderNote', {
        content: 'Orders are processed by the fulfillment team.',
        position: { x: 420, y: 180 }
    });
}
```

### Update behavior

- **Return value:** `true` when updated; `false` when no item has the id or the workflow is read-only.
- **Identifiers:** `id` can't change; an `id` in `changes` is ignored.
- **Switch branches:** renaming a Switch branch while idle also updates connections leaving through that branch.
- **During a run:** updates are allowed (e.g. settings of a step not yet run; used when the run reaches it). Structure can't change: `stepType` on a step and `sourceStepId`, `targetStepId`, `sourcePort` on a connection are ignored. Updates during a run aren't added to undo history.

## Remove workflow items

`removeWorkflowItem(id)` removes the step, connection or sticky note. Removing a step also removes all its connections.

```tsx
function removeNotification(): void {
    const designer = workflowInstance.current;
    if (!designer) {
        return;
    }

    const removed: boolean = designer.removeWorkflowItem('notifyRequester');
}
```

Returns `false` (workflow unchanged) when read-only, no item has the id, or the removal is canceled.

## Respond to changes

Unless `silent` is set, every successful call triggers `workflowChanged`. Arguments:
- `changeType` — kind of change (`StepAdded`, `StepModified`, `ConnectionRemoved`, …).
- `affectedItem` — item added, changed or removed.
- `changedProperties` — changed properties with previous and new values (updates).
- `workflow` — snapshot of the whole workflow after the change.

## See also
- [workflow-steps.md](workflow-steps.md)
- [connections.md](connections.md)
- [import-export.md](import-export.md)
