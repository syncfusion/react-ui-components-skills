# Mermaid Diagrams

## Overview
A fenced code block with language `mermaid` renders as a diagram card (Diagram / Code / Copy / Open in canvas). Mermaid runs with strict security level and loads lazily on the first diagram. Invalid Mermaid source is repaired and re-rendered.

Supported (UG): flowchart/graph, sequenceDiagram, classDiagram, stateDiagram-v2, erDiagram, xychart-beta, gantt, pie, journey, mindmap, timeline, gitGraph, quadrantChart, sankey-beta, block-beta. Others fall back to raw source.

## Properties
| Name | Type | Default |
|---|---|---|
| libraryLoaders | Loaders | - | `mermaid: () => Promise<MermaidLike>`; `MermaidLike` has `render(id, source): Promise<{ svg: string }>` |

## Events
`assistEvent` `renderError` with `payload` `{ partType: 'diagram', library: 'mermaid', reason: 'load' }`.

## Methods
None.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const prompts = [{
  prompt: 'Draw the login flow',
  response: '```mermaid\nflowchart TD\n  A[Start] --> B{Valid?}\n  B -- yes --> C[Home]\n  B -- no --> D[Error]\n```'
}];

export default function App() {
  return (
    <AIAssistViewComponent
      prompts={prompts}
      libraryLoaders={{
        mermaid: () => import('mermaid').then((m) => m.default)
      }}
    />
  );
}
```

## Default behaviour
Global `window.mermaid`, else AMD `require`.

## Edge cases
Missing library -> raw code view plus `renderError`.

## Restrictions
Strict security level only; init config is not exposed in source.

## Best practices
Lazy-import Mermaid in the loader to keep the main bundle small.
