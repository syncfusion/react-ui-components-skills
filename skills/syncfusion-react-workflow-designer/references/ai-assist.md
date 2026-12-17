# AI Assist Reference

## Table of Contents
- [Overview](#overview)
- [Configure AI Assist](#configure-ai-assist)
- [Server mode](#server-mode)
- [Direct mode](#direct-mode)
- [AI Assist events](#ai-assist-events)
- [See also](#see-also)

## Overview

AI Assist generates or changes a workflow from a natural-language prompt typed in the AI Assist panel (e.g. "Send a Slack message when a new order arrives"). It is disabled by default; set `aiAssistSettings.enabled` to `true` to display its panel.

## Configure AI Assist

`aiAssistSettings` property:

| Property | Type | Default | Description |
|---|---|---|---|
| `enabled` | `boolean` | `false` | Whether AI Assist is available. When `false`, the button isn't displayed and no requests are made. |
| `promptSuggestions` | `string[]` | `null` | Example prompts displayed in the panel. |
| `server.url` | `string` | `''` | Your backend endpoint AI Assist posts to in Server mode. |
| `direct.provider` | `WorkflowAIAssistProvider` | `null` | Provider in Direct mode: `'Gemini'`, `'OpenAI'`, or `'Claude'`. |
| `direct.model` | `string` | `''` | Model name in Direct mode. |
| `direct.apiKey` | `string` | `''` | Provider key in Direct mode. Exposed to everyone using the page. |

Users can also change these with the settings button in the panel.

Mode depends on `executionSettings.aiConnectionMode`:

| `aiConnectionMode` | Description |
|---|---|
| `'Server'` (default) | Designer posts each request to your backend at `server.url`; backend calls the provider and keeps the key. Use in production. |
| `'Direct'` | Browser calls the provider set in `direct`. Development only. |

## Server mode

Use `beforeRequestSend` to add your authentication header.

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowBeforeRequestSendEventArgs } from '@syncfusion/ej2-workflow-designer';

type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const aiAssistSettings: WorkflowProps['aiAssistSettings'] = {
    enabled: true,
    server: { url: 'https://api.mycompany.com/workflow-ai' },
    promptSuggestions: ['Send a Slack message when a new order arrives']
};

function App() {
    function onBeforeRequestSend(args: WorkflowBeforeRequestSendEventArgs): void {
        if (args.requestType === 'AIAssist') {
            // getUserToken stands for your application's sign-in code.
            args.request.headers = [{ key: 'Authorization', value: 'Bearer ' + getUserToken() }];
        }
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            height="500px"
            aiAssistSettings={aiAssistSettings}
            beforeRequestSend={onBeforeRequestSend}
        />
    );
}
```

Your endpoint receives a JSON request and returns a JSON response.

Request:

```json
{
  "promptQuery": "System: ...\n\nUser: ...",
  "responseFormat": "JSON",
  "desiredFields": [],
  "memoryMessages": []
}
```

Response:

```json
{
  "text": "...",
  "content": {},
  "provider": "OpenAI",
  "model": "gpt-4o"
}
```

- `promptQuery` holds system instructions and the user prompt. `responseFormat` is `'Text'`, `'JSON'`, or `'Markdown'`. `memoryMessages` holds earlier messages, each with `role` and `content`.
- Return the structured answer in `content`, text in `text`, or both. `provider` and `model` are optional and displayed in the designer.
- On failure return a non-2xx status with `{ "error": "message" }`.

> AI steps with a **Server URL** post the same format, so one backend can serve both.

## Direct mode

Set `executionSettings.aiConnectionMode` to `'Direct'` and configure `aiAssistSettings.direct`.

```tsx
type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const executionSettings: WorkflowProps['executionSettings'] = { aiConnectionMode: 'Direct' };
const aiAssistSettings: WorkflowProps['aiAssistSettings'] = {
    enabled: true,
    direct: { provider: 'Gemini', model: 'gemini-2.5-flash', apiKey: 'YOUR_DEVELOPMENT_KEY' }
};
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    executionSettings={executionSettings}
    aiAssistSettings={aiAssistSettings}
/>
```

> Warning: a Direct-mode key is exposed to everyone using the page; development only. Many providers also block direct browser calls through CORS.

## AI Assist events

| Event | Description |
|---|---|
| `aiAssistCompleted` | After AI Assist generates, validates and applies a workflow. `workflow` argument holds the applied workflow. |
| `aiAssistFailed` | A request fails and won't be retried. `error` describes the failure; current workflow unchanged. |

```tsx
import * as React from 'react';
import { WorkflowDesignerComponent } from '@syncfusion/ej2-react-workflow-designer';
import type { WorkflowAIAssistCompletedEventArgs, WorkflowAIAssistFailedEventArgs } from '@syncfusion/ej2-workflow-designer';

type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const aiAssistSettings: WorkflowProps['aiAssistSettings'] = { enabled: true, server: { url: 'https://api.mycompany.com/workflow-ai' } };

function App() {
    function onAIAssistCompleted(args: WorkflowAIAssistCompletedEventArgs): void {
        console.log('Generated workflow with', args.workflow.workflowSteps.length, 'steps');
    }

    function onAIAssistFailed(args: WorkflowAIAssistFailedEventArgs): void {
        console.error('AI Assist failed:', args.error);
    }

    return (
        <WorkflowDesignerComponent
            id="workflow"
            height="500px"
            aiAssistSettings={aiAssistSettings}
            aiAssistCompleted={onAIAssistCompleted}
            aiAssistFailed={onAIAssistFailed}
        />
    );
}
```

## See also
- [host-integration.md](host-integration.md#intercept-requests)
- [security.md](security.md)
