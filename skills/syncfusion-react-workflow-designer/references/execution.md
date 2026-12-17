# Execution Reference

## Table of Contents
- [Overview](#overview)
- [Run a workflow](#run-a-workflow)
- [Run methods](#run-methods)
- [Execution result](#execution-result)
- [Execution events](#execution-events)
- [Execution speed](#execution-speed)
- [Execution log](#execution-log)
- [Limits](#limits)
- [See also](#see-also)

## Overview

The Workflow Designer runs workflows in the browser so users can test a workflow while building it. Users start runs from the toolbar; code can start, stop and monitor runs with methods and events.

## Run a workflow

- **Execute** toolbar command or <kbd>Ctrl</kbd> + <kbd>Enter</kbd> runs the whole workflow. While running, **Execute** is replaced by **Stop**, and <kbd>Ctrl</kbd> + <kbd>Enter</kbd> stops the run.
- Users can also execute a single selected step; only that step runs, not the steps connected after it.

## Run methods

| Method | Description |
|---|---|
| `runWorkflow` | Validates the workflow and runs it from a trigger. Returns a promise resolving with `WorkflowExecutionResult` when the run ends. |
| `stopWorkflow` | Stops the run in progress. `executionCompleted` is then triggered with `result.status` = `'Stopped'`. |
| `triggerWebhook` | Starts a run from a Webhook Trigger step with a webhook message received by your backend. See [webhook-trigger.md](webhook-trigger.md). |

`runWorkflow` optional arguments:
- `context`: input data for the run (e.g. values a manual trigger needs). See [expressions.md](expressions.md#provide-input-data).
- `triggerId`: the trigger to start from when the workflow has more than one.

When validation finds errors the workflow doesn't run: status `'Failed'` and `result.error.type` is `'Validation'`. Call `validateWorkflow` to check beforehand ([validation.md](validation.md)).

> Only one run can be active at a time. Calling `runWorkflow` while a run is in progress returns a rejected promise.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowExecutionResult, WorkflowStepResult } from '@syncfusion/ej2-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function runWorkflow(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        designer.runWorkflow().then((result: WorkflowExecutionResult) => {
            console.log(result.status);              // 'Completed', 'Failed', 'Stopped', or 'Cancelled'
            result.stepResults.forEach((step: WorkflowStepResult) => {
                console.log(step.id, step.response); // Each step that ran, in run order
            });
        });
    }

    return (
        <>
            <button type="button" onClick={runWorkflow}>Run workflow</button>
            <WorkflowDesignerComponent
                id="workflow"
                ref={workflowInstance}
                height="500px"
            />
        </>
    );
}
```

### Complete example (Manual Trigger → Delay → End)

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'execution-workflow', name: 'Run workflow',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'delay', stepType: 'Delay', label: 'Wait', position: { x: 380, y: 200 }, props: { delayType: 'Fixed', duration: 1, timeUnit: 'Seconds' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'delay' },
        { id: 'c2', sourceStepId: 'delay', targetStepId: 'end' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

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
            />
        </>
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

## Execution result

`WorkflowExecutionResult` is returned by `runWorkflow` and `triggerWebhook`, and passed to `executionCompleted`.

| Property | Description |
|---|---|
| `status` | `'Completed'`, `'Failed'`, `'Stopped'`, or `'Cancelled'`. |
| `stepResults` | Steps that ran, in run order, each with `id`, `stepType`, `label`, `response`. A step run more than once (e.g. in a loop) appears once per run. |
| `visitedConnectionIds` | Identifiers of followed connections, in order. |
| `lastStep` | Result of the last step that ran. |
| `error` | Error that ended a failed run: `type`, `code`, `message`, related `stepId`. |

| Status | Description |
|---|---|
| `'Completed'` | Every path of the run finished. |
| `'Failed'` | A step failed, or validation failed (`result.error.type` is `'Validation'`; `result.error.details` lists validation messages). |
| `'Stopped'` | User clicked **Stop**, or code called `stopWorkflow`. |
| `'Cancelled'` | Run canceled before one of its steps ran. |

## Execution events

| Event | Description |
|---|---|
| `executionStarted` | Run starts, after validation passes. `workflow` argument holds the workflow being run. |
| `executionStepStarted` | Run reaches a step, before it runs. Args: `step`, `stepResults` so far, `previousStepResult`, `incomingConnection`, `outgoingConnections`. |
| `executionStepCompleted` | After a step completes. `response` = step response, `outputPort` = port the run continues from, `followedConnection` = connection selected from that port (`undefined` when no connection on the selected output, e.g. End step). |
| `executionStepFailed` | A step fails. `error` has `code` and `message`. |
| `executionCompleted` | Once when a run ends, whatever the outcome (including stopped, or not started because of validation errors). `result` = `WorkflowExecutionResult`. |

> Arguments of step events are copies; changing them doesn't change the run.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowExecutionStepFailedEventArgs, WorkflowExecutionCompletedEventArgs } from '@syncfusion/ej2-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function onExecutionStepFailed(args: WorkflowExecutionStepFailedEventArgs): void {
        console.warn(args.step.label, args.error.code, args.error.message);
    }

    function onExecutionCompleted(args: WorkflowExecutionCompletedEventArgs): void {
        console.log('Run finished:', args.result.status);
        if (args.result.error) {
            console.error(args.result.error.type, args.result.error.message);
        }
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            width="100%"
            height="600px"
            executionStepFailed={onExecutionStepFailed}
            executionCompleted={onExecutionCompleted}
        />
    );
}
```

## Execution speed

`executionSettings.stepDelay` sets the pause (ms) before each step runs. Default `550`.

- Higher value slows the run (demos, training).
- `0` runs without pause and Delay steps complete without waiting (automated tests). Negative values are treated as `0`.

```tsx
type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const executionSettings: WorkflowProps['executionSettings'] = { stepDelay: 1000 };
<WorkflowDesignerComponent
    id="workflow"
    executionSettings={executionSettings}
/>
```

`executionSettings` also sets `aiConnectionMode` (how AI steps and AI Assist reach the AI provider). See [security.md](security.md#ai-connection-mode).

## Execution log

Lists status, input and output of each step during a run. Users can select a row to inspect data, and search or clear the log. To hide it, see Execution log settings in [user-interface.md](user-interface.md#execution-log).

A condition that runs with a value of the wrong type fails its step with `CONDITION_TYPE_MISMATCH` or `CONDITION_INVALID_VALUE`; the error shows in the log. See [workflow-steps.md](workflow-steps.md#value-types).

## Limits

- **Step execution limit:** at most 10,000 step executions per run (counts every time a step runs; a Loop running three steps for 100 items adds 300). On reaching it the run ends `'Failed'` with `result.error.code` = `'STEP_LIMIT'`. For Recurring and Cron schedules the count restarts at each occurrence. Not configurable; set the Loop step `maxIterations` setting to stay below it.
- **Browser lifetime:** runs end when the page is closed or reloaded.
- **One run at a time.**

## See also
- [host-integration.md](host-integration.md)
- [validation.md](validation.md)
- [expressions.md](expressions.md)
