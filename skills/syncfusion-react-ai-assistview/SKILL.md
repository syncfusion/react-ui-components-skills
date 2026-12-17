---
name: syncfusion-react-ai-assistview
description: Implement the Syncfusion React AI AssistView component. Use this skill to handle AI-powered conversational interfaces, AssistView setup, conversation flow, speech input or output, file attachments, UI customization, state management, chain of thoughts reasoning, generative UI with dynamic tools, response metrics and usage tracking, skills and connectors, tool approval, agent modes, conversation history, citations, math and Mermaid rendering, AI primitives, and AI service integration such as OpenAI or Azure AI in React applications.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
---

# Syncfusion React AI AssistView Component

## Component Overview

The **Syncfusion React AI AssistView** component is a comprehensive interactive chat component designed for building AI-powered conversational interfaces. It provides:

### Core Capabilities
- **Prompt-Response Management**: Manage conversation history with automatic data collection
- **Real-time Streaming**: Stream AI responses character-by-character for live typing effects
- **Chain of Thoughts**: Show the model's reasoning summary and tool calls above each response
- **Template System**: Customize every UI element (banners, prompt items, responses, suggestions, footer)
- **Multi-View Support**: Switch between conversation assist view and custom content views
- **Voice Integration**: Built-in Speech-to-Text (voice input) and Text-to-Speech (voice output)
- **File Attachments**: Upload and include files with prompts
- **Advanced Toolbars**: Configurable toolbars for header, footer, responses, and prompts
- **Response Metrics**: Show response duration and token usage under each response with `showResponseMetrics`
- **Skills and Connectors**: Reusable skills and connected tools (including MCP servers) available from the prompt
- **Agent Workflows**: Tool approval, tool activity, multi-agent activity, agent/plan/ask modes, checkpoints, and permission modes
- **AI Primitives**: Standalone prompt input, tool call, approval card, agent, model, conversation, citation and generative UI primitives
- **AI Service Integration**: Direct integration with OpenAI, Azure OpenAI, and other AI services
- **Event-Driven Architecture**: Hooks for prompt submission, changes, and component lifecycle

### Key Features
- **Markdown Support**: Render AI responses as formatted HTML via markdown parsing
- **Conversation History**: Automatic tracking of all prompts and responses
- **Suggestion System**: Display helpful prompt suggestions to guide users
- **Avatar Customization**: Customize user and AI icons/avatars
- **Scroll Management**: Auto-scroll or manual scroll-to-bottom button
- **Clear Functionality**: Clear current prompt or entire conversation
- **Regenerate Responses**: Request alternative AI responses for existing prompts without resubmitting queries
- **Responsive Design**: Works on desktop and mobile with responsive layouts
- **Budgets and Conversation History**: Token/cost budgets, conversation history with storage, split view, and prompt history recall
- **Rich Responses**: Sources and citations, math equations, Mermaid diagrams, quote reply, and answer feedback
- **Smart Auto-Scroll**: Keeps the latest response in view while streaming

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Install @syncfusion/ej2-react-interactive-chat package
- Add CSS theme imports
- Create basic component initialization
- Render component to DOM
- First working functional component example

### Configuration Essentials
📄 **Read:** [references/configuration-essentials.md](references/configuration-essentials.md)
- Set initial prompt text and placeholders
- Configure prompt suggestions and suggestion headers
- Customize user and AI avatar icons
- Control clear button visibility
- Enable/disable scroll-to-bottom functionality
- Manage component instance via refs
- **Set component dimensions (height and width)**
- **Apply custom CSS classes for styling**
- **Control header visibility**
- **Configure globalization (locale, RTL support)**
- **Enable state persistence across sessions**

### Conversation Management
📄 **Read:** [references/conversation-management.md](references/conversation-management.md)
- Initialize with pre-configured conversation data
- Add responses (string or object format)
- Access and manage conversation history
- Work with PromptModel data structure
- Render markdown in responses
- Persist and restore conversations

