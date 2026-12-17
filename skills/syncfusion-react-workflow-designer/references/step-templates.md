# Workflow Designer Step Templates Reference

## Table of Contents
- [Define a step template](#define-a-step-template)
- [Refresh the template](#refresh-the-template)
- [Behavior and limitations](#behavior-and-limitations)
- [Related references](#related-references)

A step template replaces the built-in content of every step with your own HTML (e.g. assignee, due date, progress bar). The designer still owns the step node, ports, connections, selection, dragging, resizing.

## Define a step template

Set `stepTemplate` to either:
- **A function** receiving `WorkflowStepTemplateArgs` and returning an HTML string or `HTMLElement` (use when content depends on step type, settings, or execution state).
- **An HTML string**, which may include `${step.label}` and `${state}` expressions (replaced with the label and execution state).

`WorkflowStepTemplateArgs`:

| Property | Type | Description |
|---|---|---|
| `step` | `WorkflowStep` | Step being rendered, with latest `label`, `props`, `customProps`, size, appearance. |
| `state` | `WorkflowStepState` | `'Idle'` before run, `'Running'` during, `'Completed'` or `'Failed'` after. |

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowStepTemplateArgs, WorkflowStep, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'template-workflow', name: 'Step template',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        { id: 'wait', stepType: 'Delay', label: 'Wait', position: { x: 380, y: 200 }, props: { delayType: 'Fixed', duration: 1, timeUnit: 'Seconds' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 660, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'wait' },
        { id: 'c2', sourceStepId: 'wait', targetStepId: 'end' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    function stepTemplate(args: WorkflowStepTemplateArgs): HTMLElement {
        const statusText: { [state: string]: string } = {
            Idle: 'Not run yet', Running: 'Running', Completed: 'Completed', Failed: 'Failed'
        };
        const card: HTMLElement = document.createElement('div');
        card.className = 'step-card step-' + args.state.toLowerCase();
        const title: HTMLElement = document.createElement('strong');
        title.textContent = args.step.label;      // textContent keeps user-entered labels safe
        const type: HTMLElement = document.createElement('span');
        type.textContent = args.step.stepType;
        const status: HTMLElement = document.createElement('small');
        status.textContent = statusText[args.state];
        card.append(title, type, status);
        return card;
    }

    function applyStepDefaults(step: WorkflowStep): WorkflowStep {
        // Give every step room for the template content.
        step.size = { width: 220, height: 96 };
        return step;
    }

    function runWorkflow(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        designer.runWorkflow();
    }

    return (
        <>
            <button type="button" onClick={runWorkflow}>Run workflow</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                width="100%"
                height="600px"
                stepTemplate={stepTemplate}
                getStepDefaults={applyStepDefaults}
            />
        </>
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

The template fills the step node. Style with your own CSS classes and set size with [`getStepDefaults`](appearance.md#step-defaults) so content fits.

> Build content with `textContent`, or escape values before inserting into an HTML string; labels and settings are user-entered and can contain HTML.

## Refresh the template

The template re-renders automatically when a step's settings, size, or appearance change, and when execution state changes. When content depends on something the designer doesn't track (selected step, app data), call `refreshStepTemplate(stepId?)`: pass a step id to refresh that step, or no argument to refresh all.

Highlight the selected step by refreshing the previous and new selection:

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowStepTemplateArgs, WorkflowStep, WorkflowSelectionChangedEventArgs, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

let selectedStepId: string = '';

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'template-workflow', name: 'Step template',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        { id: 'wait', stepType: 'Delay', label: 'Wait', position: { x: 380, y: 200 }, props: { delayType: 'Fixed', duration: 1, timeUnit: 'Seconds' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 660, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'wait' },
        { id: 'c2', sourceStepId: 'wait', targetStepId: 'end' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    function stepTemplate(args: WorkflowStepTemplateArgs): HTMLElement {
        const card: HTMLElement = document.createElement('div');
        card.className = 'step-card' + (args.step.id === selectedStepId ? ' is-selected' : '');
        card.textContent = args.step.label;
        return card;
    }

    function applyStepDefaults(step: WorkflowStep): WorkflowStep {
        step.size = { width: 220, height: 96 };
        return step;
    }

    function onSelectionChanged(args: WorkflowSelectionChangedEventArgs): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        const previous: string = selectedStepId;
        selectedStepId = args.selectedItem && (args.selectedItem as { stepType?: string }).stepType ? args.selectedItem.id : '';
        if (previous) { designer.refreshStepTemplate(previous); }
        if (selectedStepId) { designer.refreshStepTemplate(selectedStepId); }
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            width="100%"
            height="600px"
            stepTemplate={stepTemplate}
            getStepDefaults={applyStepDefaults}
            selectionChanged={onSelectionChanged}
        />
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

## Behavior and limitations

- **Applies to every step:** including triggers and custom steps. To vary content, check `args.step.stepType` or `args.step.customStepId`.
- **Not saved:** the template is designer configuration, not part of the workflow; not in exported JSON.

## Related references

- [appearance.md](appearance.md)
- [custom-steps.md](custom-steps.md)
