# Component API Reference

Quick reference for all component props and hooks.

---

## Streamdown Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `string` | - | Markdown content to render |
| `isAnimating` | `boolean` | `false` | Enable streaming optimizations |
| `mode` | `"streaming" \| "static"` | `"streaming"` | Rendering mode |
| `parseIncompleteMarkdown` | `boolean` | `true` | Handle partial markdown syntax |
| `shikiTheme` | `[BundledTheme, BundledTheme]` | `['github-light', 'github-dark']` | Light/dark code themes |
| `className` | `string` | - | Container class name |
| `components` | `Record<string, Component>` | - | Custom component overrides |
| `mermaid` | `MermaidOptions` | - | Mermaid diagram configuration |
| `controls` | `ControlsConfig` | - | Interactive controls config |
| `rehypePlugins` | `Plugin[]` | - | Additional rehype plugins |
| `remarkPlugins` | `Plugin[]` | - | Additional remark plugins |

### MermaidOptions

```ts
interface MermaidOptions {
  config?: MermaidConfig;
  errorComponent?: React.ComponentType<{ error: Error }>;
}
```

### ControlsConfig

```ts
interface ControlsConfig {
  table?: boolean;
  code?: boolean;
  mermaid?: {
    download?: boolean;
    copy?: boolean;
    fullscreen?: boolean;
    panZoom?: boolean;
  };
}
```

---

## Message Components

### `<Message />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `from` | `"user" \| "assistant"` | ✓ | Message sender role |
| `children` | `ReactNode` | ✓ | Message content |
| `className` | `string` | | Additional class names |

### `<MessageContent />`

Container for message parts (text, reasoning, attachments).

### `<MessageResponse />`

Renders the text response with Streamdown.

| Prop | Type | Description |
|------|------|-------------|
| `children` | `ReactNode` | Content to render |

### `<MessageActions />`

Container for action buttons.

### `<MessageAction />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `onClick` | `() => void` | ✓ | Click handler |
| `label` | `string` | ✓ | Tooltip label |
| `children` | `ReactNode` | ✓ | Icon content |

### `<MessageBranch />`

Response branching navigation.

| Prop | Type | Description |
|------|------|-------------|
| `branches` | `Branch[]` | Available response branches |
| `currentBranch` | `number` | Current branch index |
| `onBranchChange` | `(index: number) => void` | Branch change handler |

### `<MessageAttachments />`

Container for file attachments.

---

## Conversation Components

### `<Conversation />`

| Prop | Type | Description |
|------|------|-------------|
| `children` | `ReactNode` | Conversation content |
| `className` | `string` | Additional classes |

### `<ConversationContent />`

Scrollable message container.

### `<ConversationEmptyState />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `icon` | `ReactNode` | | Icon element |
| `title` | `string` | ✓ | Title text |
| `description` | `string` | | Description text |

### `<ConversationScrollButton />`

Auto-shows when not at bottom of conversation.

---

## Prompt Input Components

### `<PromptInput />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `onSubmit` | `(message: PromptInputMessage) => void` | ✓ | Submit handler |
| `globalDrop` | `boolean` | | Enable document-wide drag-drop |
| `multiple` | `boolean` | | Allow multiple attachments |
| `maxFiles` | `number` | | Max file count |
| `maxSize` | `number` | | Max file size in bytes |
| `accept` | `string` | | Accepted file types |
| `className` | `string` | | Additional classes |

### `<PromptInputTextarea />`

| Prop | Type | Description |
|------|------|-------------|
| `value` | `string` | Controlled value |
| `onChange` | `(e: ChangeEvent) => void` | Change handler |
| `placeholder` | `string` | Placeholder text |
| `minHeight` | `number` | Min textarea height |
| `maxHeight` | `number` | Max textarea height |

### `<PromptInputSubmit />`

| Prop | Type | Description |
|------|------|-------------|
| `status` | `"ready" \| "streaming" \| "disabled"` | Button state |
| `disabled` | `boolean` | Disable button |

### `<PromptInputSpeechButton />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `onTranscriptionChange` | `(text: string) => void` | ✓ | Transcription callback |
| `textareaRef` | `RefObject<HTMLTextAreaElement>` | ✓ | Textarea reference |

### `<PromptInputAttachments />`

| Prop | Type | Description |
|------|------|-------------|
| `children` | `(attachment: Attachment) => ReactNode` | Render function |

---

## Reasoning Components

### `<Reasoning />`

| Prop | Type | Description |
|------|------|-------------|
| `isStreaming` | `boolean` | Auto-expand during streaming |
| `defaultOpen` | `boolean` | Initially open |
| `children` | `ReactNode` | Content |

### `<ReasoningTrigger />`

Toggle button for reasoning panel.

### `<ReasoningContent />`

Content container that shows/hides.

---

## Chain of Thought Components

### `<ChainOfThought />`

| Prop | Type | Description |
|------|------|-------------|
| `defaultOpen` | `boolean` | Initially open |
| `children` | `ReactNode` | Steps content |

### `<ChainOfThoughtHeader />`

