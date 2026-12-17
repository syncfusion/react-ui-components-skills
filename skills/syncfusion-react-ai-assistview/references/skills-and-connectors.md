# Skills and Connectors

## Overview
Connectors group tools (search service, company system, MCP server). Skills are reusable instructions invoked with `/`. Users manage both in the Skills & connectors view. This replaces the old Mentions feature (`mentionSelect` remains in source for compatibility). Composer tools are toggles in the composer.

## Properties
| Name | Type | Default |
|---|---|---|
| connectors | Connector[] | [] |
| skills | Skill[] | [] |
| composerTools | ComposerTool[] | [] |
| allowCustomConnectors | boolean | false |

`Connector`: `id`, `name`, `glyph?`, `color?`, `transport?`, `status?` ('connected' \| 'needs_auth' \| 'error'), `enabled?`, `description?`, `tools: ConnectorTool[]`, `serverUrl?`, `authorization?`, `custom?`, `defaultPermission?` (allow/ask/block), `capability?` ('webSearch' \| 'imageGeneration' \| 'mcpServers').
`ConnectorTool`: `id`, `description?`, `effect?`, `permission?`, `untrusted?`, `destructive?`.
`Skill`: `id`, `name`, `description?`, `tools?` (`{ [connectorId]: string[] }`), `sample?`, `instructions?`.
`ComposerTool`: `id`, `name`, `icon?`, `description?`, `exclusiveWith?`, `instructions?`, `tools?`.

## Events
- `customConnectorAdd` (`CustomConnectorAddEventArgs`): `connectorName`, `url`, `headers`, plus `status` and `cancel`; fires when the user adds a remote MCP server and the provider has no `connect` method.
- `promptRequest` args carry `mentions?: string[]`, `tools?: string[]`.

## Methods
None dedicated.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      promptPlaceholder="Type @ for connectors or / for skills"
      connectors={[{ id: 'crm', name: 'CRM', enabled: true, tools: [{ id: 'find_customer', effect: 'read' }] }]}
      skills={[{ id: 'summarize', name: 'Summarize', instructions: 'Summarize in 3 bullets.' }]}
      composerTools={[{ id: 'search', name: 'Web search', tools: ['web_search'] }]}
      allowCustomConnectors={true}
      customConnectorAdd={(e) => console.log(e.connectorName, e.url)}
    />
  );
}
```

## Default behaviour
Empty `connectors` falls back to provider connectors. `@` lists connectors, `/` lists skills.

## Edge cases
- UG says skill fields are `id,name,description,instructions`; source also has `tools` and `sample`.
- UG connector fields omit `color`, `glyph`, `defaultPermission`, `capability`.
- Marked connectors (`capability`) hide when the selected model's provider lacks it.

## Restrictions
`authorization` is kept in memory only, never saved with preferences.

## Best practices
Grant connectors minimal tools; mark irreversible ones `destructive`.