### Events and Interactions
📄 **Read:** [references/events-and-interactions.md](references/events-and-interactions.md)
- Handle component lifecycle (created event)
- Respond to prompt submissions (promptRequest event)
- Track prompt text changes (promptChanged event)
- **Access detailed event arguments (PromptChangedEventArgs, PromptRequestEventArgs)**
- **Cancel prompt submissions programmatically**
- **Handle stop responding events for long operations**
- **Modify suggestions and toolbar items dynamically**
- Implement event-driven workflows
- Integrate with AI services via event handlers

### Toolbar Customization
📄 **Read:** [references/toolbar-customization.md](references/toolbar-customization.md)
- Configure four toolbar types (header, footer, response, prompt)
- Add custom toolbar items
- Control toolbar positioning (Inline vs Bottom)
- Customize toolbar icons
- Handle item click events
- **Configure all ToolbarItemModel properties (align, cssClass, disabled, tabIndex, template, type, visible)**
- **Create custom toolbar item templates**
- **Control item visibility and enabled state dynamically**
- **Set tab order for keyboard navigation**
- Manage attachment button behavior
- **Enable regenerate responses functionality for multiple AI-generated responses**
- **Navigate between regenerated responses with previous/next buttons**

### File Attachments
📄 **Read:** [references/file-attachments.md](references/file-attachments.md)
- Enable file attachment support
- Configure upload endpoints (saveUrl, removeUrl)
- Restrict file types (allowedFileType)
- Set file size limits (maxFileSize)
- Limit number of attachments (maximumCount)
- **Access attached files via attachedFiles array (FileInfo interface)**
- **Handle attachment lifecycle events (beforeAttachmentUpload, attachmentUploadSuccess, attachmentUploadFailure, attachmentRemoved, attachmentRemoving)**
- **Validate files before upload**
- **Initialize prompts with pre-attached files**
- Handle server-side file processing
- Custom attachment templates (attachmentTemplate)

### Custom Views
📄 **Read:** [references/custom-views.md](references/custom-views.md)
- Create multiple views (Assist and Custom types)
- Set view names and icons
- Define view-specific templates
- **Configure activeView property to set initial view**
- **Switch between views programmatically**
- **Persist active view across sessions**
- **Conditionally set initial view based on user role or state**
- Display side-by-side content panels
- Use cases for multi-view layouts

### Templating System
📄 **Read:** [references/templating-system.md](references/templating-system.md)
- Customize banner templates (welcome content)
- Create prompt item templates (user message display)
- Design response item templates (AI response display)
- **Render a custom loading animation with `responseAnimationTemplate` while a response is being generated**
- Build suggestion item templates
- Create custom footer templates
- Access template context data

### AI Service Integration
📄 **Read:** [references/ai-integration-setup.md](references/ai-integration-setup.md)
- Integrate with Azure OpenAI, OpenAI, Gemini, Claude
- Configure API credentials and authentication
- Handle real-time prompt processing
- Stream responses for live typing effects
- Parse markdown responses with marked library
- Error handling and rate limiting
- Security considerations for API keys

### Generative UI
📄 **Read:** [references/generative-ui.md](references/generative-ui.md)
- **Register custom tools with registerToolUI() method**
- **Configure tool templates and handlers for rendering**
- **Add interactive elements (charts, cards, custom tools) via blocks property**
- **Render multiple tools within single AI response**
- **Configure AI system prompts for structured JSON generation**
- **AI service integration with generative UI blocks**

### Speech Capabilities
📄 **Read:** [references/speech-capabilities.md](references/speech-capabilities.md)
- Enable Speech-to-Text (voice input)
- Configure speech recognition language
- Handle interim transcripts while speaking
- Implement Text-to-Speech (voice output) via Web Speech API
- **Convert AI responses to spoken audio**
- **Customize TTS with textToSpeechSettings (language, speechPitch, speechRate, volume, voice)**
- Customize button labels and icons
- Handle speech events (start, stop, transcript, error)
- Browser compatibility notes

