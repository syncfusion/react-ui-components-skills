# Citation Viewer (React)

## Overview

Turns citation markers in an answer into chips that open a preview, list or detail view of sources (quote, page, region, metadata).

React component / class: `CitationViewerPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new CitationViewerPrimitive(options, hostElement)` (or `new CitationViewerPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `sources` | `CitationSource[] (id, index, title, url, siteName, iconUrl, documentName, page, section, quote, contextBefore, contextAfter, previewUrl, publishedAt, score; plus region/regions/metadata)` | `[]` |
| `pillLabel` | `CitationPillLabel (Title, SiteName, Index)` | `'Title'` |
| `openOnHover` | `boolean` | `true` |
| `hoverDelay` | `number` | `300` |
| `showMetadata` | `boolean` | `true` |
| `showContext` | `boolean` | `true` |
| `showRegion` | `boolean` | `true` |
| `pageLinkFormat` | `string` | `'#page={page}'` |
| `popupMode` | `FloatingMode` | `'Auto'` |
| `popupContainer` | `string \| HTMLElement` | `null` |
| `popupWidth` | `string` | `''` |
| `listIconCss, previousIconCss, nextIconCss, closeIconCss, openIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `beforeOpen` | `CitationBeforeOpenEventArgs` | trigger, view, index, source, cancel |
| `opened` | `CitationOpenEventArgs` | view, index, pinned |
| `closed` | `CitationCloseEventArgs` | view, index, reason |
| `sourceChange` | `CitationSourceChangeEventArgs` | previousIndex, index, source, isInteracted |
| `sourceOpen` | `CitationSourceOpenEventArgs` | source, url, page, cancel |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `open` | (index?) opens a source. |
| `close` | Closes. |
| `next / previous` | Move between sources. |
| `showList` | Switches to the list view. |
| `destroy` | Removes the primitive. |
| `CitationViewerPrimitive.attach` | static (container, sources?, options?) returns CitationAttachment { instances, sources, update(sources?), destroy() }. |

## Templates

`pillTemplate`, `previewTemplate`, `listItemTemplate`, `detailTemplate`, `metadataTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { CitationViewerPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const answer = hostRef.current as HTMLElement;
        answer.innerHTML = 'Opened items receive store credit [1][2].';
        const attachment: any = CitationViewerPrimitive.attach(answer, [
            { id: 'handbook', index: 1, title: 'Employee handbook', url: 'https://docs.contoso.com/hr/handbook.pdf',
              page: 14, quote: 'Store credit is issued for opened items.' },
            { id: 'faq', index: 2, title: 'Returns FAQ', url: 'https://support.contoso.com/returns-faq' }
        ], { showMetadata: false });
        return () => { attachment.destroy(); answer.textContent = ''; };
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- `attach` finds `[n]` markers (and links/attributes per `markers`) and replaces them with chips.
- Hover/focus/click opens the preview; Esc or outside click closes.

## Edge cases

- Markers without a matching source are left as text.
- Calling `attach` again on the same container with same options reuses the attachment.
- `closed.reason` tells why it closed (Close, Esc, Outside, ...).

## Restrictions

- No JSX component; wrap `attach` in an effect with a ref to a real element.
- `attach` writes to the container DOM; do not let React re-render that node's children.

## Best practices

- Call `attachment.update(sources)` when sources stream in.
- Always call `attachment.destroy()` on cleanup.

## UG vs source

- UG lists `regions`/`metadata` as top-level; in source they are on each `CitationSource` (and `region`). Source wins. UG omits the static `attach` options (`markers`, `markerPattern`, `linkFilter`, `linkDisplay`), though its sample uses `attach`.
