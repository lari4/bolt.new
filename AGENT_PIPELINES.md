# Agent Pipelines Documentation

This document describes all agent pipelines and workflows in the Bolt.new application. Each pipeline includes an ASCII diagram showing the flow of data and prompts, along with detailed explanations of each step.

---

## Table of Contents

1. [Main Chat Pipeline](#main-chat-pipeline)
2. [Prompt Enhancement Pipeline](#prompt-enhancement-pipeline)
3. [Message Parsing and Artifact Processing Pipeline](#message-parsing-and-artifact-processing-pipeline)
4. [Streaming and Continuation Pipeline](#streaming-and-continuation-pipeline)
5. [File Modification Integration Pipeline](#file-modification-integration-pipeline)

---

## Main Chat Pipeline

**Purpose:** The primary user interaction flow where users send messages and receive AI-generated responses with code artifacts and actions.

**Files Involved:**
- `app/components/chat/Chat.client.tsx` - Main chat component
- `app/routes/api.chat.ts` - Chat API endpoint
- `app/lib/.server/llm/stream-text.ts` - Streaming logic
- `app/lib/.server/llm/prompts.ts` - System prompt

### Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           USER INITIATES CHAT                            │
└──────────────────────────────┬──────────────────────────────────────────┘
                               │
                               ↓
                    ┌──────────────────────┐
                    │  User types message  │
                    │   in chat textarea   │
                    └──────────┬───────────┘
                               │
                               ↓
                    ┌──────────────────────┐
                    │   User clicks Send   │
                    │  (or presses Enter)  │
                    └──────────┬───────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                    CHAT COMPONENT PROCESSING                              │
│  File: app/components/chat/Chat.client.tsx                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  1. sendMessage() function triggered                                     │
│     ↓                                                                     │
│  2. Save all unsaved files: workbenchStore.saveAllFiles()                │
│     ↓                                                                     │
│  3. Get file modifications: workbenchStore.getFileModifications()        │
│     ↓                                                                     │
│  4. Check if file modifications exist                                    │
│     ├─ YES → Convert to HTML diff: fileModificationsToHTML()            │
│     │         Prepend to message: `${diff}\n\n${userInput}`              │
│     │         Reset modifications: workbenchStore.resetAllFileModifications() │
│     └─ NO  → Use original message                                        │
│     ↓                                                                     │
│  5. Append message to chat: append({ role: 'user', content: ... })      │
│     ↓                                                                     │
│  6. Clear input and reset enhancer                                       │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                         API REQUEST TO /api/chat                          │
│  File: app/routes/api.chat.ts                                            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  POST /api/chat                                                           │
│  Body: { messages: Messages[] }                                          │
│     ↓                                                                     │
│  Messages structure:                                                      │
│    [                                                                      │
│      { role: 'user', content: 'Build a todo app' },                     │
│      { role: 'assistant', content: '<boltArtifact>...</boltArtifact>' }, │
│      { role: 'user', content: '<boltModifications>...</> Add dark mode'} │
│    ]                                                                      │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                      STREAM TEXT INITIALIZATION                           │
│  File: app/lib/.server/llm/stream-text.ts                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  streamText() called with:                                               │
│     ↓                                                                     │
│  ┌────────────────────────────────────────────────────────┐             │
│  │ model: Claude 3.5 Sonnet (Anthropic)                  │             │
│  │ system: getSystemPrompt() → 279-line system prompt    │             │
│  │ maxTokens: 8192                                        │             │
│  │ messages: convertToCoreMessages(messages)              │             │
│  │ headers: { 'anthropic-beta': 'max-tokens-...' }       │             │
│  └────────────────────────────────────────────────────────┘             │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                        AI MODEL PROCESSING                                │
│  Provider: Anthropic Claude 3.5 Sonnet                                   │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Input:                                                                   │
│    • System Prompt (defines Bolt's identity & constraints)               │
│    • Message History (all previous user/assistant messages)              │
│    • Current User Message (potentially with file diffs)                  │
│     ↓                                                                     │
│  AI generates response with:                                             │
│    • Explanatory text                                                    │
│    • <boltArtifact id="..." title="...">                                │
│    •   <boltAction type="file" filePath="...">                          │
│    •     [file content]                                                  │
│    •   </boltAction>                                                     │
│    •   <boltAction type="shell">                                        │
│    •     npm install && npm run dev                                      │
│    •   </boltAction>                                                     │
│    • </boltArtifact>                                                     │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                        STREAMING RESPONSE                                 │
│  Files: api.chat.ts + Chat.client.tsx                                   │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Response streams chunk by chunk to client                               │
│     ↓                                                                     │
│  useChat() hook receives streaming data                                  │
│     ↓                                                                     │
│  parseMessages() called on each chunk                                    │
│     ↓                                                                     │
│  [See "Message Parsing Pipeline" for detailed flow]                     │
│     ↓                                                                     │
│  Parsed content displayed in UI                                          │
│  Artifacts and actions processed in real-time                            │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
                    ┌──────────────────────┐
                    │  Streaming Complete  │
                    │   onFinish() called  │
                    └──────────┬───────────┘
                               │
                               ↓
                    ┌──────────────────────┐
                    │  Messages stored in  │
                    │   chat history via   │
                    │ storeMessageHistory()│
                    └──────────────────────┘

```

### Data Flow Details

#### 1. Message Preparation
- **Input**: User's text input from textarea
- **Processing**:
  - Check for unsaved file modifications
  - If modifications exist, convert to GNU unified diff format
  - Wrap diff in `<boltModifications>` tags
  - Prepend to user message
- **Output**: Formatted message with context

#### 2. API Request Construction
```typescript
{
  messages: [
    { role: 'user', content: 'previous message' },
    { role: 'assistant', content: 'previous response' },
    { role: 'user', content: '<boltModifications>...</boltModifications>\n\nAdd dark mode' }
  ]
}
```

#### 3. System Prompt Injection
- **When**: Every API request
- **Content**: 279-line system prompt defining:
  - Bolt's identity and capabilities
  - WebContainer constraints
  - Artifact structure rules
  - Code formatting guidelines
  - Available shell commands

#### 4. AI Response Generation
- **Model**: Claude 3.5 Sonnet
- **Max Tokens**: 8,192 per response
- **Response Format**:
  ```xml
  [Explanation text]

  <boltArtifact id="todo-app" title="Todo Application">
    <boltAction type="file" filePath="package.json">
      { "name": "todo-app", ... }
    </boltAction>
    <boltAction type="shell">
      npm install
    </boltAction>
    <boltAction type="file" filePath="src/App.tsx">
      [React component code]
    </boltAction>
    <boltAction type="shell">
      npm run dev
    </boltAction>
  </boltArtifact>
  ```

#### 5. Response Streaming
- **Method**: Server-Sent Events (SSE)
- **Chunk Size**: Variable
- **Processing**: Real-time parsing and UI updates
- **Error Handling**: Toast notifications on failure

#### 6. Persistence
- **Trigger**: After successful message completion
- **Storage**: IndexedDB via `useChatHistory` hook
- **Content**: Full message history with IDs

### Key Features

1. **Context Awareness**: File modifications automatically included
2. **Real-time Updates**: Streaming responses with live parsing
3. **Error Recovery**: Graceful error handling with user feedback
4. **Persistence**: Chat history saved locally
5. **Abort Support**: Users can stop generation at any time

### Related Pipelines
- Message Parsing Pipeline (processes AI response)
- File Modification Pipeline (prepares context)
- Streaming Pipeline (handles continuation)

---

