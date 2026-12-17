# Agent Selector (React)

## Overview

Chooses an agent (Select mode) or also delegates a task to it (Delegate mode), as a dropdown or list, with availability and capabilities.

React component / class: `AgentSelectorPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new AgentSelectorPrimitive(options, hostElement)` (or `new AgentSelectorPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `agents` | `AgentOption[] (id, name, role, description, instructions, model, category, capabilities, tools AgentTool[], availability Available/Busy/Offline, availabilityText, lockedReason, hidden, icons)` | `[]` |
| `value` | `string` | `''` |
| `mode` | `AgentSelectorMode (Select, Delegate)` | `'Select'` |
| `display` | `AgentSelectorDisplay (Dropdown, List)` | `'Dropdown'` |
| `unavailableAgents` | `UnavailableAgentsMode (Disable, Hide)` | `'Disable'` |
| `searchable` | `boolean` | `false` |
| `groupByCategory` | `boolean` | `false` |
| `showRole, showAvailability, showModel, showCapabilities` | `boolean` | `true` |
| `showDetails` | `boolean` | `false` |
| `maxCapabilities` | `number` | `3` |
| `task` | `string` | `''` |
| `requireTask` | `boolean` | `true` |
| `placeholder, taskPlaceholder` | `string` | `''` |
| `disabled` | `boolean` | `false` |
| `popupMode` | `FloatingMode` | `'Auto'` |
| `popupContainer` | `string \| HTMLElement` | `null` |
| `popupWidth` | `string` | `''` |
| `capabilityIconCss` | `{ [capability]: string }` | `null` |
| `checkIconCss, lockIconCss, delegateIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `change` | `AgentChangeEventArgs` | previousAgent, agent, isInteracted, cancel |
| `delegate` | `AgentDelegateEventArgs` | agent, task, isInteracted, cancel |
| `unavailableSelect` | `AgentUnavailableEventArgs` | agent, availability, reason |
| `beforeOpen` | `AgentBeforeOpenEventArgs` | cancel |
| `opened` | `Object` | list opened |
| `closed` | `Object` | list closed |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `open` | Opens the list. |
| `close` | Closes it. |
| `getSelectedAgent` | Returns the selected AgentOption. |
| `delegateTask` | (task?) delegates to selected agent. |
| `destroy` | Removes the primitive. |

## Templates

`triggerTemplate`, `itemTemplate`, `detailsTemplate`, `emptyTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { AgentSelectorPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const selector: any = new AgentSelectorPrimitive({
            agents: [
                { id: 'general', name: 'General assistant', role: 'Answers questions', model: 'Claude Sonnet', capabilities: ['Chat'] },
                { id: 'code', name: 'Code reviewer', role: 'Reviews PRs', availability: 'Busy', availabilityText: '3 tasks queued' }
            ],
            value: 'general',
            change: (args: any) => { selector.value = args.agent; }
        }, hostRef.current);
        return () => selector.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Dropdown display; `Select` mode; unavailable agents are disabled, not hidden.
- `change` does not persist the value; the app sets `selector.value = args.agent`.

## Edge cases

- Choosing an Offline/locked agent fires `unavailableSelect`, not `change`.
- Delegate needs a task unless `requireTask` is false.
- `hidden` agents are never shown.

## Restrictions

- No JSX component.
- Event arg for `change` is the agent id string, not an object.

## Best practices

- Keep `value` in app state.
- Use `lockedReason`/`availabilityText` to explain restrictions.

## UG vs source

- UG lists `agents` as a plain property; in source it is a @Collection of `AgentOption`. UG omits popup, show*, task and icon props.
