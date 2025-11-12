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

## Prompt Enhancement Pipeline

**Purpose:** Optional feature that uses AI to improve user prompts before sending them to the main chat, making them more specific, detailed, and likely to produce better results.

**Files Involved:**
- `app/components/chat/BaseChat.tsx` - Enhancement button UI
- `app/lib/hooks/usePromptEnhancer.ts` - Enhancement hook
- `app/routes/api.enhancer.ts` - Enhancement API endpoint

### Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      USER INITIATES ENHANCEMENT                           │
└──────────────────────────────┬──────────────────────────────────────────┘
                               │
                               ↓
                    ┌──────────────────────┐
                    │  User types message  │
                    │   in chat textarea   │
                    │  (e.g., "todo app")  │
                    └──────────┬───────────┘
                               │
                               ↓
                    ┌──────────────────────┐
                    │ User clicks sparkle  │
                    │  "Enhance prompt"    │
                    │   button (⭐ icon)   │
                    └──────────┬───────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                       UI STATE CHANGES                                    │
│  File: app/components/chat/BaseChat.tsx                                  │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Button state → LOADING                                                   │
│  Button text → "Enhancing prompt..."                                     │
│  Button disabled → true                                                   │
│  Loading spinner displayed                                               │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                    ENHANCEMENT HOOK TRIGGERED                             │
│  File: app/lib/hooks/usePromptEnhancer.ts                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  enhancePrompt(input, callback) called                                   │
│     ↓                                                                     │
│  setState:                                                                │
│    • enhancingPrompt = true                                              │
│    • promptEnhanced = false                                              │
│     ↓                                                                     │
│  Fetch request to /api/enhancer                                          │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                    API REQUEST TO /api/enhancer                           │
│  File: app/routes/api.enhancer.ts                                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  POST /api/enhancer                                                       │
│  Body: { message: "todo app" }                                           │
│     ↓                                                                     │
│  streamText() called with:                                               │
│    ┌────────────────────────────────────────────────────────┐           │
│    │ messages: [                                            │           │
│    │   {                                                    │           │
│    │     role: 'user',                                      │           │
│    │     content: stripIndents`                             │           │
│    │       I want you to improve the user prompt            │           │
│    │       that is wrapped in <original_prompt> tags.       │           │
│    │                                                         │           │
│    │       IMPORTANT: Only respond with the                 │           │
│    │       improved prompt and nothing else!                │           │
│    │                                                         │           │
│    │       <original_prompt>                                │           │
│    │         todo app                                       │           │
│    │       </original_prompt>                               │           │
│    │     `                                                   │           │
│    │   }                                                    │           │
│    │ ]                                                      │           │
│    └────────────────────────────────────────────────────────┘           │
│     ↓                                                                     │
│  Note: Uses getSystemPrompt() for system context                        │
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
│    • System Prompt (Bolt's identity & constraints)                       │
│    • Enhancement instruction                                             │
│    • Original user prompt wrapped in tags                                │
│     ↓                                                                     │
│  AI analyzes and improves the prompt:                                    │
│    • Adds specificity                                                    │
│    • Includes technical details                                          │
│    • Specifies technologies                                              │
│    • Defines features and requirements                                   │
│     ↓                                                                     │
│  Example Output:                                                          │
│    "Build a todo application with the following features:                │
│     - Add, edit, and delete tasks                                        │
│     - Mark tasks as complete/incomplete                                  │
│     - Persist data using local storage                                   │
│     - Clean, modern UI with responsive design                            │
│     - Use React and Tailwind CSS"                                        │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                    STREAMING RESPONSE PROCESSING                          │
│  File: app/routes/api.enhancer.ts                                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Response stream → TransformStream                                       │
│     ↓                                                                     │
│  Transform function:                                                      │
│    • Decode chunks                                                       │
│    • Split by newlines                                                   │
│    • Filter empty lines                                                  │
│    • Parse stream parts (parseStreamPart)                               │
│    • Extract values                                                      │
│    • Join text                                                           │
│    • Re-encode                                                           │
│     ↓                                                                     │
│  Return StreamingTextResponse                                            │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                         CLIENT RECEIVES STREAM                            │
│  File: app/lib/hooks/usePromptEnhancer.ts                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Read stream chunks:                                                     │
│    let enhancedText = ''                                                 │
│    while (!done) {                                                       │
│      chunk = await reader.read()                                         │
│      enhancedText += decode(chunk)                                       │
│      callback(enhancedText)  // Update textarea in real-time            │
│    }                                                                      │
│     ↓                                                                     │
│  On completion:                                                           │
│    • enhancingPrompt = false                                             │
│    • promptEnhanced = true                                               │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                           UI UPDATE                                       │
│  File: app/components/chat/BaseChat.tsx                                  │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Textarea content replaced with enhanced prompt                          │
│     ↓                                                                     │
│  Button state → ENHANCED                                                  │
│  Button text → "Prompt enhanced" (with checkmark)                        │
│  Button accent styling applied                                           │
│     ↓                                                                     │
│  User can now:                                                            │
│    • Review enhanced prompt                                              │
│    • Edit further if needed                                              │
│    • Send to main chat                                                   │
│    • Enhance again (button re-enabled)                                   │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Details

#### 1. User Trigger
- **Action**: Click on stars button (⭐)
- **Condition**: Button only enabled when `input.length > 0`
- **State Change**: `enhancingPrompt = true`

#### 2. API Request
```typescript
POST /api/enhancer
Headers: {
  'Content-Type': 'application/json'
}
Body: {
  message: "todo app"
}
```

#### 3. Enhancement Prompt Structure
```typescript
{
  role: 'user',
  content: `
    I want you to improve the user prompt that is wrapped in \`<original_prompt>\` tags.

    IMPORTANT: Only respond with the improved prompt and nothing else!

    <original_prompt>
      ${originalMessage}
    </original_prompt>
  `
}
```

#### 4. AI Processing
- **System Context**: Full Bolt system prompt applied
- **Task**: Enhance clarity, specificity, and completeness
- **Constraints**: Return only improved prompt (no explanations)

#### 5. Streaming Enhancement
- **Method**: Server-Sent Events (SSE)
- **Real-time**: Textarea updates as text streams
- **User Experience**: See enhancement build character by character

#### 6. UI State Progression
```
IDLE → LOADING → ENHANCED → IDLE (after send)
 ⭐  → ⌛ + "Enhancing..." → ✓ + "Prompt enhanced" → ⭐
