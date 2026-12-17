# Webhook Trigger Reference

## Table of Contents
- [Overview](#overview)
- [Configure the trigger](#configure-the-trigger)
- [Forward a webhook to the designer](#forward-a-webhook-to-the-designer)
- [Errors](#errors)

## Overview

A Webhook Trigger step starts the workflow when an external system calls your backend. The designer runs in the browser and doesn't receive HTTP requests itself: your backend verifies the request and forwards it to the page (e.g. SignalR or WebSockets), and the page passes it to `triggerWebhook`.

## Configure the trigger

Settings of the `WebhookTrigger` step describe what your backend expects and returns.

| Setting | Description |
|---|---|
| `method` | Expected HTTP method, e.g. `'POST'`. |
| `path` | Expected request path, e.g. `'orders/created'`. |
| `authMode` | `'None'`, `'Basic'`, `'ApiKeyHeader'`, `'Bearer'`, `'HmacSha256'`, or `'Custom'`. |
| `authRef`, `authHeaderName`, `authSignatureHeaderName` | Details your backend uses to verify: credential name (**Credential Reference**), API key header name, signature header name. The designer doesn't verify requests. |
| `responseMode`, `responseCode`, `responseBody` | Response your backend returns. `responseMode` `'Immediate'` returns as soon as the webhook is accepted. |
| `payloadSchema` | Fields the payload is expected to contain (**Payload Schema**); appear in the variable picker before the first run. |

## Forward a webhook to the designer

`triggerWebhook(message)` returns a promise resolving with `WorkflowExecutionResult` when the run ends.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowWebhookTriggerMessage, WorkflowExecutionResult, WorkflowError } from '@syncfusion/ej2-workflow-designer';

function App() {
    const workflowInstance = React.useRef<WorkflowDesignerComponent>(null);

    React.useEffect(() => {
        async function onWorkflowWebhookTriggered(message: WorkflowWebhookTriggerMessage): Promise<void> {
            const designer = workflowInstance.current;
            if (!designer) {
                return;
            }
            try {
                const result: WorkflowExecutionResult = await designer.triggerWebhook(message);
                console.log('Run finished:', result.status);
            } catch (error) {
                console.error((error as WorkflowError).code);
            }
        }

        // connection is your application's SignalR hub connection.
        connection.on('WorkflowWebhookTriggered', onWorkflowWebhookTriggered);
        return () => connection.off('WorkflowWebhookTriggered', onWorkflowWebhookTriggered);
    }, []);

    return (
        <WorkflowDesignerComponent
            id="workflow"
            ref={workflowInstance}
            height="500px"
        />
    );
}
```

`WorkflowWebhookTriggerMessage`:

| Property | Description |
|---|---|
| `workflowId` | Required. `id` of the loaded workflow (guards against starting the wrong workflow). |
| `triggerId` | Required. Identifier of the Webhook Trigger step to start from. |
| `payload` | Data your backend passes for the run; readable via `$.input.response`. |
| `authenticated` | Whether your backend verified the request. Required when trigger `authMode` isn't `'None'`. |

The payload becomes the Webhook Trigger step's response. E.g. `orderId` in the payload of trigger `orderCreated`: `{{$.nodes["orderCreated"].response.orderId}}` (see [expressions.md](expressions.md)).

## Errors

On failure the promise rejects with a `WorkflowError` whose `code` is:

| Code | Description |
|---|---|
| `WEBHOOK_INVALID_MESSAGE` | Message, its `workflowId`, or its `triggerId` is missing. |
| `WEBHOOK_IDS_REQUIRED` | `workflowId` or `triggerId` is empty. |
| `WEBHOOK_WORKFLOW_MISMATCH` | `workflowId` doesn't match the loaded workflow. |
| `RUN_IN_PROGRESS` | Another run is active. |
| `WEBHOOK_TRIGGER_NOT_FOUND` | No Webhook Trigger step has the given identifier. |
| `WEBHOOK_AUTH_REQUIRED` | Trigger requires authentication and `authenticated` isn't `true`. |

> The designer trusts the `authenticated` flag: verify signature/credentials on your backend before setting it. Webhooks arriving during a run are rejected with `RUN_IN_PROGRESS`; queue them on your backend if every event must run.

See also [execution.md](execution.md).
