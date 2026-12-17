# MCP Integration

## Overview
`mcpServers` lists remote Model Context Protocol servers the model can use. Their tools appear as connectors in Skills & connectors; tools ask for approval until allowed. Used by providers with MCP support (OpenAI).

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| mcpServers | McpServer[] | [] | Replaces provider `mcpServers` when set |
| providers | ProviderEntry[] | [] | `{ id: string; provider: Transport }`; models route via `ModelInfo.providerId` |
| provider | Transport | null | Single provider (e.g. `new OpenAIProvider({ url })`) |
| tools | ProviderTool[] | [] | Browser-run functions `{ name, description, parameters, connector, effect, permission, execute }` |
| allowCustomConnectors | boolean | false | Users add servers themselves |

`McpServer`: `id` (letters, digits, `_`, `-`; also server label), `name`, `url`, `description?`, `authorization?` (bearer, in memory only), `headers?`, `glyph?`, `color?`.

## Events
`customConnectorAdd` (see skills-and-connectors.md); `toolApproval`.

## Methods
`executeTool`, `registerClientAction`, `getRuntime()`.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const mcpServers = [{
  id: 'deepwiki', name: 'DeepWiki', url: 'https://mcp.deepwiki.com/mcp', description: 'Repo docs'
}];

export default function App() {
  return <AIAssistViewComponent serverUrl="/api/ai" mcpServers={mcpServers} />;
}
```

## Default behaviour
No MCP servers.

## Edge cases
- Per-tool `permission` default is `ask` for MCP servers.
- UG vs source: `openai-integration.md` doesn't describe `mcpServers`; the fields come from `providers/openai.ts`. The ai-integrations UG folder covers Azure OpenAI/Gemini/LiteLLM/Ollama only (no MCP page).
- Provider-option `mcpServers` is deprecated in favour of the AIAssistView property.

## Restrictions
Keep secrets server-side; `authorization` set client-side is visible to the page.

## Best practices
Proxy MCP via your backend where possible.
