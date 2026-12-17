# Security Reference

## Table of Contents
- [Overview](#overview)
- [Credentials](#credentials)
- [AI connection mode](#ai-connection-mode)
- [Network requests](#network-requests)
- [Imported workflows](#imported-workflows)
- [Rendering](#rendering)

## Overview

Workflows run in the user's browser and make real network calls. Review these points before production use.

## Credentials

- Don't put production secrets in client code or workflow files. Workflows save credential names (e.g. **Auth Reference** of an API Request step), not secrets.
- Add authentication in the `beforeRequestSend` event or in a backend the requests route through. See [host-integration.md](host-integration.md#intercept-requests).
- AI step keys and credential header values are removed on export; other settings (e.g. custom step fields) are exported as entered. See [import-export.md](import-export.md#values-removed-on-export).
- Values whose names look like secrets (`password`, `token`, `apiKey`) are masked in the execution log.

## AI connection mode

`executionSettings.aiConnectionMode` sets how AI steps and AI Assist reach the AI provider.

| Value | Description |
|---|---|
| `'Server'` (default) | AI steps send requests to the backend in their **Server URL** setting; AI Assist uses its Server mode. Backend calls the provider and keeps the key. Use in production. |
| `'Direct'` | AI steps show **Provider**, **Model**, **API Key** settings; AI Assist uses Direct mode. Browser calls provider with the key (readable by page users). Development only. |

```tsx
type WorkflowProps = React.ComponentProps<typeof WorkflowDesignerComponent>;

const executionSettings: WorkflowProps['executionSettings'] = { aiConnectionMode: 'Server' };
<WorkflowDesignerComponent
    id="workflow"
    height="500px"
    executionSettings={executionSettings}
/>
```

## Network requests

- API Request steps use Fetch `credentials: 'omit'`: the browser never adds the page's cookies or HTTP auth, so an imported/shared workflow can't act as the signed-in user. Explicitly configured headers (e.g. `Authorization`) are still sent.
- Use `beforeRequestSend` as your policy point: allow only known hosts, route via proxy, or block.
- Target servers must allow CORS from your page.

## Imported workflows

A workflow file can contain API Request steps calling any URL. Treat files from unknown sources as untrusted, restrict hosts in `beforeRequestSend`, and review before running.

## Rendering

- Sticky-note Markdown is HTML-escaped before display.
- Expressions can't call functions or reach prototypes/global objects.
- Content returned by a [step template](step-templates.md) is inserted as provided; escape step names and settings before adding them to an HTML string.