```

### Enhancement Examples

#### Example 1: Simple Request
**Original:**
```
todo app
```

**Enhanced:**
```
Build a todo application with the following features:
- Add, edit, and delete tasks
- Mark tasks as complete/incomplete
- Persist data using local storage
- Clean, modern UI with responsive design
- Use React and Tailwind CSS
```

#### Example 2: Vague Request
**Original:**
```
make a game
```

**Enhanced:**
```
Create an interactive browser-based game with:
- Game mechanics (define specific game type like Snake, Pong, or platformer)
- Score tracking and display
- Keyboard/mouse controls
- Start, pause, and restart functionality
- HTML5 Canvas for rendering
- Responsive design for different screen sizes
```

#### Example 3: Already Specific
**Original:**
```
Build a React dashboard with charts using Chart.js, dark mode toggle, and responsive sidebar navigation
```

**Enhanced:**
```
Create a React dashboard application with:
- Interactive data visualization using Chart.js (line, bar, pie charts)
- Dark/light theme toggle with persistent preference (localStorage)
- Responsive sidebar navigation that collapses on mobile
- Dashboard widgets displaying key metrics
- Modern UI with Tailwind CSS
- TypeScript for type safety
```

### Key Features

1. **Optional Enhancement**: Users can skip and send original prompt
2. **Real-time Streaming**: See enhancement build up progressively
3. **Editable Results**: Users can modify enhanced prompt before sending
4. **Visual Feedback**: Clear UI states (loading, enhanced, idle)
5. **Multiple Enhancements**: Can enhance same prompt multiple times

### Technical Implementation

**Hook State Management:**
```typescript
const [enhancingPrompt, setEnhancingPrompt] = useState(false);
const [promptEnhanced, setPromptEnhanced] = useState(false);

