# Model Selector (React)

## Overview

Picks an AI model and optional thinking level or saved profile, grouped by provider; usable in a composer.

React component / class: `ModelSelectorPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new ModelSelectorPrimitive(options, hostElement)` (or `new ModelSelectorPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `models` | `ModelOption[] (id, name, provider, description, info, contextWindow, price, meta, capabilities, thinkingLevels, defaultThinking, lockedReason, hidden, keywords, icons)` | `[]` |
| `providers` | `ModelProvider[] (id, name, iconCss, iconUrl)` | `[]` |
| `profiles` | `ModelProfile[] (id, name, description, iconCss, model, thinking)` | `[]` |
| `value` | `string` | `''` |
| `thinking` | `string` | `''` |
| `profile` | `string` | `''` |
| `restrictedModels` | `RestrictedModelsMode (Disable, Hide)` | `'Disable'` |
| `searchable` | `boolean` | `false` |
| `groupByProvider` | `boolean` | `false` |
| `showProviderFilter` | `boolean` | `false` |
| `showDescription, showMeta, showCapabilities, showThinking, showThinkingOnTrigger` | `boolean` | `true` |
| `placeholder` | `string` | `''` |
| `disabled` | `boolean` | `false` |
| `popupMode` | `FloatingMode` | `'Auto'` |
| `popupContainer` | `string \| HTMLElement` | `null` |
| `popupWidth` | `string` | `''` |
| `capabilityIconCss` | `{ [capability]: string }` | `null` |
| `checkIconCss, lockIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `change` | `ModelChangeEventArgs` | previousModel, model, previousThinking, thinking, profile, isInteracted, cancel |
| `thinkingChange` | `ModelThinkingEventArgs` | model, previousThinking, thinking, cancel |
| `lockedSelect` | `ModelLockedEventArgs` | model, reason |
| `beforeOpen` | `ModelBeforeOpenEventArgs` | cancel |
| `opened` | `Object` | list opened |
| `closed` | `Object` | list closed |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `open` | Opens the list. |
| `close` | Closes it. |
| `getSelectedModel` | Returns the selected ModelOption. |
| `destroy` | Removes the primitive. |

## Templates

`triggerTemplate`, `itemTemplate`, `profileTemplate`, `emptyTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { ModelSelectorPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const selector: any = new ModelSelectorPrimitive({
            models: [
                { id: 'claude-opus', name: 'Claude Opus', provider: 'anthropic', info: 'Most capable',
                  thinkingLevels: ['Low', 'Med', 'High'], defaultThinking: 'Med' },
                { id: 'claude-haiku', name: 'Claude Haiku', provider: 'anthropic', info: 'Fastest' }
            ],
            providers: [{ id: 'anthropic', name: 'Anthropic' }],
            value: 'claude-opus', thinking: 'High'
        });
        selector.appendTo(hostRef.current);
        return () => selector.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Shows trigger with current model; thinking level shows on the trigger when `showThinkingOnTrigger`.
- Models with `lockedReason` are disabled (or hidden with `restrictedModels: Hide`).

## Edge cases

- A model without `thinkingLevels` has no thinking choice.
- Selecting a locked model fires `lockedSelect` only.

## Restrictions

- No JSX component. UG uses `new ...()` then `appendTo`.

## Best practices

- Keep `value`/`thinking` in app state and pass to your API.
- Provide `keywords` for search.

## UG vs source

- UG lists `thinkingLevels` and `capabilities` at selector level; in source these live on each `ModelOption`, and no selector-level `thinkingLevels`/`capabilities` property exists. Source wins. UG model sample uses `info`, which exists in source.
