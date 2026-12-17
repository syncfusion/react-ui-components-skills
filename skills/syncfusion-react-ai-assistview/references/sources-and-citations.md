# Sources and Citations

## Overview
References like `[1]` in a response render as citation chips linked to sources (title, domain, snippet).

## Properties
| Name | Type | Default |
|---|---|---|
| sources (per Prompt/response `details`) | Source[] | [] |
| showCitations | boolean | true |
| trustedLinkDomains | string[] | [] |
| confirmExternalLinks | boolean | true |

`Source`: `title`, `url`, `domain`, `snippet?`, `index?` (citation number; defaults to 1-based position).
`sources` is a field of `PromptModel` (`prompts`) and of `ResponseDetails` passed to `addPromptResponse`.

## Events
None dedicated; link opening goes through the external-link confirmation.

## Methods
`addPromptResponse(response, isFinalUpdate?, details?)` where `details.sources` supplies sources.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      showCitations={true}
      trustedLinkDomains={['learn.microsoft.com']}
      confirmExternalLinks={true}
      prompts={[{
        prompt: 'What is EJ2?',
        response: 'EJ2 is a UI suite [1].',
        sources: [{ title: 'Docs', url: 'https://ej2.syncfusion.com', domain: 'ej2.syncfusion.com', snippet: 'Overview' }]
      }]}
    />
  );
}
```

## Default behaviour
Chips on; external links ask for confirmation unless domain is trusted.

## Edge cases
- Missing `index` uses array position.
- `[n]` without a matching source stays plain text.

## Restrictions
UG vs source: UG calls `sources` a component property; in source it is a field of `PromptModel` / `ResponseDetails`, not a top-level property.

## Best practices
List only domains you control in `trustedLinkDomains`.
