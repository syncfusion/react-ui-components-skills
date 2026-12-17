# Split View, Layouts and Views

## Overview
Source supports two related ideas: (1) `layout` ('Full', 'Embedded', 'Modal') with `openModal`/`closeModal`, and (2) multi-pane chat: the runtime keeps open panes (`panes`, `maxPanes: 6`), and conversations from history can be opened side by side (`openPane` in the runtime). Custom `views` plus `activeView` switch non-chat views.

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| layout | string | 'Full' | `Full` (panel+header+conversation), `Embedded` (conversation only), `Modal` (launcher + popup) |
| views | AssistViewModel[] | - | `type`, `name`, `iconCss`, `viewTemplate` |
| activeView | number | 0 | 0 = conversation / Skills & connectors view; n = n-th custom view |
| showConversationHistory | boolean | false | History panel is the source for panes |

## Events
`viewChange` (`ViewChangeEventArgs`): `activeView`, `previousActiveView`, `cancel`; fires after `activeView` is updated.

## Methods
- `openModal(): void`, `closeModal(): void` (layout 'Modal').

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      layout="Full"
      showConversationHistory={true}
      viewChange={(e) => console.log(e.previousActiveView, '->', e.activeView)}
    />
  );
}
```

## Default behaviour
Single conversation; no split.

## Edge cases
- Pane limit 6; opening beyond leaves panes unchanged.
- Each pane has its own run, draft and queue.

## Restrictions
- No public property/method for split view in source (only runtime `openPane`; users drag from history per UG). Pane limit is not configurable.
- UG vs source: UG covers split view in conversation-history.md; matches source (`maxPanes: 6`).

## Best practices
Enable history for split view; use `Embedded` inside dashboards.
