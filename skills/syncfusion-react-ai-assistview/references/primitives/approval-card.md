# Approval Card (React)

## Overview

Asks the user to approve, reject, always-allow or edit an agent action before it runs, with preview, affected items and optional expiry.

React component / class: `ApprovalCardPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new ApprovalCardPrimitive(options, hostElement)` (or `new ApprovalCardPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `title` | `string` | `''` |
| `subtitle` | `string` | `''` |
| `iconCss` | `string` | `''` |
| `risk` | `RiskLevel (Low, Medium, High, Critical)` | `null` |
| `reason` | `string` | `''` |
| `maxVisibleItems` | `number` | `5` |
| `args` | `object` | `null` |
| `editMode` | `ApprovalEditMode (None, Json, Fields, Selection)` | `'Json'` |
| `state` | `ApprovalCardState (Pending, Approved, Rejected, Expired, Cancelled)` | `'Pending'` |
| `busy` | `boolean` | `false` |
| `allowAlwaysAllow` | `boolean` | `false` |
| `requireRejectReason` | `boolean` | `false` |
| `expiresAt` | `number` | `null` |
| `approveText, rejectText, alwaysAllowText` | `string` | `''` |
| `resolvedText` | `{ [state]: string }` | `null` |
| `redactionSettings` | `RedactionSettings` | `null` |
| `showReason, showAffectedItems, showPreview, showResolution` | `boolean` | `true` |
| `preview` | `ApprovalPreview (type None/Command/Json/Text/Fields/Diff, fields, files, bodyKey)` | `{}` |
| `affectedItems` | `ApprovalAffectedItem[] (id, label, description, iconCss, url)` | `[]` |
| `editableFields` | `ApprovalEditField[] (key, label, type, required, pattern, placeholder)` | `[]` |
| `resolution` | `ApprovalResolution` | `{}` |
| `editIconCss, itemIconCss` | `string` | `''` |
| `stateIconCss` | `{ [state]: string }` | `null` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `decision` | `ApprovalDecisionEventArgs` | decision (Approve/Reject/AlwaysAllow), args, edited, selectedItems, reason, cancel |
| `edit` | `ApprovalEditEventArgs` | action (Start/Apply/Cancel), args, selectedItems, cancel |
| `expire` | `ApprovalExpireEventArgs` | expiresAt |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `approve` | Approves. |
| `reject` | (reason?) rejects. |
| `alwaysAllow` | Approves and remembers. |
| `startEdit` | Opens editing. |
| `cancelEdit` | Closes editing. |
| `destroy` | Removes the primitive. |

## Templates

`headerTemplate`, `affectedItemTemplate`, `previewTemplate`, `editTemplate`, `resolvedTemplate`, `footerTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { ApprovalCardPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const card: any = new ApprovalCardPrimitive({
            title: 'Send email', risk: 'Medium', approveText: 'Send', reason: 'Customer asked for confirmation.',
            affectedItems: [{ id: 'ana', label: 'ana@contoso.com', description: 'Recipient' }],
            args: { to: 'ana@contoso.com', subject: 'Your refund' },
            preview: { type: 'Fields', fields: [{ label: 'To', key: 'to' }, { label: 'Subject', key: 'subject' }] },
            editableFields: [{ key: 'to', label: 'To', required: true }],
            decision: (args: any) => card.setProperties({ state: args.decision === 'Reject' ? 'Rejected' : 'Approved' })
        }, hostRef.current);
        return () => card.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Starts `Pending` with Approve/Reject buttons; `alwaysAllow` button only if `allowAlwaysAllow`.
- The card does not change `state` itself; the app sets it after `decision`.

## Edge cases

- `requireRejectReason` forces a reason before reject.
- Passing `expiresAt` raises `expire` once and the card shows Expired.
- `busy` disables actions while the backend responds.
- `decision.edited` is true when edited `args` are returned.

## Restrictions

- Props `fields` and `files` belong to `ApprovalPreview`, not the card root.
- No JSX component.

## Best practices

- Set `redactionSettings` for secrets in `args`.
- Set `busy` during async decisions.
- Pair with Tool Call to show the run afterwards.

## UG vs source

- UG lists root-level `fields` and `files`; in source they are on `preview` (ApprovalPreview). Source wins. UG omits `resolution`, `risk`, `args`, `state`, `busy`, `expiresAt`, templates.