### Chain of Thoughts
📄 **Read:** [references/chain-of-thoughts.md](references/chain-of-thoughts.md)
- **Show the model's reasoning summary above each answer with `showReasoning`**
- **Pass `reasoning` and `reasoningDuration` with a response**
- **Set `reasoningEffort` (`minimal`, `low`, `medium`, `high`)**
- **Show tool calls as cards with `showToolCalls`**

### Methods and APIs
📄 **Read:** [references/methods-and-apis.md](references/methods-and-apis.md)
- Use addPromptResponse() method
- Execute prompts dynamically with executePrompt()
- Scroll to bottom programmatically
- Access component instance via refs
- Manage component state
- Common patterns and gotchas

### Telemetry
📄 **Read:** [references/telemetry.md](references/telemetry.md)
- **Show response duration and token usage with `showResponseMetrics` (default `true`)**
- **Pass `usage` and `timing` through the `details` argument of `addPromptResponse()`**

### Skills and Connectors
📄 **Read:** [references/skills-and-connectors.md](references/skills-and-connectors.md)
- **Configure `connectors`, `skills`, `composerTools` and `allowCustomConnectors`**
- **Handle `customConnectorAdd` for user-added MCP servers**

### MCP Integration
📄 **Read:** [references/mcp-integration.md](references/mcp-integration.md)
- **Connect MCP servers with `mcpServers`**

### Human-in-the-Loop Approval
📄 **Read:** [references/human-in-the-loop-approval.md](references/human-in-the-loop-approval.md)
- **Approve or deny tool calls with `toolApproval`; edit arguments with `allowToolArgumentEditing`**

### Tool Activity Display
📄 **Read:** [references/tool-activity-display.md](references/tool-activity-display.md)
- **Show tool calls with `showToolCalls`; render results with `toolResultTemplates`**

### Multi-Agent Activity
📄 **Read:** [references/multi-agent-activity.md](references/multi-agent-activity.md)
- **Show agent work with `agents`, `subAgents` and the `agentActivity` event**

### Agent, Plan and Ask Modes
📄 **Read:** [references/agent-plan-ask-modes.md](references/agent-plan-ask-modes.md)
- **Configure `agentModeSettings`, `agentModeChange`, `askUser`, `planning` and `showPlanProgress`**

### Plans, Checkpoints and Tool-Call Controls
📄 **Read:** [references/plans-checkpoints.md](references/plans-checkpoints.md)
- **Use `showCheckpoints`, `checkpointRestore` and `restoreCheckpoint()`**

### Auto and Bypass Permission Modes
📄 **Read:** [references/auto-bypass-modes.md](references/auto-bypass-modes.md)
- **Use `enablePermissionMode` with auto, manual and bypass modes**

### Budgets and Usage
📄 **Read:** [references/budgets-and-usage.md](references/budgets-and-usage.md)
- **Limit tokens and cost with `budgetSettings`, `contextWindowSettings`, `budgetExceeded` and `getConversationUsage()`**

### Multiple Chat Split View
📄 **Read:** [references/split-view.md](references/split-view.md)
- **Use `layout`, `views`, `viewChange`, `openModal()` and `closeModal()`**

### Conversation History
📄 **Read:** [references/conversation-history.md](references/conversation-history.md)
- **Manage `conversationHistory`, `activeConversationId`, conversation methods and events**
- **Persist with `conversationStorage` and `persistenceAdapter`**

### Sources and Citations
📄 **Read:** [references/sources-and-citations.md](references/sources-and-citations.md)
- **Show sources with `showCitations`; control links with `trustedLinkDomains` and `confirmExternalLinks`**

### Quote Reply
📄 **Read:** [references/quote-reply.md](references/quote-reply.md)
- **Quote selected text with `setQuotedText()`**

### Prompt History Recall
📄 **Read:** [references/prompt-history-recall.md](references/prompt-history-recall.md)
- **Recall previous prompts with the arrow keys**

