# Generative UI Renderer (React)

## Overview

Renders a JSON UI description (elements or A2UI) from an agent into safe, catalog-driven components, with validation, streaming, patching and data binding. UG-only pages do not exist for it; this file is derived from source.

React component / class: `GenerativeUIRendererPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new GenerativeUIRendererPrimitive(options, hostElement)` (or `new GenerativeUIRendererPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `payload` | `object \| object[] \| string` | `null` |
| `format` | `GenerativeUIFormat (Auto, Elements, A2UI)` | `'Auto'` |
| `data` | `object` | `null` |
| `streaming` | `boolean` | `false` |
| `errorText` | `string` | `''` |
| `a2uiSurfaceId` | `string` | `''` |
| `a2uiCatalogIds` | `string[]` | `[]` |
| `a2uiVersions` | `string[]` | `['0.9.1', '1.0']` |
| `allowedActions` | `string[]` | `[]` |
| `validationMode` | `GenerativeUIValidationMode` | `'Lenient'` |
| `allowDataImageUrls` | `boolean` | `false` |
| `redactionSettings` | `RedactionSettings` | `null` |
| `title` | `string` | `''` |
| `showIssueDetails` | `boolean` | `true` |
| `showRetry` | `boolean` | `true` |
| `limits` | `GenerativeUILimits (maxPayloadBytes 262144, maxNodes 500, maxDepth 16, maxChildren 100, maxStringLength 4000)` | `{}` |
| `errorIconCss, warningIconCss, retryIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `action` | `GenerativeUIActionEventArgs` | action, eventName, nodeId, componentType, params, data, a2uiMessage?, cancel |
| `dataChange` | `GenerativeUIDataChangeEventArgs` | path, value, previousValue, nodeId, cancel |
| `validationComplete` | `GenerativeUIValidationEventArgs` | valid, issues, nodeCount, a2uiErrors? |
| `renderStateChange` | `GenerativeUIRenderStateEventArgs` | previousState, state (Empty, Loading, Partial, Ready, Invalid, Error) |
| `nodeError` | `GenerativeUINodeErrorEventArgs` | nodeId, componentType, error |
| `retry` | `GenerativeUIRetryEventArgs` | errorText, cancel |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `registerComponent` | (name, definition, replace?) adds a component. |
| `unregisterComponent` | (name). |
| `getRegisteredComponents` | Returns names. |
| `registerCatalog` | (catalog, replace = false). |
| `unregisterCatalog` | (id). |
| `getRegisteredCatalogs` | Returns GenerativeUICatalogInfo[]. |
| `validate` | (payload?) returns GenerativeUIIssue[]. |
| `applyPatch` | (ops) applies GenerativeUIPatchOperation[]; returns issues. |
| `destroy` | Removes the primitive. |

## Templates

`emptyTemplate`, `loadingTemplate`, `errorTemplate`, `invalidTemplate`, `unsupportedTemplate`, `nodeErrorTemplate` (`string | Function`, default `null`). Used for the matching render state.

## Usage

```tsx
import * as React from 'react';
import { GenerativeUIRendererPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const renderer: any = new GenerativeUIRendererPrimitive({
            payload: agentJsonPayload,   // object, object[] or JSON string from the agent
            format: 'Auto',
            allowedActions: ['submit'],
            action: (args: any) => { console.log(args.action, args.params); }
        }, hostRef.current);
        // streaming: renderer.applyPatch([...]) or renderer.setProperties({ payload, streaming: true });
        return () => renderer.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Empty state until `payload` set; invalid payloads show the invalid template with issue details.
- Only actions in `allowedActions` are honoured; payload size/node/depth limits apply.
- `validationMode: Lenient` renders what is valid.

## Edge cases

- Unregistered component types fire `nodeError` and use `nodeErrorTemplate`.
- `allowDataImageUrls` false blocks `data:` images.
- A2UI versions outside `a2uiVersions` are reported as issues.

## Restrictions

- No JSX component. Class name/package inferred from the sibling pattern `<Name>Primitive` from `@syncfusion/ej2-react-interactive-chat` (not confirmed by a UG page or React wrapper source).
- Never pass untrusted payloads with a wide `allowedActions`.

## Best practices

- Keep `allowedActions` minimal and handle `action` server-side.
- Use `limits` to bound agent output.
- Use `validate()` before rendering untrusted payloads.

## UG vs source

- No UG page exists. Package/class name is a derived guess from naming pattern; the source class is `GenerativeUIRendererPrimitive` (src/primitives/generative-ui-renderer). The core/model split in index.ts means `GenerativeUILimits` is the public limits type.