const enhancePrompt = async (input: string, callback: (enhanced: string) => void) => {
  setEnhancingPrompt(true);
  setPromptEnhanced(false);

  // Fetch and stream response
  const reader = response.body?.getReader();
  let enhanced = '';

  while (!done) {
    const chunk = await reader.read();
    enhanced += decode(chunk);
    callback(enhanced); // Update UI in real-time
  }

  setEnhancingPrompt(false);
  setPromptEnhanced(true);
};
```

**Stream Processing:**
```typescript
const transformStream = new TransformStream({
  transform(chunk, controller) {
    const processedChunk = decoder
      .decode(chunk)
      .split('\n')
      .filter((line) => line !== '')
      .map(parseStreamPart)
      .map((part) => part.value)
      .join('');

    controller.enqueue(encoder.encode(processedChunk));
  },
});
```

### Related Pipelines
- Main Chat Pipeline (enhanced prompt feeds into this)
- Streaming Pipeline (uses same streaming infrastructure)

---

## Message Parsing and Artifact Processing Pipeline

**Purpose:** Parses streaming AI responses in real-time to extract and process artifacts (code files and shell commands) from specially formatted XML tags, enabling live code execution and file creation in the WebContainer.

**Files Involved:**
- `app/lib/runtime/message-parser.ts` - Core parsing logic
- `app/lib/hooks/useMessageParser.ts` - React hook wrapper
- `app/lib/stores/workbench.ts` - State management and execution

### Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   AI RESPONSE STREAMING STARTS                            │
└──────────────────────────────────────────────┬───────────────────────────┘
                                               │
                                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                      STREAM CHUNK RECEIVED                                │
│  File: app/components/chat/Chat.client.tsx                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  useChat() hook receives chunk:                                          │
│    "Let me help you build that. <boltArtifact id='todo-app' ..."        │
│     ↓                                                                     │
│  useEffect triggers on messages update                                   │
│     ↓                                                                     │
│  parseMessages(messages, isLoading) called                               │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                   MESSAGE PARSER HOOK INVOKED                             │
│  File: app/lib/hooks/useMessageParser.ts                                │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  For each message (where role === 'assistant'):                          │
│    ↓                                                                      │
│  messageParser.parse(message.id, message.content)                        │
│    ↓                                                                      │
│  Callbacks registered:                                                    │
│    • onArtifactOpen  → workbenchStore.addArtifact()                     │
│    • onArtifactClose → workbenchStore.updateArtifact()                  │
│    • onActionOpen    → workbenchStore.addAction()  [file only]          │
│    • onActionClose   → workbenchStore.runAction()  [execute]            │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                  STREAMING MESSAGE PARSER - MAIN LOOP                     │
│  File: app/lib/runtime/message-parser.ts                                │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  State machine tracks:                                                    │
│    • position: Current parse position in stream                          │
│    • insideArtifact: Boolean flag                                        │
│    • insideAction: Boolean flag                                          │
│    • currentArtifact: { id, title }                                      │
│    • currentAction: { type, content, filePath? }                         │
│    • actionId: Counter for unique action IDs                             │
│     ↓                                                                     │
│  Parse loop: while (i < input.length)                                    │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│           PARSING STATE: LOOKING FOR ARTIFACT OPEN TAG                    │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Scan for: "<boltArtifact"                                               │
│     ↓                                                                     │
│  When found:                                                              │
│    1. Find end of opening tag: ">"                                       │
│    2. Extract attributes:                                                │
│       • id="todo-app"                                                    │
│       • title="Todo Application"                                         │
│    3. Set state:                                                         │
│       • insideArtifact = true                                            │
│       • currentArtifact = { id, title }                                  │
│    4. Trigger callback:                                                  │
│       → onArtifactOpen({ messageId, id, title })                        │
│    5. Replace tag with placeholder:                                      │
│       → <div class="__boltArtifact__" data-message-id="..."></div>      │
│    6. Continue parsing at position after ">"                             │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│      CALLBACK: onArtifactOpen → workbenchStore.addArtifact()            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  workbenchStore.showWorkbench.set(true)   // Show workbench panel        │
│  workbenchStore.addArtifact({                                            │
│    messageId: "msg-123",                                                 │
│    id: "todo-app",                                                       │
│    title: "Todo Application"                                             │
│  })                                                                       │
│     ↓                                                                     │
│  UI Update: Workbench panel slides in                                    │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│       PARSING STATE: INSIDE ARTIFACT, LOOKING FOR ACTION TAGS             │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Scan for: "<boltAction" OR "</boltArtifact>"                           │
│     ↓                                                                     │
│  Case 1: Found "<boltAction"                                             │
│    ↓                                                                     │
│    1. Find end of opening tag: ">"                                       │
│    2. Extract attributes:                                                │
│       • type="file" OR type="shell"                                      │
│       • filePath="src/App.tsx" [if type="file"]                         │
│    3. Set state:                                                         │
│       • insideAction = true                                              │
│       • currentAction = { type, filePath?, content: '' }                 │
│    4. Trigger callback [ONLY for type="file"]:                          │
│       → onActionOpen({ artifactId, messageId, actionId, action })       │
│       Note: Shell actions callback delayed until close tag              │
│    5. Continue parsing content                                           │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│         CALLBACK: onActionOpen → workbenchStore.addAction()              │
│         (Only triggered for type="file")                                 │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  workbenchStore.addAction({                                              │
│    artifactId: "todo-app",                                               │
│    messageId: "msg-123",                                                 │
│    actionId: "0",                                                        │
│    action: {                                                             │
│      type: "file",                                                       │
│      filePath: "src/App.tsx",                                            │
│      content: ""  // Empty at this point, filling as stream continues   │
│    }                                                                      │
│  })                                                                       │
│     ↓                                                                     │
│  UI Update: File appears in file tree with "creating..." status          │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│          PARSING STATE: INSIDE ACTION, ACCUMULATING CONTENT               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Scan for: "</boltAction>"                                               │
│     ↓                                                                     │
│  While not found:                                                         │
│    • Accumulate all characters into currentAction.content                │
│    • Each chunk: currentAction.content += input.slice(i, closeIndex)    │
│    • Break if reached end of available input (wait for more stream)     │
│     ↓                                                                     │
│  When found:                                                              │
│    1. Finalize content:                                                  │
│       • Trim whitespace                                                  │
│       • Add trailing newline for file actions                            │
│    2. Set state:                                                         │
│       • insideAction = false                                             │
│       • Reset currentAction                                              │
│    3. Trigger callback:                                                  │
│       → onActionClose({ artifactId, messageId, actionId, action })      │
│    4. Continue parsing after "</boltAction>"                            │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│       CALLBACK: onActionClose → workbenchStore.runAction()               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  For type="file":                                                         │
│    1. workbenchStore.addAction() [if shell - shell not added on open]   │
│    2. workbenchStore.runAction():                                        │
│       • Create/update file in WebContainer filesystem                    │
│       • Write content to file path                                       │
│       • Update file tree UI                                              │
│       • Mark action as complete ✓                                        │
│     ↓                                                                     │
│  For type="shell":                                                        │
│    1. workbenchStore.addAction() [shell actions added here, not on open]│
│    2. workbenchStore.runAction():                                        │
│       • Create terminal instance if needed                               │
│       • Execute command in WebContainer shell                            │
│       • Stream output to terminal UI                                     │
│       • Mark action as complete when command exits                      │
│     ↓                                                                     │
│  UI Updates:                                                              │
│    • Action status: running → complete ✓                                 │
│    • File editor updates with new content                                │
│    • Terminal shows command output                                       │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│              PARSING STATE: LOOKING FOR NEXT ACTION OR CLOSE              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Loop back to:                                                            │
│    • Look for next "<boltAction>" tag                                    │
│    • OR look for "</boltArtifact>" to close artifact                    │
│     ↓                                                                     │
│  Repeat action parsing for each action in artifact                       │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│      PARSING STATE: FOUND ARTIFACT CLOSE TAG "</boltArtifact>"          │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  When found:                                                              │
│    1. Trigger callback:                                                  │
│       → onArtifactClose({ messageId, id, title })                       │
│    2. Set state:                                                         │
│       • insideArtifact = false                                           │
│       • currentArtifact = undefined                                      │
│    3. Continue parsing after "</boltArtifact>"                          │
│    4. Look for next artifact or return remaining text                    │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│     CALLBACK: onArtifactClose → workbenchStore.updateArtifact()         │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  workbenchStore.updateArtifact(                                          │
│    { messageId, id, title },                                             │
│    { closed: true }                                                       │
│  )                                                                        │
│     ↓                                                                     │
│  Mark artifact as complete in UI                                         │
│                                                                           │
└──────────────────────────────┬───────────────────────────────────────────┘
                               │
                               ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                     PARSING COMPLETE FOR CHUNK                            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Return parsed output:                                                    │
│    • Regular text (outside artifacts) returned as-is                     │
│    • Artifacts replaced with placeholder divs                            │
│    • Actions removed from output (handled separately)                    │
│     ↓                                                                     │
│  Update state:                                                            │
│    • state.position = current parse position                             │
│    • Preserve state for next chunk                                       │
│     ↓                                                                     │
│  Wait for next stream chunk...                                           │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### Example: Full Parsing Flow

**AI Response Stream:**
```xml
Here's a todo application for you!