### Answer Feedback
📄 **Read:** [references/answer-feedback.md](references/answer-feedback.md)
- **Enable `enableFeedback` and handle `responseFeedback`**

### Smart Auto-Scroll
📄 **Read:** [references/smart-auto-scroll.md](references/smart-auto-scroll.md)
- **Use `enableScrollToBottom` and `scrollToBottom()`**

### Math Equations
📄 **Read:** [references/math-equations.md](references/math-equations.md)
- **Render equations, with the loader set in `libraryLoaders`**

### Mermaid Diagrams
📄 **Read:** [references/mermaid-diagrams.md](references/mermaid-diagrams.md)
- **Render diagrams, with the loader set in `libraryLoaders`**

### AI Primitives
Standalone building blocks that can be used without the full AIAssistView:
- 📄 [Prompt Input](references/primitives/prompt-input.md)
- 📄 [Tool Call](references/primitives/tool-call.md)
- 📄 [Approval Card](references/primitives/approval-card.md)
- 📄 [Agent Activity](references/primitives/agent-activity.md)
- 📄 [Agent Trace](references/primitives/agent-trace.md)
- 📄 [Agent Selector](references/primitives/agent-selector.md)
- 📄 [Model Selector](references/primitives/model-selector.md)
- 📄 [Conversation Manager](references/primitives/conversation-manager.md)
- 📄 [Citation Viewer](references/primitives/citation-viewer.md)
- 📄 [Generative UI Renderer](references/primitives/generative-ui-renderer.md)

---

## Quick Start Example

```tsx
import { AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-react-interactive-chat';
import * as React from 'react';
import * as ReactDOM from "react-dom";

function App() {
    const assistInstance = React.useRef<AIAssistViewComponent>(null);

    const onPromptRequest = (args: PromptRequestEventArgs) => {
        setTimeout(() => {
            let defaultResponse = 'For real-time AI processing, connect to your preferred service (OpenAI, Azure OpenAI, etc.).';
            assistInstance.current.addPromptResponse(defaultResponse);
        }, 1000);
    };
  
    return (
        <AIAssistViewComponent 
            id="aiAssistView" 
            ref={assistInstance} 
            promptRequest={onPromptRequest}
            prompt={'Welcome! How can I help?'}
            promptSuggestions={['Ask about features', 'Get started guide']}
            showResponseMetrics={true}
        />
    );
}

ReactDOM.render(<App />, document.getElementById('container'));
```

---

## Common Patterns

### Pattern 1: Basic Chat with Suggestions
Create a simple conversational interface with predefined suggestions:
- Enable prompt suggestions to guide user interactions
- Handle promptRequest event with simple responses
- Display conversation history automatically

### Pattern 2: AI Service Integration
Connect to real AI services for intelligent responses:
- Use promptRequest event to capture user input
- Call AI API with prompt text
- Stream response character-by-character for live effect
- Parse markdown responses for formatted output

### Pattern 3: Multi-View Dashboard
Combine chat with supporting content:
- Create Assist view for conversation
- Add Custom view for settings/sidebar
- Switch activeView based on user interaction
- Share data between views

### Pattern 4: Voice-Enabled Chat
Enable hands-free interaction with speech:
- Enable speechToTextSettings to capture voice
- Configure Text-to-Speech for response audio
- Use toolbar for voice control buttons
- Handle speech events for status feedback

### Pattern 5: File-Attached Prompts
Support file uploads with prompts:
- Enable attachments with enableAttachments property
- Configure attachment endpoints and file restrictions
- Include file data in prompt context
- Send files to backend API

### Pattern 6: Chain of Thoughts Reasoning
Visualize AI's step-by-step reasoning process:
- Keep `showReasoning` and `showToolCalls` enabled
- Pass `reasoning` and `reasoningDuration` through the `details` argument of `addPromptResponse()`
- Set `reasoningEffort` for reasoning models
- Show tool calls as cards in the response