Collapsible header/trigger.

### `<ChainOfThoughtStep />`

| Prop | Type | Description |
|------|------|-------------|
| `status` | `"complete" \| "active" \| "pending"` | Step status |
| `icon` | `ReactNode` | Step icon |
| `children` | `ReactNode` | Step label |

### `<ChainOfThoughtSearchResults />`

Container for search results.

### `<ChainOfThoughtSearchResult />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | ✓ | Result title |
| `url` | `string` | ✓ | Result URL |

### `<ChainOfThoughtContent />`

Container for reasoning content.

### `<ChainOfThoughtImage />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `src` | `string` | ✓ | Image source |
| `alt` | `string` | ✓ | Alt text |
| `caption` | `string` | | Image caption |

---

## Model Selector Components

### `<ModelSelector />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `value` | `string` | ✓ | Selected model ID |
| `onValueChange` | `(value: string) => void` | ✓ | Selection handler |

### `<ModelSelectorTrigger />`

Button that opens selector.

### `<ModelSelectorContent />`

Dropdown content container.

### `<ModelSelectorDialog />`

Dialog/popover container.

### `<ModelSelectorInput />`

| Prop | Type | Description |
|------|------|-------------|
| `placeholder` | `string` | Search placeholder |

### `<ModelSelectorList />`

List container for items.

### `<ModelSelectorEmpty />`

Content when no matches.

### `<ModelSelectorGroup />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `heading` | `string` | ✓ | Group heading |

### `<ModelSelectorItem />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `value` | `string` | ✓ | Model ID |

### `<ModelSelectorLogo />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `src` | `string` | ✓ | Logo image source |

### `<ModelSelectorName />`

Displays model name.

---

## Inline Citation Components

### `<InlineCitation />`

Container for citation system.

### `<InlineCitationText />`

Text content with inline citations.

### `<InlineCitationCard />`

Hoverable citation card container.

### `<InlineCitationCardTrigger />`

The clickable citation number `[1]`.

### `<InlineCitationCardBody />`

Card content container.

### `<InlineCitationSource />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | ✓ | Source title |
| `url` | `string` | ✓ | Source URL |

### `<InlineCitationQuote />`

Quoted text from source.

### `<InlineCitationCarousel />`

Multiple citations carousel.

---

## Queue Components

### `<Queue />`

Container for queue sections.

### `<QueueSection />`

| Prop | Type | Description |
|------|------|-------------|
| `defaultOpen` | `boolean` | Initially expanded |

### `<QueueSectionTrigger />`

Section toggle button.

### `<QueueSectionLabel />`

Section title.

### `<QueueSectionContent />`

Section content container.

### `<QueueList />`

List of queue items.

### `<QueueItem />`

| Prop | Type | Description |
|------|------|-------------|
| `status` | `"complete" \| "active" \| "pending"` | Item status |

### `<QueueItemIndicator />`

Status indicator (checkmark, spinner, etc.).

### `<QueueItemContent />`

Item content text.

### `<QueueItemDescription />`

Secondary description text.

### `<QueueItemActions />`

Container for item actions.

### `<QueueItemAction />`

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `onClick` | `() => void` | ✓ | Action handler |

---

## Hooks

### useChat (from @ai-sdk/react)

```ts
const {
  messages,          // UIMessage[]
  input,             // string
  setInput,          // (value: string) => void
  handleInputChange, // (e: ChangeEvent) => void
  handleSubmit,      // (e: FormEvent) => void
  sendMessage,       // (message: { text: string; files?: File[] }, options?) => void
  status,            // "streaming" | "ready" | "error"
  isLoading,         // boolean
  regenerate,        // () => void
  stop,              // () => void
  error,             // Error | undefined
} = useChat({
  api?: string;                    // API endpoint (default: /api/chat)
  id?: string;                     // Conversation ID
  initialMessages?: UIMessage[];   // Initial messages
  onError?: (error: Error) => void;
  onFinish?: (message: UIMessage) => void;
});
```

### usePromptInputAttachments

```ts
const {
  attachments,       // Attachment[]
  addAttachment,     // (file: File) => void
  removeAttachment,  // (id: string) => void
  clearAttachments,  // () => void
} = usePromptInputAttachments();
```

### usePromptInputController

```ts
const {
  value,       // string
  setValue,    // (value: string) => void
  submit,      // () => void
  clear,       // () => void
  focus,       // () => void
} = usePromptInputController();
```

---

## Types

```ts
interface UIMessage {
  id: string;
  role: 'user' | 'assistant' | 'system';
  content: string;
  parts: MessagePart[];
  createdAt?: Date;
}

type MessagePart =
  | { type: 'text'; text: string }
  | { type: 'reasoning'; reasoning: string }
  | { type: 'tool-invocation'; toolInvocation: ToolInvocation }
  | { type: 'file'; file: FileData };

interface Attachment {
  id: string;
  file: File;
  url: string;
  type: 'image' | 'file';
}

interface PromptInputMessage {
  text?: string;
  files?: File[];
}
```