<boltArtifact id="todo-app" title="Todo Application">
  <boltAction type="file" filePath="package.json">
    {
      "name": "todo-app",
      "dependencies": {
        "react": "^18.2.0"
      }
    }
  </boltAction>

  <boltAction type="shell">
    npm install
  </boltAction>

  <boltAction type="file" filePath="src/App.tsx">
    import React from 'react';

    export default function App() {
      return <div>Todo App</div>;
    }
  </boltAction>

  <boltAction type="shell">
    npm run dev
  </boltAction>
</boltArtifact>

The app is now running!
```

**Parsing Timeline:**

```
Chunk 1: "Here's a todo application for you!\n\n<boltArtif"
  → Output: "Here's a todo application for you!\n\n"
  → State: Partial tag detected, wait for more

Chunk 2: "act id=\"todo-app\" title=\"Todo Application\">\n  <boltAction"
  → Trigger: onArtifactOpen({ id: "todo-app", title: "Todo Application" })
  → Output: <div class="__boltArtifact__" ...></div>
  → State: insideArtifact = true, partial action tag

Chunk 3: " type=\"file\" filePath=\"package.json\">\n    {\n"
  → Trigger: onActionOpen({ type: "file", filePath: "package.json" })
  → State: insideAction = true, accumulating content

Chunk 4: "      \"name\": \"todo-app\",\n      \"dependencies\": {\n"
  → Accumulate into currentAction.content
  → No output (inside action)