### Pattern 7: Response Metrics
Surface per-response AI metrics under each response:
- Keep `showResponseMetrics` enabled (default `true`)
- Pass `usage` and `timing` to `addPromptResponse()` via the `details` argument
- Set `showResponseMetrics={false}` to hide the details

### Pattern 8: Skills and Connectors
Let users invoke reusable skills and connected tools:
- Configure `connectors`, `skills` and `composerTools`
- Enable `allowCustomConnectors` and handle `customConnectorAdd`
- Pair with `mcpServers` for MCP integration

### Pattern 9: Custom Response Loading Animation
Replace the default typing indicator with a branded animation:
- Pass a function, string, or JSX element to `responseAnimationTemplate` to render while the response is being generated
- The template is shown immediately after the user submits a prompt and is removed automatically when `addPromptResponse()` (or cancel) resolves
- Combine with branded CSS to render a pulse grid, spinner, stage labels (e.g. "Searching the knowledge base…"), or skeleton placeholder

---

## Key Props & Configuration

### Essential Props
- `promptRequest`: Event handler when user submits prompt
- `prompt`: Initial/default text in prompt input
- `promptPlaceholder`: Placeholder text for input area
- `promptSuggestions`: Array of suggested prompts
- `prompts`: Pre-configured conversation data

### Customization Props
- `promptIconCss`: CSS class for user avatar
- `assistantIcon`: Image URL or CSS class for AI avatar
- `showClearButton`: Show/hide clear button (default: false)
- `showHeader`: Show/hide component header (default: true)
- `enableScrollToBottom`: Show scroll-to-bottom button (default: true)
- `height`: Component height (string | number, default: '100%')
- `width`: Component width (string | number, default: '100%')
- `cssClass`: Custom CSS classes for styling
- `activeView`: Currently displayed view index (number, default: 0)

### Template Props
- `bannerTemplate`: Welcome banner content
- `promptItemTemplate`: User message display
- `responseItemTemplate`: AI response display
- **`responseAnimationTemplate`**: Custom loading indicator/animation shown in place of the response while it is being generated (removed automatically once the response is added or the request is canceled)
- `promptSuggestionItemTemplate`: Suggestion styling
- `footerTemplate`: Custom prompt input area

### Advanced Props
- `enableAttachments`: Enable file uploads (default: false)
- `attachmentSettings`: File upload configuration
- `speechToTextSettings`: Voice input configuration
- `textToSpeechSettings`: Text-to-speech configuration
- `toolbarSettings`: Header toolbar configuration
- `footerToolbarSettings`: Footer toolbar configuration
- `responseToolbarSettings`: Response action toolbar
- `promptToolbarSettings`: Prompt toolbar configuration
- `toolResultTemplates`, `uiTemplates`: Custom renderers for tool results and generative UI parts
- `locale`: Localization/globalization setting (default: 'en-US')
- `enableRtl`: Enable right-to-left rendering (default: false)
- `enablePersistence`: Enable state persistence (default: false)

### Telemetry Props
- **`showResponseMetrics`**: Boolean (default `true`) that shows the response duration and token usage under each response

### Skills and Connectors Props
- **`connectors`**, **`skills`**, **`composerTools`**, **`allowCustomConnectors`**: Tools, reusable instructions and composer tools available to the assistant

### Generative UI Props
- **`blocks`**: Array of response blocks (`text`, `tool`) to render dynamic UI elements within responses
- **`registerToolUI()`**: Public method to register custom tool templates for rendering interactive components (charts, cards, custom tools) within AI responses

