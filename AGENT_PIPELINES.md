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

