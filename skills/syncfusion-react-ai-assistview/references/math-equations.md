# Math Equations

## Overview
LaTeX math in responses is rendered with KaTeX (inline and display equations). The output is sanitized (MathML allow-list).

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| libraryLoaders | Loaders | - | `{ katex?: () => Promise<KatexLike>; mermaid?: () => Promise<MermaidLike> }` |

## Events
`assistEvent` with `eventName` `renderError`, `payload` `{ partType: 'math', library: 'katex', reason: 'load' }` (reported once when KaTeX cannot load).

## Methods
None.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const prompts = [{
  prompt: 'Show the quadratic formula',
  response: 'Inline: $E=mc^2$\n\n$$x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}$$'
}];

export default function App() {
  return (
    <AIAssistViewComponent
      prompts={prompts}
      libraryLoaders={{ katex: () => import('katex').then((m) => m.default ?? m) }}
    />
  );
}
```

## Default behaviour
Library resolved from global `window.katex`, else AMD `require(['katex'])`.

## Edge cases
- Load failure shows raw LaTeX and raises `renderError` once.
- Bundlers (Vite/webpack) have no AMD `require`: supply the loader, and import KaTeX CSS yourself.

## Restrictions
Delimiter syntax details are handled by the markdown renderer (not documented in UG); only LaTeX via KaTeX is supported.

## Best practices
Bundle KaTeX via `libraryLoaders` rather than relying on globals.