### Event Props
- `created`: Component lifecycle event
- `promptRequest`: Prompt submission event
- `promptChanged`: Prompt text change event
- `stopRespondingClick`: Stop button click event
- `beforeAttachmentUpload`: Before file upload event
- `attachmentUploadSuccess`: File upload success event
- `attachmentUploadFailure`: File upload failure event
- `attachmentRemoved`: After file removal event
- `attachmentRemoving`: Before file removal event (use to confirm, log, or cancel the removal via `args.cancel`)
- `messageSend`, `responseStart`, `responseComplete`, `responseError`: Response lifecycle events
- `toolApproval`: Fires when the user approves or denies a tool call
- `responseFeedback`: Fires when the user rates a response
- `conversationChanged`, `conversationSave`, `conversationsCleared`, `conversationForked`: Conversation events
- `modelChange`, `agentModeChange`, `questionAnswered`, `planChanged`, `agentActivity`: Agent and model events
- `checkpointRestore`, `budgetExceeded`, `customConnectorAdd`, `viewChange`: Checkpoint, budget, connector and view events

---

## Common Use Cases

### Chat Bot with AI Integration
Build a customer service chatbot connected to OpenAI or Azure services:
1. Set up component with suggestions
2. Handle promptRequest to send to AI API
3. Stream responses for real-time feedback
4. Use templates for branded appearance

### Voice-Enabled Assistant
Create hands-free voice interaction:
1. Enable speechToTextSettings
2. Configure Text-to-Speech toolbar button
3. Handle speech events for status
4. Provide visual feedback during voice capture

### File Analysis Chat
Allow users to upload and discuss files:
1. Enable attachments
2. Configure file restrictions (type, size, count)
3. Send files with prompts to backend
4. Display file information in conversation

### Multi-Feature Dashboard
Combine chat with settings and content:
1. Create multiple views (Assist + Custom)
2. Use templates for custom view content
3. Implement view switching logic
4. Share conversation state between views

### Thinking-Enabled Reasoning Assistant
Showcase AI's reasoning process for complex tasks:
1. Keep `showReasoning` and `showToolCalls` enabled (both default to `true`)
2. Pass `reasoning` and `reasoningDuration` in the `details` argument of `addPromptResponse()`
3. Set `reasoningEffort` (`minimal`, `low`, `medium`, `high`) for reasoning models
4. Show tool calls as cards and approvals alongside the reasoning

### Generative UI with Dynamic Interactive Tools
Render dynamic interactive components and custom tools within AI responses:
1. Register custom tools (charts, cards, forms) using registerToolUI()
2. Configure tool templates for responsive UI rendering
3. Define blocks array with TextBlock and ToolBlock combinations
4. Configure AI system prompt for structured JSON generation
5. Send tool blocks within addPromptResponse() calls
6. Create rich, interactive experiences with AI-generated UI elements

### Telemetry-Enabled AI Assistant
Track and display per-response AI interaction metrics:
1. Keep `showResponseMetrics` enabled (default `true`) to show duration and token usage under each response
2. Pass `usage` (`inputTokens`, `cachedInputTokens`, `outputTokens`, `reasoningTokens`, `toolCalls`) and `timing` (`durationMs`, `ttftMs`, `streamMs`, `waitMs`) in the `details` argument of `addPromptResponse()`
3. Set `showResponseMetrics={false}` to hide them
4. Combine with `budgetSettings` and `getConversationUsage()` for limits

### Skills and Connectors
Give the assistant reusable skills and connected tools:
1. Configure `connectors` (tool groups, MCP servers) and `skills` (reusable instructions invoked with `/`)
2. Add `composerTools` and allow users to add their own with `allowCustomConnectors`
3. Handle `customConnectorAdd` when a user adds a remote MCP server
4. See [references/skills-and-connectors.md](references/skills-and-connectors.md)

### Custom Response Loading Animation
Replace the default typing indicator with a branded animation while a response is being generated:
1. Define a `responseAnimationContent` function (or string/JSX) that returns the loading UI
2. Pass it to `<AIAssistViewComponent responseAnimationTemplate={responseAnimationContent} />`
3. The animation is shown immediately after the prompt is submitted (or `executePrompt` runs) and is automatically removed when `addPromptResponse()` resolves
4. Style the animation via CSS — common patterns include pulse grids, spinners, stage labels, or skeleton placeholders

---