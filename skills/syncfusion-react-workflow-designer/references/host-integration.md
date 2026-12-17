# Host Integration Reference

## Table of Contents
- [Overview](#overview)
- [Complete a step from your application](#complete-a-step-from-your-application)
- [Notifications](#notifications)
- [Custom steps](#custom-steps)
- [Credentials](#credentials)
- [Intercept requests](#intercept-requests)
- [Edit-time events](#edit-time-events)
- [See also](#see-also)

## Overview

Some steps need work only your application can do (send email, update an internal system). The designer triggers an event and the step waits until your handler finishes it. Your app can also inspect every outgoing request and respond to workflow changes.

## Complete a step from your application

`notificationRequested` and `customStepRequested` pause the step until the handler reports the outcome. Arguments:

| Member | Description |
|---|---|
| `complete(result)` | Finishes the step successfully; the value becomes the step response readable by later steps. |
| `fail(error)` | Fails the step with an `Error`; reported in the execution log and `executionStepFailed`. |
| `signal` | `AbortSignal` aborted when the run is stopped or the step times out. Pass it to your own requests. |

Only the first `complete`/`fail` call takes effect. The step waits until one is called, it times out, or the run is stopped.

## Notifications

Handle `notificationRequested` to deliver Notify step notifications. With no handler bound, Notify steps fail.

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowNotificationRequestedEventArgs, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'notify-workflow', name: 'Notify customer',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'notify', stepType: 'Notify', label: 'Notify customer', position: { x: 380, y: 200 }, props: { channel: 'Email', to: 'customer@example.com', subject: 'Order update', message: 'Your order has shipped.' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'notify' },
        { id: 'c2', sourceStepId: 'notify', targetStepId: 'end' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    function onNotificationRequested(args: WorkflowNotificationRequestedEventArgs): void {
        // '/api/notify' stands for your application's notification endpoint.
        fetch('/api/notify', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ stepId: args.step.id, notification: args.notification }),
            signal: args.signal
        })
            .then((response: Response) => {
                if (!response.ok) {
                    // fetch resolves for HTTP 4xx and 5xx responses, so fail the step explicitly.
                    args.fail(new Error('Notification failed with HTTP ' + response.status));
                    return;
                }
                args.complete({ sent: true });
            })
            .catch((error: Error) => args.fail(error));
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
                notificationRequested={onNotificationRequested}
            />
        </>
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

`WorkflowNotificationRequestedEventArgs` (besides `complete`, `fail`, `signal`):

| Property | Description |
|---|---|
| `step` | The running Notify step. |
| `notification` | `WorkflowNotification` settings with expressions resolved. `channel` and `message` always set; others depend on channel. See [workflow-steps.md](workflow-steps.md#notify). |
| `stepResults` | Results of steps run so far, in order. |
| `previousStepResult` | Result of the step run just before, if any. |

> Values from earlier steps are inserted into `args.notification` as-is. Escape them before using in HTML (e.g. email body). Call `fail` for every unsuccessful outcome, including HTTP error responses.

## Custom steps

Handle `customStepRequested` to perform Custom step work. With no handler, Custom steps fail. `WorkflowCustomStepRequestedEventArgs` (besides `complete`, `fail`, `signal`):

| Property | Description |
|---|---|
| `step` | The running Custom step. `step.customStepId` identifies a custom step definition; `step.props` holds configured values with expressions resolved. |
| `stepResults` | Results of steps run so far, in order. |
| `previousStepResult` | Result of the step run just before, if any. |

```tsx
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowCustomStepRequestedEventArgs, WorkflowImportError } from '@syncfusion/ej2-workflow-designer';

type WorkflowInput = Parameters<WorkflowDesignerComponent['loadWorkflow']>[0];

const workflowDefinition: WorkflowInput = {
    schemaVersion: '1.0', id: 'custom-workflow', name: 'Custom execution',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'custom', stepType: 'Custom', label: 'Create invoice', position: { x: 380, y: 200 }, props: { actionType: 'createInvoice', input: { orderId: 'SO-1001' } } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'custom' },
        { id: 'c2', sourceStepId: 'custom', targetStepId: 'end' }
    ]
};

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        workflowInstance.current?.loadWorkflow(workflowDefinition).catch((error: WorkflowImportError) => {
            console.error(error.code, error.message);
        });
    }, []);

    function onCustomStepRequested(args: WorkflowCustomStepRequestedEventArgs): void {
        const props = args.step.props as { actionType: string; input: { orderId: string } };
        if (props.actionType !== 'createInvoice') {
            args.fail(new Error('Unsupported action: ' + props.actionType));
            return;
        }
        args.complete({ invoiceId: 'INV-1001', orderId: props.input.orderId });
        alert('Custom execution completed!');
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
                customStepRequested={onCustomStepRequested}
            />
        </>
    );
}

ReactDOM.createRoot(document.getElementById('sample')!).render(<App />);
```

To offer custom steps with their own fields in the palette, see [custom-steps.md](custom-steps.md).

## Credentials

Keep production secrets on your server. Workflows save only credential names.
- API Request steps: add the auth header in `beforeRequestSend`, or route through your backend.
- AI steps and AI Assist: use default `'Server'` mode with a backend endpoint holding the provider key. See [security.md](security.md#ai-connection-mode).

## Intercept requests

`beforeRequestSend` triggers before every request from an API Request step, AI step, or AI Assist. Single policy point for outgoing traffic.

| Property | Description |
|---|---|
| `requestType` | `'ApiRequest'`, `'AI'`, or `'AIAssist'`. |
| `request` | Request about to be sent. Change in place (route URL via proxy, add headers as `{ key, value }` pairs). |
| `response` | A response you supply (value or promise). When set, no request is sent. |
| `cancel` | `true` blocks the request; step fails with code `REQUEST_CANCELLED`. |
| `step` | Step sending the request. Not set for AI Assist. |

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowBeforeRequestSendEventArgs, WorkflowApiRequest } from '@syncfusion/ej2-workflow-designer';

function App() {
    function onBeforeRequestSend(args: WorkflowBeforeRequestSendEventArgs): void {
        if (args.requestType === 'ApiRequest') {
            const request: WorkflowApiRequest = args.request as WorkflowApiRequest;
            if (!request.url.startsWith('https://api.mycompany.com/')) {
                args.cancel = true;
                return;
            }
            // getUserToken stands for your application's sign-in code.
            request.headers = (request.headers || []).concat([
                { key: 'Authorization', value: 'Bearer ' + getUserToken() }
            ]);
        }
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            height="500px"
            beforeRequestSend={onBeforeRequestSend}
        />
    );
}
```

## Edit-time events

| Event | Description |
|---|---|
| `created` | Once after the designer finishes rendering. Load the first workflow / call methods safely here. |
| `workflowChanged` | After any change (UI, `loadWorkflow`, add/update/remove methods). Args: `workflow` snapshot, `changeType`, `affectedItem`, `changedProperties`. |
| `selectionChanged` | Selection changes. `selectedItem` = selected step, connection or sticky note, or `null` when cleared. |

`changeType` values:

| Value | Description |
|---|---|
| `StepAdded`, `StepRemoved`, `StepModified` | Step added, removed or changed. |
| `ConnectionAdded`, `ConnectionRemoved`, `ConnectionModified` | Connection added, removed or changed. |
| `StickyNoteAdded`, `StickyNoteRemoved`, `StickyNoteModified` | Sticky note added, removed or changed. |
| `WorkflowImported` | Whole workflow replaced by `loadWorkflow` or **Import**. |
| `WorkflowModified` | Change not belonging to a single item. |

Load a workflow when ready and save a draft on every change:

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowChangedEventArgs } from '@syncfusion/ej2-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    function onCreated(): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        // loadDraft stands for your application's load code.
        designer.loadWorkflow(loadDraft());
    }

    function onWorkflowChanged(args: WorkflowChangedEventArgs): void {
        const designer = workflowInstance.current;
        if (!designer) {
            return;
        }

        console.log('Workflow changed:', args.changeType);
        // saveDraft stands for your application's save code.
        saveDraft(designer.saveWorkflow());
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            height="500px"
            created={onCreated}
            workflowChanged={onWorkflowChanged}
        />
    );
}
```

## See also
- [custom-steps.md](custom-steps.md)
- [execution.md](execution.md)
- [security.md](security.md)