Chunk 5: "        \"react\": \"^18.2.0\"\n      }\n    }\n  </boltAction>\n"
  → Complete action content
  → Trigger: onActionClose({ action: { type: "file", content: "{...}" }})
  → Execute: Write package.json file
  → State: insideAction = false

Chunk 6: "\n  <boltAction type=\"shell\">\n    npm install\n  </boltAction>\n"
  → Trigger: onActionClose({ action: { type: "shell", content: "npm install" }})
  → Execute: Run npm install in terminal
  → State: Shell command executing

Chunk 7: "\n  <boltAction type=\"file\" filePath=\"src/App.tsx\">..."
  → Trigger: onActionOpen + accumulate + onActionClose
  → Execute: Write src/App.tsx file

Chunk 8: "\n  <boltAction type=\"shell\">\n    npm run dev\n  </boltAction>\n"
  → Trigger: onActionClose({ action: { type: "shell", content: "npm run dev" }})
  → Execute: Start dev server

Chunk 9: "</boltArtifact>\n\nThe app is now running!"
  → Trigger: onArtifactClose({ id: "todo-app" })
  → Output: "\n\nThe app is now running!"
  → State: insideArtifact = false
```

### State Machine Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        PARSER STATE MACHINE                      │
└─────────────────────────────────────────────────────────────────┘

    START (insideArtifact=false, insideAction=false)
       │
       ├─→ Found "<boltArtifact" ──→ INSIDE_ARTIFACT
       │                              (insideArtifact=true)
       │                                     │
       └─→ Regular text ──→ Output text     ├─→ Found "<boltAction" ──→ INSIDE_ACTION
                                            │                          (insideAction=true)
                                            │                                 │
                                            │                                 ├─→ Accumulate content
                                            │                                 │
                                            │                                 └─→ Found "</boltAction>"
                                            │                                      └─→ Execute action
                                            │                                           └─→ Back to INSIDE_ARTIFACT
                                            │
                                            └─→ Found "</boltArtifact>" ──→ Back to START
```

### Key Features

1. **Streaming Parse**: Handles incomplete tags gracefully
2. **Stateful Processing**: Maintains position across chunks
3. **Real-time Execution**: Actions execute as soon as parsed
4. **Tag Replacement**: Artifacts replaced with UI placeholders
5. **Error Recovery**: Logs warnings for malformed tags

### Special Handling

**File Actions:**
- Callback triggered on OPEN (for UI feedback)
- Content accumulated during streaming
- Executed on CLOSE

**Shell Actions:**
- Callback only on CLOSE (need full command)
- Executed immediately after parsing
- Output streamed to terminal

**Incomplete Chunks:**
- Parser breaks early if tag incomplete
- Position saved for next chunk
- State preserved across chunks

### Performance Optimizations

1. **Incremental Parsing**: Only parse new content
2. **Early Break**: Stop parsing incomplete tags
3. **State Caching**: Preserve parser state per message
4. **Selective Callbacks**: File actions split open/close

### Related Pipelines
- Main Chat Pipeline (provides streaming input)
- Workbench Store (executes parsed actions)
- WebContainer Integration (runs shell commands and writes files)

---

