# Conversation History

## Overview
The history panel lists earlier conversations (new chat, search, pin, archive, rename, delete). Conversations are persisted per `conversationStorage` or a custom `persistenceAdapter`.

## Properties
| Name | Type | Default |
|---|---|---|
| showConversationHistory | boolean | false |
| conversationHistory | ConversationModel[] | [] (`id, title, time, isPinned, isArchived, prompts`) |
| activeConversationId | string | - |
| allowConversationExport | boolean | true |
| allowTemporaryChat | boolean | true |
| allowConversationBranching | boolean | true |

## conversationStorage
Type `ConversationStorage | string`, default `'Auto'`. `Memory` clears on reload; `LocalStorage` keeps in this browser; `Auto` uses LocalStorage. Ignored when `persistenceAdapter` is set.

`persistenceAdapter` (default null) implements `PersistenceAdapter`:
`loadThreads(): Promise<ThreadState[]>`, `saveThread(thread)`, `deleteThread(id)`, `deleteAll()`, `loadPreferences(): Promise<Preferences>`, `savePreferences(p)`, `loadDraft(threadId): Promise<Draft|null>`, `saveDraft(threadId, d)`. Temporary chats are never passed to it.

## Events
- `conversationChanged` (`ConversationEventArgs`): `action` = created/selected/deleted/renamed/pinned/archived, `conversationId`, title, ...
- `conversationSave`, `conversationsCleared`, `conversationForked` (has `messageId`), `viewChange`.

## Methods
`createConversation(): string`, `selectConversation(id)`, `deleteConversation(id): boolean`, `deleteAllConversations()`, `exportConversation(format: 'md' | 'json'): string`, `forkConversation(messageId?): string` (null if not branchable), `getBranches(): BranchInfo[]` (`leafId, prompt, preview, length, updatedAt, active`), `openBranchList()`, `getMessages()`.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const adapter = {
  loadThreads: async () => JSON.parse(localStorage.getItem('t') || '[]'),
  saveThread: (t: any) => { /* persist */ },
  deleteThread: (id: string) => {}, deleteAll: () => {},
  loadPreferences: async () => ({}), savePreferences: () => {},
  loadDraft: async () => null, saveDraft: () => {}
};

export default function App() {
  return (
    <AIAssistViewComponent
      showConversationHistory={true}
      conversationStorage="LocalStorage"
      persistenceAdapter={adapter}
      conversationChanged={(e) => console.log(e.action, e.conversationId)}
    />
  );
}
```

## Default behaviour
Panel hidden; storage Auto (localStorage).

## Edge cases
- `persistenceAdapter` overrides `conversationStorage`.
- Export returns '' for an empty conversation.
- Temporary chats are not saved.

## Restrictions
Adapter `saveThread` is fire-and-forget (void).

## Best practices
Debounce server writes in `saveThread`; return full thread list in `loadThreads`.
