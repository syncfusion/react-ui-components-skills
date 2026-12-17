# AI Assist in the React Modern Rich Text Editor

AI Assist adds an AI Chat panel in the editor sidebar and an AI quick actions menu (improve, summarize, translate,
change tone, ...). Responses can be inserted at the cursor or replace the selection. The chat UI comes from
`@syncfusion/ej2-interactive-chat`; you supply the AI provider (transport) that talks to YOUR server.

## Table of Contents
- [Setup: extension, toolbar items, provider](#setup-extension-toolbar-items-provider)
- [aiAssistSettings reference](#aiassistsettings-reference)
- [Connect a backend securely (proxy pattern)](#connect-a-backend-securely-proxy-pattern)
- [Quick actions](#quick-actions)
- [Models, skills, connectors and prompt suggestions](#models-skills-connectors-and-prompt-suggestions)
- [Chat history and persistence](#chat-history-and-persistence)
- [Attachments](#attachments)
- [Send prompts programmatically: executeAIPrompt](#send-prompts-programmatically-executeaiprompt)
- [Events](#events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Setup: extension, toolbar items, provider

- **Extension:** `aiAssistExtension`. It is included in `standardExtension`; with `basicExtension` (or a custom
  list) add it explicitly. Listing it twice next to `standardExtension` is harmless.
- **Toolbar items** (not in the default toolbar; add them yourself):

| Toolbar item | Action |
|---|---|
| `AIAssist` | Opens/closes the AI Chat panel in the sidebar |
| `AIQuickActions` | Opens the AI quick actions dropdown (localized label "AI Commands") |

- **Provider:** `aiAssistSettings.provider` is required. Without it every prompt fails with error code
  `no_provider` (raised through `aiResponseError`).
- **Packages:** `@syncfusion/ej2-react-richtexteditor-ui` and `@syncfusion/ej2-interactive-chat` (provider
  classes such as `AgentOpenAIProvider`, `CallbackTransport`, `LocalPersistence` are imported from the latter;
  the RTE package does not re-export them).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, aiAssistExtension, AIAssistSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { OpenAIProvider } from '@syncfusion/ej2-interactive-chat';

// The URL is YOUR server endpoint. It adds the API key; the browser never sees it.
const aiAssistSettings: AIAssistSettingsModel = {
    provider: new OpenAIProvider({ url: '/api/ai/responses' }),
    selectedModel: 'gpt-4o'
};

const toolbarSettings: ToolbarSettingsModel = {
    items: ['AIQuickActions', 'AIAssist', '|', 'Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline']
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[basicExtension, aiAssistExtension]}
            aiAssistSettings={aiAssistSettings}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

Theme CSS:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

Define `aiAssistSettings` (and the provider instance) outside the component or in `useMemo`; creating a new provider
on every render re-creates the AI configuration.

## aiAssistSettings reference

From `src/richtexteditor-ui/model/ai-assist-settings.ts` (`AIAssistSettingsModel`).

| Property | Type | Default | Description |
|---|---|---|---|
| `provider` | `Transport` (from `@syncfusion/ej2-interactive-chat`) | `null` | AI provider that answers prompts, e.g. `new AgentOpenAIProvider({ url })` or a `CallbackTransport` subclass. Required |
| `models` | `ModelInfo[]` | `[]` | Models in the model picker of the prompt input. Empty hides the picker |
| `selectedModel` | `string` | `''` | Id of the model selected by default; empty uses the provider default |
| `skills` | `Skill[]` | `[]` | Skills in the prompt `+` menu and the Skills & connectors view |
| `connectors` | `Connector[]` | `[]` | Connectors (tool groups) in the prompt `+` menu and the Skills & connectors view |
| `allowCustomConnectors` | `boolean` | `false` | Lets users add their own remote MCP servers in Skills & connectors |
| `promptSuggestions` | `string[]` | `null` | Suggestions in an empty conversation. `null` = built-in (Summarize, Translate, Analyze, Create a task tracker); `[]` = none |
| `promptPlaceholder` | `string` | `''` | Prompt input placeholder; empty = localized default ("Ask AI about this document") |
| `enableHistory` | `boolean` | `true` | Shows the History button and view |
| `persistenceAdapter` | `PersistenceAdapter` | `null` | Storage for conversations, drafts and preferences. `null` = browser storage |
| `enableSpeechToText` | `boolean` | `false` | Dictation button in the prompt input |
| `disclaimerContent` | `string` | `''` | Text under the prompt input; empty = localized default ("AI can make mistakes. Review before inserting.") |
| `quickActions` | `AIQuickAction[]` | `null` | Items of the `AIQuickActions` dropdown. `null` = built-in list; `[]` = empty dropdown |
| `attachmentSettings` | `AIAttachmentSettingsModel` | see below | Files attached to prompts |

`attachmentSettings` (`AIAttachmentSettings`):

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | `boolean` | `true` | Shows "Add photos & files" in the `+` menu and allows paste/drop of files |
| `allowedFileTypes` | `string` | `''` | Comma-separated extensions (`.pdf,.png`), MIME types or patterns (`image/*`). Empty = built-in list |
| `maxFileSize` | `number` | `20971520` (20 MB) | Largest file in bytes |
| `maximumCount` | `number` | `5` | Most files per prompt |

Component-level members related to AI Assist (on `<RichTextEditorUIComponent>`, not inside `aiAssistSettings`):
`beforeAIPromptSend` (event), `aiResponseError` (event), `beforeCommandExecute` with command `'insertAIContent'`
(event), and the method `executeAIPrompt(prompt, context?)`.

Note: `Transport`, `ModelInfo`, `Skill`, `Connector`, `PersistenceAdapter`, `AgentOpenAIProvider`,
`CallbackTransport`, `RunRequest`, `RunSink` and `LocalPersistence` are defined in `@syncfusion/ej2-interactive-chat`,
not in this package's source. The shapes used below are the ones the product's own demo and tests use.

## Connect a backend securely (proxy pattern)

**Never put an OpenAI / Azure OpenAI / any provider API key in client code** (React bundles, env vars prefixed
`VITE_` / `REACT_APP_` / `NEXT_PUBLIC_`, or `localStorage`). Everything in the bundle is public. Point the provider
at your own server endpoint; the server authenticates the user, adds the key, and calls the AI service.

```
Browser (RichTextEditorUIComponent) --> /api/ai/... (your server: auth, rate limit, key) --> OpenAI / Azure OpenAI / other
```

### Option A: AgentOpenAIProvider pointed at your proxy

The simplest option: the built-in provider sends OpenAI-style requests to `url`; your server forwards them with the key.

```tsx
import { AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';

const provider = new AgentOpenAIProvider({ url: '/api/ai/responses', defaultModel: 'gpt-4.1-mini' });
```

Note: `url` is confirmed by the UG; `defaultModel` and the endpoint name `/api/ai/responses` come from the product
demo, which suggests the provider speaks the OpenAI Responses API format. The exact request/stream format is
defined by `@syncfusion/ej2-interactive-chat`; confirm it in that package's documentation before writing a
pass-through proxy. If you cannot confirm it, use Option B, where you own the wire format.

Pass-through proxy sketch (Node 18+, Express), forwarding the body and streaming the reply back unchanged:

```ts
// server.ts  (runs on your server, never in the browser)
import express from 'express';
import { Readable } from 'stream';

const app = express();
app.use(express.json({ limit: '2mb' }));

app.post('/api/ai/responses', async (req, res) => {
    // 1. Authenticate your user here (session cookie, JWT, ...). Reject if not allowed.
    // 2. Optionally enforce a model allow-list and size limits on req.body.
    const upstream = await fetch('https://api.openai.com/v1/responses', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            Authorization: 'Bearer ' + process.env.OPENAI_API_KEY   // key stays on the server
        },
        body: JSON.stringify(req.body)
    });
    res.status(upstream.status);
    res.setHeader('Content-Type', upstream.headers.get('content-type') || 'application/json');
    if (upstream.body) {
        Readable.fromWeb(upstream.body as any).pipe(res);
    } else {
        res.end();
    }
});

app.listen(3001);
```

### Option B: CallbackTransport with your own API contract (OpenAI, Azure OpenAI, anything)

Subclass `CallbackTransport` and stream the reply into the `RunSink`. You define the request JSON your server
accepts, so the same client works with OpenAI, Azure OpenAI, a local model or an internal service.

`RunSink` members used by the product demo/tests: `started(id)`, `text(chunk)`, `error(message, code)`,
`finish('complete' | 'stopped' | 'error')`, `cancelled` (boolean), `onCancel(callback)`.
`RunRequest.history` is the conversation: items with `role` (`'user'`, ...) and `content`. When the prompt has
editor context, the editor prepends it to the last user turn as `Document:\n"""\n<content>\n"""\n\n<prompt>`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, AIAssistSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { CallbackTransport, RunRequest, RunSink } from '@syncfusion/ej2-interactive-chat';

class ProxyTransport extends CallbackTransport {
    constructor(endpoint: string, getToken: () => string) {
        super((req: RunRequest, sink: RunSink): void => {
            const controller = new AbortController();
            sink.onCancel(() => controller.abort());
            sink.started('proxy');

            fetch(endpoint, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + getToken() },
                body: JSON.stringify({
                    messages: (req.history || []).map((h: { role: string; content: string }) => ({ role: h.role, content: h.content }))
                }),
                signal: controller.signal
            }).then(async (response: Response) => {
                if (!response.ok || !response.body) {
                    sink.error('AI request failed (' + response.status + ')', response.status === 429 ? 'rate_limited' : 'http_' + response.status);
                    sink.finish('error');
                    return;
                }
                // Server streams plain text chunks.
                const reader = response.body.getReader();
                const decoder = new TextDecoder();
                for (;;) {
                    const { done, value } = await reader.read();
                    if (done || sink.cancelled) { break; }
                    sink.text(decoder.decode(value, { stream: true }));
                }
                sink.finish(sink.cancelled ? 'stopped' : 'complete');
            }).catch((err: Error) => {
                if (sink.cancelled) {
                    sink.finish('stopped');
                } else {
                    sink.error(err.message, 'network_error');
                    sink.finish('error');
                }
            });
        });
    }
}

const aiAssistSettings: AIAssistSettingsModel = {
    provider: new ProxyTransport('/api/ai/chat', () => sessionStorage.getItem('token') || ''),
    promptSuggestions: ['Summarize this document', 'Suggest a title', 'List the action items']
};

const toolbarSettings: ToolbarSettingsModel = { items: ['AIQuickActions', 'AIAssist', '|', 'Bold', 'Italic'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[standardExtension]}
            aiAssistSettings={aiAssistSettings}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

Server for Option B (Node 18+, Express). It turns `{ messages }` into a streamed chat completion and writes
plain text chunks. Choose OpenAI or Azure OpenAI with environment variables; keys never leave the server.

```ts
// server.ts
import express from 'express';

const app = express();
app.use(express.json({ limit: '2mb' }));

function upstreamRequest(messages: object[]): { url: string; headers: Record<string, string>; body: object } {
    if (process.env.AZURE_OPENAI_ENDPOINT) {
        // Azure OpenAI: deployment name in the URL, 'api-key' header.
        return {
            url: process.env.AZURE_OPENAI_ENDPOINT + '/openai/deployments/' + process.env.AZURE_OPENAI_DEPLOYMENT +
                '/chat/completions?api-version=' + process.env.AZURE_OPENAI_API_VERSION,
            headers: { 'Content-Type': 'application/json', 'api-key': process.env.AZURE_OPENAI_API_KEY as string },
            body: { messages, stream: true }
        };
    }
    return {
        url: 'https://api.openai.com/v1/chat/completions',
        headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + process.env.OPENAI_API_KEY },
        body: { model: process.env.OPENAI_MODEL || 'gpt-4o-mini', messages, stream: true }
    };
}

app.post('/api/ai/chat', async (req, res) => {
    // Authenticate the caller (verify req.headers.authorization) and rate-limit here.
    const messages = [
        { role: 'system', content: 'You help edit documents. Answer in Markdown.' },
        ...(Array.isArray(req.body.messages) ? req.body.messages : [])
    ];
    const { url, headers, body } = upstreamRequest(messages);
    const upstream = await fetch(url, { method: 'POST', headers, body: JSON.stringify(body) });
    if (!upstream.ok || !upstream.body) {
        res.status(upstream.status).end();
        return;
    }
    res.setHeader('Content-Type', 'text/plain; charset=utf-8');
    const reader = upstream.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';
    for (;;) {
        const { done, value } = await reader.read();
        if (done) { break; }
        buffer += decoder.decode(value, { stream: true });
        const lines = buffer.split('\n');
        buffer = lines.pop() || '';
        for (const line of lines) {
            const data = line.replace(/^data:\s*/, '').trim();
            if (!data || data === '[DONE]') { continue; }
            const delta = JSON.parse(data).choices?.[0]?.delta?.content;
            if (delta) { res.write(delta); }
        }
    }
    res.end();
});

app.listen(3001);
```

Responses are treated as Markdown and converted to HTML before insertion, so ask the model for Markdown.

## Quick actions

`quickActions` replaces the built-in `AIQuickActions` menu. Each `AIQuickAction` (from `src/common/interface.ts`):

| Field | Type | Description |
|---|---|---|
| `id` | `string` | Unique id; reported as `quickAction` in `beforeAIPromptSend` |
| `text` | `string` | Menu text |
| `iconCss` | `string` | Icon classes |
| `prompt` | `string` | Prompt sent. An item with neither `prompt` nor `items` opens AI Chat with the prompt input focused. Ignored when `items` is set |
| `context` | `'Auto' \| 'Selection' \| 'Document' \| 'None'` | Editor content sent. `'Selection'` items are disabled when nothing is selected |
| `skill` | `string` | Id of a skill from `aiAssistSettings.skills` applied to the prompt |
| `items` | `AIQuickAction[]` | Submenu |
| `separator` | `boolean` | Renders a separator line |

Built-in menu (when `quickActions` is `null`): Ask AI; Chat commands (Summarize, Explain, Find action items,
Suggest a title); Improve writing; Continue writing; Fix grammar & spelling; Adjust length (Make shorter, Make
longer); Change tone (Professional, Casual, Friendly, Confident); Translate (English, French, German, Spanish,
Hindi, Japanese). All built-ins use `context: 'Auto'`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, aiAssistExtension, AIAssistSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';

const aiAssistSettings: AIAssistSettingsModel = {
    provider: new AgentOpenAIProvider({ url: '/api/ai/responses' }),
    quickActions: [
        { id: 'ask', text: 'Ask AI', iconCss: 'e-icons e-ai-chat' },
        { id: 'summarize', text: 'Summarize', prompt: 'Summarize the text', context: 'Selection' },
        {
            id: 'tone', text: 'Change tone', items: [
                { id: 'formal', text: 'Formal', prompt: 'Rewrite the text in a formal tone', context: 'Selection' },
                { id: 'friendly', text: 'Friendly', prompt: 'Rewrite the text in a friendly tone', context: 'Selection' }
            ]
        },
        { separator: true },
        { id: 'title', text: 'Suggest a title', prompt: 'Suggest a title for this document', context: 'Document' },
        { id: 'legal', text: 'Legal review', prompt: 'Review this for legal risks', context: 'Document', skill: 'legal-review' }
    ],
    skills: [{ id: 'legal-review', name: 'Legal review', description: 'Flags risky clauses', sample: 'Review this contract' }]
};

const toolbarSettings: ToolbarSettingsModel = { items: ['AIQuickActions', 'AIAssist'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[basicExtension, aiAssistExtension]}
            aiAssistSettings={aiAssistSettings}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

## Models, skills, connectors and prompt suggestions

The AI Chat panel has three views: Chat, History and Skills & connectors.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, AIAssistSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';

const aiAssistSettings: AIAssistSettingsModel = {
    provider: new AgentOpenAIProvider({ url: '/api/ai/responses' }),
    models: [
        { id: 'gpt-4o', name: 'GPT-4o' },
        { id: 'gpt-4o-mini', name: 'GPT-4o mini' }
    ],
    selectedModel: 'gpt-4o-mini',
    skills: [
        { id: 'proofread', name: 'Proofread', description: 'Fix spelling and grammar', sample: 'Proofread the selection' },
        { id: 'outline', name: 'Outline', description: 'Turn notes into an outline', sample: 'Outline this document' }
    ],
    connectors: [
        { id: 'web', name: 'Web search', description: 'Search the public web', tools: [{ id: 'search' }] }
    ],
    allowCustomConnectors: false,
    promptSuggestions: ['Summarize this document', 'List the action items'],
    promptPlaceholder: 'Ask about this contract',
    disclaimerContent: 'AI output may be inaccurate. Review before inserting.',
    enableSpeechToText: true
};

const toolbarSettings: ToolbarSettingsModel = { items: ['AIQuickActions', 'AIAssist', '|', 'Bold', 'Italic'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[standardExtension]}
            aiAssistSettings={aiAssistSettings}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

Notes:
- `ModelInfo`, `Skill` and `Connector` field names above (`id`, `name`, `description`, `sample`, `tools`, and for
  remote connectors `serverUrl`, `status`) are taken from the product demo; they are defined by
  `@syncfusion/ej2-interactive-chat`.
- Skills and connectors are offered to the provider; whether a model actually uses tools depends on your provider
  and backend. The editor sends no requests of its own for them.
- `allowCustomConnectors: true` lets end users register arbitrary remote MCP servers; enable only if your
  backend/provider is designed for it.

## Chat history and persistence

- `enableHistory` (default `true`) shows the History view (search, rename, delete, clear all).
- By default conversations, drafts and preferences are kept in browser storage (keyed by the editor). Set
  `persistenceAdapter` to change that, e.g. a `LocalPersistence` with your own key (from
  `@syncfusion/ej2-interactive-chat`, as in the product demo), or your own `PersistenceAdapter` implementation that
  stores conversations on your server.
- Turn history off for privacy-sensitive apps: `enableHistory: false` (conversations may still be kept in the
  adapter; supply a non-persisting adapter if nothing may be stored).

```tsx
import { LocalPersistence, AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';
import { AIAssistSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const aiAssistSettings: AIAssistSettingsModel = {
    provider: new AgentOpenAIProvider({ url: '/api/ai/responses' }),
    persistenceAdapter: new LocalPersistence('my-app-ai-chats'),
    enableHistory: true
};
```

## Attachments

The editor does not upload files. Attachments go to the `provider` (its `upload` / `removeUpload`); the built-in
providers keep the file in the browser and send it with the prompt. A custom provider can override both to store
files on your server. `attachmentSettings` only sets the limits the prompt input checks.

```tsx
const aiAssistSettings: AIAssistSettingsModel = {
    provider: new AgentOpenAIProvider({ url: '/api/ai/responses' }),
    attachmentSettings: {
        enable: true,
        allowedFileTypes: '.pdf,.docx,image/*',
        maxFileSize: 5 * 1024 * 1024,   // 5 MB
        maximumCount: 3
    }
};
// Disable attachments entirely: attachmentSettings: { enable: false }
```

## Send prompts programmatically: executeAIPrompt

`executeAIPrompt(prompt: string, context?: AIPromptContextType): void` opens AI Chat and sends the prompt. Requires
the AI Assist extension to be loaded (otherwise it does nothing). `context` defaults to `'Auto'`.

| Context | Content sent |
|---|---|
| `'Auto'` | The selection when text is selected, otherwise the document |
| `'Selection'` | The selected text (plain text) |
| `'Document'` | The whole document: Markdown when `markdownExtension` is loaded, otherwise plain text |
| `'None'` | No editor content |

There is no `commands()` builder method for AI; use `executeAIPrompt`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, AIAssistSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';

const aiAssistSettings: AIAssistSettingsModel = { provider: new AgentOpenAIProvider({ url: '/api/ai/responses' }) };

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    return (
        <div>
            <button onClick={() => editorRef.current?.executeAIPrompt('Summarize this document', 'Document')}>Summarize</button>
            <button onClick={() => editorRef.current?.executeAIPrompt('Fix grammar and spelling', 'Selection')}>Fix selection</button>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={[standardExtension]}
                aiAssistSettings={aiAssistSettings}
                toolbarSettings={{ items: ['AIAssist', '|', 'Bold', 'Italic'] }}
            />
        </div>
    );
}

export default App;
```

## Events

All are component props (not inside `aiAssistSettings`).

| Event | Raised | Arguments |
|---|---|---|
| `beforeAIPromptSend` | Before a prompt is sent (from AI Chat, a quick action or `executeAIPrompt`). Cancelable | `AIPromptSendEventArgs`: `prompt`, `context` (`type`: `'Selection' \| 'Document' \| 'None'`, `content`), `skill` (id or `''`), `connectors` (ids), `quickAction` (id or `''` when typed), `cancel` |
| `aiResponseError` | A response failed | `AIResponseErrorEventArgs`: `messageId`, `prompt`, `error` (message), `code` (e.g. `rate_limited`, `no_provider`) |
| `beforeCommandExecute` with `command === 'insertAIContent'` | Before a response is inserted (Insert / Replace buttons). Cancelable; `value` may be changed | `value`: `content` (HTML), `mode` (`'Insert' \| 'Replace'`), `messageId`; plus `cancel`, `source`, `isInteracted` |
| `commandExecuted` with `command === 'insertAIContent'` | After insertion | `status`, `documentChanged`, `value` |

`args.context.content` can be edited in `beforeAIPromptSend` (redact data, trim size), and setting
`args.context.type = 'None'` sends no editor content.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, AIAssistSettingsModel, AIPromptSendEventArgs,
    AIResponseErrorEventArgs, BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';

const aiAssistSettings: AIAssistSettingsModel = { provider: new AgentOpenAIProvider({ url: '/api/ai/responses' }) };

const EMAIL = /[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/gi;

const beforeAIPromptSend = (args: AIPromptSendEventArgs) => {
    if (args.context.content.length > 20000) {
        args.cancel = true;                       // too large: refuse
        return;
    }
    args.context.content = args.context.content.replace(EMAIL, '[email]');   // redact PII
};

const aiResponseError = (args: AIResponseErrorEventArgs) => {
    if (args.code === 'rate_limited') {
        alert('The AI service is busy. Try again in a minute.');
    } else {
        console.error('AI error', args.code, args.error);
    }
};

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'insertAIContent') {
        // Strip scripts/iframes as defense in depth and tag inserted AI content.
        args.value.content = args.value.content.replace(/<(script|iframe)[\s\S]*?<\/\1>/gi, '');
        console.log('Inserting AI response in ' + args.value.mode + ' mode');
    }
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[standardExtension]}
            aiAssistSettings={aiAssistSettings}
            toolbarSettings={{ items: ['AIQuickActions', 'AIAssist'] }}
            beforeAIPromptSend={beforeAIPromptSend}
            aiResponseError={aiResponseError}
            beforeCommandExecute={beforeCommandExecute}
        />
    );
}

export default App;
```

## Common use cases

| Requirement | How |
|---|---|
| AI with your own OpenAI/Azure key | Proxy pattern: provider points at your server; key in server env vars only |
| Only "Improve writing" and "Fix grammar" in the menu | `quickActions: [{ id, text, prompt, context: 'Selection' }, ...]` |
| Hide the quick actions menu but keep chat | Omit `AIQuickActions` from `toolbarSettings.items`; keep `AIAssist` |
| A "Summarize" button outside the editor | `editorRef.current?.executeAIPrompt('Summarize this document', 'Document')` |
| Never send the document to the AI | `beforeAIPromptSend`: `args.context.type = 'None'` (or `args.context.content = ''`) |
| Redact PII / limit size before sending | Edit `args.context.content` or set `args.cancel = true` in `beforeAIPromptSend` |
| Audit who inserted AI text | `commandExecuted` with `command === 'insertAIContent'` (`value.messageId`, `value.mode`) |
| Block AI insertion in some sections / for some users | `beforeCommandExecute`: `insertAIContent` → `args.cancel = true` |
| Friendly message on quota errors | `aiResponseError`: check `args.code` |
| Model picker | `models: [{ id, name }]`, `selectedModel` |
| No chat history stored | `enableHistory: false` and a non-persisting `persistenceAdapter` |
| Only images up to 2 MB as attachments | `attachmentSettings: { allowedFileTypes: 'image/*', maxFileSize: 2097152 }` |
| No attachments | `attachmentSettings: { enable: false }` |
| AI available without other standard features | `extensions={[basicExtension, aiAssistExtension]}` |

## Pitfalls and troubleshooting

| Problem | Cause and fix |
|---|---|
| Every prompt fails, `aiResponseError` code `no_provider` | `aiAssistSettings.provider` not set |
| `AIAssist` / `AIQuickActions` button missing | Not in `toolbarSettings.items`, or AI Assist not loaded (`basicExtension` alone does not include it) |
| `executeAIPrompt` does nothing | AI Assist extension not loaded |
| A quick action is disabled | It uses `context: 'Selection'` and nothing is selected |
| Insert / Replace does nothing | Editor is `readOnly` or disabled, or `beforeCommandExecute` cancelled `insertAIContent` |
| Response formatting looks odd | Responses are rendered as Markdown and converted to HTML; ask the model for Markdown |
| API key visible in DevTools / bundle | Key was put in client code. Move it to the server proxy and rotate the key |
| CORS errors calling the AI service | The browser should call only your own origin (`/api/...`); the server calls the AI service |
| Settings change has no effect / provider re-created each render | Define `aiAssistSettings` outside the component or `useMemo` it |
| Wrong old API names | There is no `aiAssistantSettings` or `AIAssistant` toolbar item; use the names in this file |
