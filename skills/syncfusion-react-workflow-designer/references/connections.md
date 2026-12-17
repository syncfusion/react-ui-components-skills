# Workflow Designer Connections and Ports Reference

## Table of Contents
- [Connection properties](#connection-properties)
- [Input port](#input-port)
- [Output ports](#output-ports)
- [Create connections interactively](#create-connections-interactively)
- [Connection rules](#connection-rules)
- [Related references](#related-references)

A connection links an output port of one step to the input port of another and defines run order: a run starts at a trigger and follows connections. Each connection is a `WorkflowConnection` object in the `workflowConnections` array.

## Connection properties

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier. See identifier rules in [workflow-steps.md](workflow-steps.md#identifier-rules). |
| `sourceStepId` | `string` | Step the connection starts from. |
| `targetStepId` | `string` | Step the connection ends at. |
| `sourcePort` | `string` | Output port the connection leaves from, e.g. `'true'` on Condition. Defaults to `'output'`. |
| `label` | `string` | Text displayed on the connection (e.g. to describe a branch). |
| `type` | `WorkflowConnectionType` | Line shape: `'Straight'`, `'Orthogonal'`, `'Bezier'`. Defaults to `'Orthogonal'`. |

For colors and arrowheads see [appearance.md](appearance.md#connection-defaults).

## Input port

Every step except a trigger has exactly one input port; you choose only the target step with `targetStepId`. Triggers have no input port.

## Output ports

`sourcePort` selects one of the step's output ports.

| Step type | Output ports |
|---|---|
| `Condition` | `true` and `false`. |
| `Switch` | One port per branch name, plus the port named by `defaultBranch` (`default` unless changed), used when no branch matches. |
| `Loop` | `loop` (once per item) and `done` (after last item). |
| `Approve` | `approved` and `declined`. |
| `End` | None. |
| All other steps | `output`. |

Example: connect `true` and `false` ports of a Condition step to different End steps.

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'condition-workflow', name: 'Condition branches',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 220 } },
        { id: 'check', stepType: 'Condition', label: 'Check value', position: { x: 350, y: 220 }, props: { conditions: [{ field: 10, valueType: 'Number', operator: 'GreaterThan', value: 5 }] } },
        { id: 'yes', stepType: 'End', label: 'True', position: { x: 620, y: 120 } },
        { id: 'no', stepType: 'End', label: 'False', position: { x: 620, y: 320 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'check' },
        { id: 'c2', sourceStepId: 'check', sourcePort: 'true', targetStepId: 'yes' },
        { id: 'c3', sourceStepId: 'check', sourcePort: 'false', targetStepId: 'no' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            width="100%"
            height="600px"
        />
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

## Create connections interactively

Users don't draw connections by hand. They use the add handle of a step's output port, or the insert handle of an existing connection, to add a step from the palette; the designer adds the step with connections in place. From code use `addWorkflowItem` (see update-workflow.md).

## Connection rules

- **One connection per output port:** an output port leads to only one step; chain steps to do several things.
- **No connections into triggers.**
- **No self-connections or duplicates.**
- **Valid endpoints and ports:** both ends must exist and the source must support the port.
- **No cycles:** to repeat steps use a [Loop](workflow-steps.md#loop) step.

A workflow breaking these rules can't run; validation (validation.md; `validateWorkflow` method) lists each problem.

> On import, self-connections, duplicates, missing endpoints, invalid ports, cycles, and connections into triggers reject the file. A second connection from the same output port doesn't reject the file; the workflow loads and validation reports it.

## Related references

- [workflow-steps.md](workflow-steps.md)
- [appearance.md](appearance.md)
