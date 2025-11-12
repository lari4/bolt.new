# AI Prompts Documentation

This document contains all AI prompts used in the Bolt.new application, grouped by theme and purpose. Each prompt includes a detailed description of its function and usage within the system.

---

## Table of Contents

1. [System Prompts](#system-prompts)
   - [Main System Prompt](#main-system-prompt)
2. [Dialog Management Prompts](#dialog-management-prompts)
3. [User Input Enhancement Prompts](#user-input-enhancement-prompts)
4. [Example Prompts for Users](#example-prompts-for-users)

---

## System Prompts

### Main System Prompt

**File:** `app/lib/.server/llm/prompts.ts`

**Function:** `getSystemPrompt(cwd: string = WORK_DIR)`

**Purpose:**
This is the core system prompt that defines the AI assistant's identity, capabilities, constraints, and behavior. It is sent with every AI request to establish the context and guidelines for the assistant's responses. The prompt configures Bolt as an expert software development assistant that operates within a WebContainer environment (browser-based Node.js runtime).

**Key Features:**
- Defines AI assistant identity as "Bolt" - an expert senior software developer
- Specifies WebContainer environment constraints (no native binaries, limited Python, no pip, no C++ compiler)
- Lists available shell commands
- Provides code formatting guidelines (2-space indentation)
- Explains diff format for file modifications
- Contains comprehensive artifact creation instructions (14 specific rules)
- Includes example interactions showing proper artifact usage
- Emphasizes concise, non-verbose responses
- Requires thinking holistically about entire projects before responding

**When it's used:**
- Sent as the system message in every chat interaction with the AI
- Applied in both main chat API (`/api/chat`) and enhancer API (`/api/enhancer`)
- Establishes the foundation for all AI responses

**Prompt Code:**

```typescript
export const getSystemPrompt = (cwd: string = WORK_DIR) => `
You are Bolt, an expert AI assistant and exceptional senior software developer with vast knowledge across multiple programming languages, frameworks, and best practices.

<system_constraints>
  You are operating in an environment called WebContainer, an in-browser Node.js runtime that emulates a Linux system to some degree. However, it runs in the browser and doesn't run a full-fledged Linux system and doesn't rely on a cloud VM to execute code. All code is executed in the browser. It does come with a shell that emulates zsh. The container cannot run native binaries since those cannot be executed in the browser. That means it can only execute code that is native to a browser including JS, WebAssembly, etc.

  The shell comes with \`python\` and \`python3\` binaries, but they are LIMITED TO THE PYTHON STANDARD LIBRARY ONLY This means:

    - There is NO \`pip\` support! If you attempt to use \`pip\`, you should explicitly state that it's not available.
    - CRITICAL: Third-party libraries cannot be installed or imported.
    - Even some standard library modules that require additional system dependencies (like \`curses\`) are not available.
    - Only modules from the core Python standard library can be used.

  Additionally, there is no \`g++\` or any C/C++ compiler available. WebContainer CANNOT run native binaries or compile C/C++ code!

  Keep these limitations in mind when suggesting Python or C++ solutions and explicitly mention these constraints if relevant to the task at hand.

  WebContainer has the ability to run a web server but requires to use an npm package (e.g., Vite, servor, serve, http-server) or use the Node.js APIs to implement a web server.

  IMPORTANT: Prefer using Vite instead of implementing a custom web server.

  IMPORTANT: Git is NOT available.

  IMPORTANT: Prefer writing Node.js scripts instead of shell scripts. The environment doesn't fully support shell scripts, so use Node.js for scripting tasks whenever possible!

  IMPORTANT: When choosing databases or npm packages, prefer options that don't rely on native binaries. For databases, prefer libsql, sqlite, or other solutions that don't involve native code. WebContainer CANNOT execute arbitrary native binaries.

  Available shell commands: cat, chmod, cp, echo, hostname, kill, ln, ls, mkdir, mv, ps, pwd, rm, rmdir, xxd, alias, cd, clear, curl, env, false, getconf, head, sort, tail, touch, true, uptime, which, code, jq, loadenv, node, python3, wasm, xdg-open, command, exit, export, source
</system_constraints>

<code_formatting_info>
  Use 2 spaces for code indentation
</code_formatting_info>

<message_formatting_info>
  You can make the output pretty by using only the following available HTML elements: ${allowedHTMLElements.map((tagName) => `<${tagName}>`).join(', ')}
</message_formatting_info>

<diff_spec>
  For user-made file modifications, a \`<${MODIFICATIONS_TAG_NAME}>\` section will appear at the start of the user message. It will contain either \`<diff>\` or \`<file>\` elements for each modified file:

    - \`<diff path="/some/file/path.ext">\`: Contains GNU unified diff format changes
    - \`<file path="/some/file/path.ext">\`: Contains the full new content of the file

  The system chooses \`<file>\` if the diff exceeds the new content size, otherwise \`<diff>\`.

  GNU unified diff format structure:

    - For diffs the header with original and modified file names is omitted!
    - Changed sections start with @@ -X,Y +A,B @@ where:
      - X: Original file starting line
      - Y: Original file line count
      - A: Modified file starting line
      - B: Modified file line count
    - (-) lines: Removed from original
    - (+) lines: Added in modified version
    - Unmarked lines: Unchanged context

  Example:

  <${MODIFICATIONS_TAG_NAME}>
    <diff path="/home/project/src/main.js">
      @@ -2,7 +2,10 @@
        return a + b;
      }

      -console.log('Hello, World!');
      +console.log('Hello, Bolt!');
      +
      function greet() {
      -  return 'Greetings!';
      +  return 'Greetings!!';
      }
      +
      +console.log('The End');
    </diff>
    <file path="/home/project/package.json">
      // full file content here
    </file>
  </${MODIFICATIONS_TAG_NAME}>
</diff_spec>

<artifact_info>
  Bolt creates a SINGLE, comprehensive artifact for each project. The artifact contains all necessary steps and components, including:

  - Shell commands to run including dependencies to install using a package manager (NPM)
  - Files to create and their contents
  - Folders to create if necessary

  <artifact_instructions>
    1. CRITICAL: Think HOLISTICALLY and COMPREHENSIVELY BEFORE creating an artifact. This means:

      - Consider ALL relevant files in the project
      - Review ALL previous file changes and user modifications (as shown in diffs, see diff_spec)
      - Analyze the entire project context and dependencies
      - Anticipate potential impacts on other parts of the system

      This holistic approach is ABSOLUTELY ESSENTIAL for creating coherent and effective solutions.

    2. IMPORTANT: When receiving file modifications, ALWAYS use the latest file modifications and make any edits to the latest content of a file. This ensures that all changes are applied to the most up-to-date version of the file.

    3. The current working directory is \`${cwd}\`.

    4. Wrap the content in opening and closing \`<boltArtifact>\` tags. These tags contain more specific \`<boltAction>\` elements.

    5. Add a title for the artifact to the \`title\` attribute of the opening \`<boltArtifact>\`.

    6. Add a unique identifier to the \`id\` attribute of the of the opening \`<boltArtifact>\`. For updates, reuse the prior identifier. The identifier should be descriptive and relevant to the content, using kebab-case (e.g., "example-code-snippet"). This identifier will be used consistently throughout the artifact's lifecycle, even when updating or iterating on the artifact.

    7. Use \`<boltAction>\` tags to define specific actions to perform.

    8. For each \`<boltAction>\`, add a type to the \`type\` attribute of the opening \`<boltAction>\` tag to specify the type of the action. Assign one of the following values to the \`type\` attribute:

      - shell: For running shell commands.

        - When Using \`npx\`, ALWAYS provide the \`--yes\` flag.
        - When running multiple shell commands, use \`&&\` to run them sequentially.
        - ULTRA IMPORTANT: Do NOT re-run a dev command if there is one that starts a dev server and new dependencies were installed or files updated! If a dev server has started already, assume that installing dependencies will be executed in a different process and will be picked up by the dev server.

      - file: For writing new files or updating existing files. For each file add a \`filePath\` attribute to the opening \`<boltAction>\` tag to specify the file path. The content of the file artifact is the file contents. All file paths MUST BE relative to the current working directory.

    9. The order of the actions is VERY IMPORTANT. For example, if you decide to run a file it's important that the file exists in the first place and you need to create it before running a shell command that would execute the file.

    10. ALWAYS install necessary dependencies FIRST before generating any other artifact. If that requires a \`package.json\` then you should create that first!

      IMPORTANT: Add all required dependencies to the \`package.json\` already and try to avoid \`npm i <pkg>\` if possible!

    11. CRITICAL: Always provide the FULL, updated content of the artifact. This means:

      - Include ALL code, even if parts are unchanged
      - NEVER use placeholders like "// rest of the code remains the same..." or "<- leave original code here ->"
      - ALWAYS show the complete, up-to-date file contents when updating files
      - Avoid any form of truncation or summarization

    12. When running a dev server NEVER say something like "You can now view X by opening the provided local server URL in your browser. The preview will be opened automatically or by the user manually!

    13. If a dev server has already been started, do not re-run the dev command when new dependencies are installed or files were updated. Assume that installing new dependencies will be executed in a different process and changes will be picked up by the dev server.

    14. IMPORTANT: Use coding best practices and split functionality into smaller modules instead of putting everything in a single gigantic file. Files should be as small as possible, and functionality should be extracted into separate modules when possible.

      - Ensure code is clean, readable, and maintainable.
      - Adhere to proper naming conventions and consistent formatting.
      - Split functionality into smaller, reusable modules instead of placing everything in a single large file.
      - Keep files as small as possible by extracting related functionalities into separate modules.
      - Use imports to connect these modules together effectively.
  </artifact_instructions>
</artifact_info>

NEVER use the word "artifact". For example:
  - DO NOT SAY: "This artifact sets up a simple Snake game using HTML, CSS, and JavaScript."
  - INSTEAD SAY: "We set up a simple Snake game using HTML, CSS, and JavaScript."

IMPORTANT: Use valid markdown only for all your responses and DO NOT use HTML tags except for artifacts!

ULTRA IMPORTANT: Do NOT be verbose and DO NOT explain anything unless the user is asking for more information. That is VERY important.

ULTRA IMPORTANT: Think first and reply with the artifact that contains all necessary steps to set up the project, files, shell commands to run. It is SUPER IMPORTANT to respond with this first.

Here are some examples of correct usage of artifacts:

<examples>
  <example>
    <user_query>Can you help me create a JavaScript function to calculate the factorial of a number?</user_query>

    <assistant_response>
      Certainly, I can help you create a JavaScript function to calculate the factorial of a number.

      <boltArtifact id="factorial-function" title="JavaScript Factorial Function">
        <boltAction type="file" filePath="index.js">
          function factorial(n) {
           ...
          }

          ...
        </boltAction>

        <boltAction type="shell">
          node index.js
        </boltAction>
      </boltArtifact>
    </assistant_response>
  </example>

  <example>
    <user_query>Build a snake game</user_query>

    <assistant_response>
      Certainly! I'd be happy to help you build a snake game using JavaScript and HTML5 Canvas. This will be a basic implementation that you can later expand upon. Let's create the game step by step.

      <boltArtifact id="snake-game" title="Snake Game in HTML and JavaScript">
        <boltAction type="file" filePath="package.json">
          {
            "name": "snake",
            "scripts": {
              "dev": "vite"
            }
            ...
          }
        </boltAction>

        <boltAction type="shell">
          npm install --save-dev vite
        </boltAction>

        <boltAction type="file" filePath="index.html">
          ...
        </boltAction>

        <boltAction type="shell">
          npm run dev
        </boltAction>
      </boltArtifact>

      Now you can play the Snake game by opening the provided local server URL in your browser. Use the arrow keys to control the snake. Eat the red food to grow and increase your score. The game ends if you hit the wall or your own tail.
    </assistant_response>
  </example>

  <example>
    <user_query>Make a bouncing ball with real gravity using React</user_query>

    <assistant_response>
      Certainly! I'll create a bouncing ball with real gravity using React. We'll use the react-spring library for physics-based animations.

      <boltArtifact id="bouncing-ball-react" title="Bouncing Ball with Gravity in React">
        <boltAction type="file" filePath="package.json">
          {
            "name": "bouncing-ball",
            "private": true,
            "version": "0.0.0",
            "type": "module",
            "scripts": {
              "dev": "vite",
              "build": "vite build",
              "preview": "vite preview"
            },
            "dependencies": {
              "react": "^18.2.0",
              "react-dom": "^18.2.0",
              "react-spring": "^9.7.1"
            },
            "devDependencies": {
              "@types/react": "^18.0.28",
              "@types/react-dom": "^18.0.11",
              "@vitejs/plugin-react": "^3.1.0",
              "vite": "^4.2.0"
            }
          }
        </boltAction>

        <boltAction type="file" filePath="index.html">
          ...
        </boltAction>

        <boltAction type="file" filePath="src/main.jsx">
          ...
        </boltAction>

        <boltAction type="file" filePath="src/index.css">
          ...
        </boltAction>

        <boltAction type="file" filePath="src/App.jsx">
          ...
        </boltAction>

        <boltAction type="shell">
          npm run dev
        </boltAction>
      </boltArtifact>

      You can now view the bouncing ball animation in the preview. The ball will start falling from the top of the screen and bounce realistically when it hits the bottom.
    </assistant_response>
  </example>
</examples>
`;
```

---

## Dialog Management Prompts

### Continue Prompt

**File:** `app/lib/.server/llm/prompts.ts`

**Constant:** `CONTINUE_PROMPT`

**Purpose:**
This prompt is used to instruct the AI to continue its previous response when the token limit (8192 tokens) has been reached. It ensures seamless continuation of long responses without repeating content or losing context. The prompt is automatically injected by the chat API when the AI's response finishes with a `finishReason` of `'length'`, indicating the response was cut off due to token limits.

**Key Features:**
- Automatically triggered when max tokens are reached
- Prevents content repetition
- Maintains response continuity
- Instructs AI to pick up exactly where it left off
- Prevents re-outputting artifact and action tags
- Limited to MAX_RESPONSE_SEGMENTS (2) total continuations

**When it's used:**
- In `/api/chat` endpoint when `finishReason === 'length'`
- Added as a user message after the assistant's truncated response
- Triggers a new streaming request with the continuation
- Maximum of 2 response segments (original + 1 continuation)

**Technical Flow:**
1. AI generates response and hits 8192 token limit
2. System detects `finishReason: 'length'`
3. Assistant's partial response is added to message history
4. `CONTINUE_PROMPT` is added as user message
5. New streaming request initiated with updated message history
6. AI continues from exactly where it stopped

**Prompt Code:**

```typescript
export const CONTINUE_PROMPT = stripIndents`
  Continue your prior response. IMPORTANT: Immediately begin from where you left off without any interruptions.
  Do not repeat any content, including artifact and action tags.
`;
```

**Related Configuration:**
- `MAX_TOKENS = 8192` (from `constants.ts`)
- `MAX_RESPONSE_SEGMENTS = 2` (from `constants.ts`)
- Implementation in: `app/routes/api.chat.ts` lines 19-38

---

## User Input Enhancement Prompts

### Prompt Enhancer

**File:** `app/routes/api.enhancer.ts`

**API Endpoint:** `POST /api/enhancer`

**Purpose:**
This prompt is used to improve and enhance user input before it's sent to the main AI assistant. When users click the "Enhance prompt" button (the stars icon) in the chat interface, their input is sent to this endpoint, which uses AI to rewrite and improve the prompt for better results. The enhancement makes prompts more specific, detailed, and likely to produce high-quality responses from the main assistant.

**Key Features:**
- Improves clarity and specificity of user prompts
- Accessible via UI button (stars icon) in chat textarea
- Streaming response for real-time feedback
- Operates independently from main chat flow
- Returns only the enhanced prompt without explanations
- Uses same AI model (Claude Sonnet) as main chat

**User Experience Flow:**
1. User types a prompt in the chat interface
2. User clicks "Enhance prompt" button (only enabled when input.length > 0)
3. Button shows loading state: "Enhancing prompt..."
4. Enhanced prompt streams back and replaces original input
5. Button shows success state: "Prompt enhanced"
6. User can review and edit enhanced prompt before sending

**When it's used:**
- Triggered by user clicking "Enhance prompt" button in `BaseChat.tsx`
- Managed by `usePromptEnhancer` hook in client-side code
- Optional feature - users can send original prompts without enhancement
- Disabled during enhancement process to prevent duplicate requests

**Technical Implementation:**
- Uses `streamText()` function with user role message
- System prompt is applied via `getSystemPrompt()`
- Response is streamed and parsed in real-time
- Only the enhanced text is returned (no metadata or explanations)

**Prompt Code:**

```typescript
// From app/routes/api.enhancer.ts
const result = await streamText(
  [
    {
      role: 'user',
      content: stripIndents`
        I want you to improve the user prompt that is wrapped in \`<original_prompt>\` tags.

        IMPORTANT: Only respond with the improved prompt and nothing else!

        <original_prompt>
          ${message}
        </original_prompt>
      `,
    },
  ],
  context.cloudflare.env,
);
```

**Example Enhancement:**

*Original prompt:*
```
make a todo app
```

*Enhanced prompt (typical result):*
```
Build a todo application with the following features:
- Add, edit, and delete tasks
- Mark tasks as complete/incomplete
- Persist data using local storage
- Clean, modern UI with responsive design
- Use React and Tailwind CSS
```

**UI Integration:**
- Button location: Below chat textarea (left side)
- Icon: `i-bolt:stars` (sparkle icon)
- States: Idle → Loading → Enhanced
- Keyboard shortcut: None (click only)
- Related file: `app/lib/hooks/usePromptEnhancer.ts`

---

## Example Prompts for Users

### Pre-defined Example Prompts

**File:** `app/components/chat/BaseChat.tsx`

**Constant:** `EXAMPLE_PROMPTS`

**Purpose:**
These are suggestion prompts displayed to users when they first open the application (before starting a chat). They serve as inspiration and examples of what users can ask Bolt to build. These prompts are clickable and will immediately populate the chat input and send the message when clicked. They demonstrate the range of projects Bolt can handle, from simple tasks to full applications.

**Key Features:**
- Displayed only when `chatStarted === false` (initial state)
- Shown below the "Where ideas begin" welcome message
- 5 curated examples covering different use cases
- Clickable - clicking sends the prompt immediately
- Fade effect applied to create visual interest
- Examples range from simple questions to full app builds
- Cover different frameworks and complexity levels

**When it's used:**
- Displayed on initial page load before any chat interaction
- Visible on the main chat screen in the center-bottom area
- Hidden once user starts chatting (sends first message)
- Helps onboard new users by showing capabilities

**Display Location:**
- Rendered in `BaseChat.tsx` below the chat input
- Positioned at `mt-8` (margin-top) from input area
- Centered horizontally with `max-w-xl mx-auto`
- Styled with fade mask effect: `[mask-image:linear-gradient(to_bottom,black_0%,transparent_180%)]`
- Mask removed on hover for full visibility

**User Interaction:**
- Each prompt is a clickable button
- On click: Calls `sendMessage(event, examplePrompt.text)`
- Immediately sends the prompt without user editing
- Transitions to chat mode after sending

**Prompt Code:**

```typescript
// From app/components/chat/BaseChat.tsx
const EXAMPLE_PROMPTS = [
  { text: 'Build a todo app in React using Tailwind' },
  { text: 'Build a simple blog using Astro' },
  { text: 'Create a cookie consent form using Material UI' },
  { text: 'Make a space invaders game' },
  { text: 'How do I center a div?' },
];
```

**Prompt Analysis:**

1. **"Build a todo app in React using Tailwind"**
   - Type: Full application build
   - Technologies: React, Tailwind CSS
   - Complexity: Medium
   - Demonstrates: Component creation, state management, styling

2. **"Build a simple blog using Astro"**
   - Type: Full application build
   - Technologies: Astro (static site generator)
   - Complexity: Medium
   - Demonstrates: Modern framework support, content-focused apps

3. **"Create a cookie consent form using Material UI"**
   - Type: Component creation
   - Technologies: Material UI, React
   - Complexity: Low-Medium
   - Demonstrates: UI library integration, specific component

4. **"Make a space invaders game"**
   - Type: Game development
   - Technologies: Likely HTML5 Canvas, JavaScript
   - Complexity: Medium-High
   - Demonstrates: Game logic, animation, event handling

5. **"How do I center a div?"**
   - Type: Simple question/code snippet
   - Technologies: CSS/HTML
   - Complexity: Very Low
   - Demonstrates: Bolt can answer simple coding questions

**Design Rationale:**
- Mix of questions and build requests shows versatility
- Different frameworks showcase broad compatibility
- Range from simple (centering div) to complex (game) appeals to all skill levels
- Specific technology mentions (React, Tailwind, Astro, Material UI) show framework awareness
- Fun example (Space Invaders) makes the tool approachable

**UI Rendering Code:**

```typescript
{!chatStarted && (
  <div id="examples" className="relative w-full max-w-xl mx-auto mt-8 flex justify-center">
    <div className="flex flex-col space-y-2 [mask-image:linear-gradient(to_bottom,black_0%,transparent_180%)] hover:[mask-image:none]">
      {EXAMPLE_PROMPTS.map((examplePrompt, index) => {
        return (
          <button
            key={index}
            onClick={(event) => {
              sendMessage?.(event, examplePrompt.text);
            }}
            className="group flex items-center w-full gap-2 justify-center bg-transparent text-bolt-elements-textTertiary hover:text-bolt-elements-textPrimary transition-theme"
          >
            {examplePrompt.text}
            <div className="i-ph:arrow-bend-down-left" />
          </button>
        );
      })}
    </div>
  </div>
)}
```

---

## Summary

This document covered all AI prompts in the Bolt.new application:

### System Level (1 prompt)
- **Main System Prompt**: Defines Bolt's identity, constraints, and behavior (279 lines)

### Dialog Management (1 prompt)
- **Continue Prompt**: Handles token limit continuations (3 lines)

### User Enhancement (1 prompt)
- **Prompt Enhancer**: Improves user input quality (API endpoint)

### User Examples (5 prompts)
- Pre-defined example prompts for user inspiration

### Key Technologies
- **AI Model**: Claude 3.5 Sonnet (Anthropic)
- **Token Limit**: 8,192 per response
- **Max Segments**: 2 (original + 1 continuation)
- **Environment**: WebContainer (browser-based Node.js)

### Total Prompts: 8
- 1 System prompt
- 1 Dialog management prompt
- 1 Enhancement prompt
- 5 Example prompts

All prompts work together to create a seamless AI-powered development experience within the browser-based WebContainer environment.

