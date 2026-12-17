# Workflow Designer Appearance Reference

## Table of Contents
- [Step defaults](#step-defaults)
- [Appearance properties](#appearance-properties)
- [Connection defaults](#connection-defaults)
- [Default behavior](#default-behavior)
- [Custom step appearance](#custom-step-appearance)
- [Related references](#related-references)

Change how steps and connections look without changing workflow logic. Both defaults are callbacks: each receives a copy of a step or connection and returns it with defaults set.

## Step defaults

`getStepDefaults` assigns default `size` and `appearance` to every step (user-added, `loadWorkflow`, `addWorkflowItem`). Only the returned `size` and `appearance` are read.

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowStep, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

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

    function applyStepDefaults(step: WorkflowStep): WorkflowStep {
        step.size = { width: 180, height: 76 };
        if (step.stepType.indexOf('Trigger') !== -1) {
            step.appearance = { fill: '#ebf3fc', strokeColor: '#0f6cbd', strokeWidth: 2 };
        } else if (step.stepType === 'Condition' || step.stepType === 'Switch') {
            step.appearance = { fill: '#fff9f5', strokeColor: '#ca5010', strokeWidth: 2 };
        }
        return step;
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            width="100%"
            height="600px"
            getStepDefaults={applyStepDefaults}
        />
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

### Appearance properties

`appearance` (`WorkflowStepAppearance`); unset properties keep the built-in look.

| Property | Type | Default | Description |
|---|---|---|---|
| `fill` | `string` | `''` | Background color. |
| `strokeColor` | `string` | `''` | Border color. |
| `strokeWidth` | `number` | `1` | Border width in pixels. |
| `textColor` | `string` | `''` | Text color. |
| `iconCss` | `string` | `''` | CSS class of the icon; replaces the built-in icon of the step type. |

`size` (`WorkflowSize`) has `width` and `height` in pixels. Set it when content needs room (e.g. a [step template](step-templates.md)).

## Connection defaults

`getConnectionDefaults` assigns default `type`, `style`, `sourceDecorator`, `targetDecorator`.

| Value | Description |
|---|---|
| `type` | `'Straight'`, `'Orthogonal'`, `'Bezier'`. |
| `style` | Line colors via `strokeColor` and `strokeWidth`. |
| `sourceDecorator` | Shape at the start: `'None'`, `'Arrow'`, `'OpenArrow'`, `'Circle'`, `'Diamond'`. |
| `targetDecorator` | Shape at the end; same values. |

Curved connections with arrowheads; green for `true`, orange for `false` branch:

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowConnection, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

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

    function applyConnectionDefaults(connection: WorkflowConnection): WorkflowConnection {
        connection.type = 'Bezier';
        connection.targetDecorator = 'Arrow';
        if (connection.sourcePort === 'true') {
            connection.style = { strokeColor: '#107c10', strokeWidth: 2 };
        } else if (connection.sourcePort === 'false') {
            connection.style = { strokeColor: '#ca5010', strokeWidth: 2 };
        } else {
            connection.style = { strokeColor: '#8a8886', strokeWidth: 2 };
        }
        return connection;
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            width="100%"
            height="600px"
            getConnectionDefaults={applyConnectionDefaults}
        />
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

> During a run, followed connections are highlighted; the highlight takes priority while displayed, then the connection returns to its default style.

## Default behavior

- **Precedence:** a value on the step/connection itself wins over the default, which wins over the built-in value (e.g. a saved connection `type` isn't replaced by `getConnectionDefaults`).
- **Saved values:** resolved step defaults are written to the steps and included in the exported workflow. The callbacks are never saved.
- **Changing callbacks:** assigning a new callback after render re-evaluates values that came from the previous callback; values set on items themselves are kept.

Switch all connections to straight lines at run time (assign, then `dataBind()`):

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowConnection } from '@syncfusion/ej2-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function useStraightConnections(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        designer.getConnectionDefaults = (connection: WorkflowConnection): WorkflowConnection => {
            connection.type = 'Straight';
            return connection;
        };
        designer.dataBind();
    }

    return (
        <>
            <button type="button" onClick={useStraightConnections}>Use straight connections</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

## Custom step appearance

Custom step definitions have their own `size` and `appearance` for new steps; see [custom-steps.md](custom-steps.md#define-a-custom-step).

## Related references

- [step-templates.md](step-templates.md)
- [connections.md](connections.md)
- [user-interface.md](user-interface.md)
