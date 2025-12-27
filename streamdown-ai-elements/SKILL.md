---
name: streamdown-ai-elements
description: Build production-ready AI chat interfaces with Streamdown (streaming markdown) and AI SDK Elements (composable React components). Use when creating chat UIs, AI assistants, streaming responses, or any AI-powered conversational interface.
---

# Streamdown & AI SDK Elements

Build beautiful, production-ready AI chat interfaces with **Streamdown** (streaming markdown by Vercel) and **AI SDK Elements** (composable React components).

## Quick Start

### Installation

```bash
# Install Streamdown directly
npm i streamdown

# Or use AI Elements (includes Streamdown)
npx ai-elements@latest add message
npx ai-elements@latest add conversation
npx ai-elements@latest add prompt-input
npx ai-elements@latest add reasoning
npx ai-elements@latest add chain-of-thought
npx ai-elements@latest add model-selector
npx ai-elements@latest add queue
npx ai-elements@latest add inline-citation
```

### Requirements
- Node.js >= 18
- React >= 19.1.1 (compatible with React 18+)
- Tailwind CSS (for styling)

---

## Streamdown - Streaming Markdown

Streamdown renders AI-generated markdown in real-time with intelligent handling of incomplete syntax.

### Basic Usage

```tsx
import { Streamdown } from 'streamdown';

// Simple static rendering
<Streamdown>{markdown}</Streamdown>

// With AI streaming
<Streamdown isAnimating={isLoading}>
  {message.content}
</Streamdown>

// Static mode (for pre-generated content)
<Streamdown mode="static">{blogPostContent}</Streamdown>
```

### Full Chat Example with AI SDK

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import { Streamdown } from 'streamdown';

export default function ChatPage() {
  const { messages, input, handleInputChange, handleSubmit, isLoading } = useChat();

  return (
    <div className="flex flex-col h-screen">
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.map((message) => (
          <div
            key={message.id}
            className={message.role === 'user' ? 'text-right' : 'text-left'}
          >
            <div className="inline-block max-w-2xl">
              <Streamdown isAnimating={isLoading && message.role === 'assistant'}>
                {message.content}
              </Streamdown>
            </div>
          </div>
        ))}
      </div>
      
      <form onSubmit={handleSubmit} className="p-4 border-t">
        <input
          value={input}
          onChange={handleInputChange}
          placeholder="Ask me anything..."
          className="w-full px-4 py-2 border rounded-lg"
          disabled={isLoading}
        />
      </form>
    </div>
  );
}
```

### Configuration Props

```tsx
<Streamdown
  // Core
  isAnimating={boolean}           // Enable streaming optimizations
  mode="streaming" | "static"     // Rendering mode
  parseIncompleteMarkdown={true}  // Handle partial markdown

  // Styling
  shikiTheme={['github-light', 'github-dark']}  // Code themes
  className="custom-class"

  // Mermaid diagrams
  mermaid={{
    config: { theme: 'neutral' },
    errorComponent: CustomError
  }}

  // Interactive controls
  controls={{
    table: true,      // Table download button
    code: true,       // Code copy button
    mermaid: {
      download: true,
      copy: true,
      fullscreen: true,
      panZoom: true
    }
  }}

  // Plugins
  rehypePlugins={[...]}  // Custom rehype plugins
  remarkPlugins={[...]}  // Custom remark plugins

  // Custom components
  components={{
    h1: CustomH1,
    code: CustomCode,
    // ... other HTML elements
  }}
>
  {markdown}
</Streamdown>
```

### Built-in Features

| Feature | Description |
|---------|-------------|
| **Code Blocks** | Shiki syntax highlighting for 200+ languages with copy button |
| **Mermaid Diagrams** | Flowcharts, sequence diagrams, state diagrams, Gantt charts |
| **Mathematics** | KaTeX support for inline `$...$` and block `$$...$$` math |
| **GFM** | Tables, task lists, strikethrough, autolinks |
| **Security** | Built-in content hardening against malicious markdown |
| **Memoization** | Smart caching for streaming performance |
| **CJK Support** | Chinese, Japanese, Korean text handling |

---

## AI SDK Elements - Component Library

Pre-built, composable React components for AI chat interfaces.

### Conversation Component

Wraps messages with auto-scroll and scroll-to-bottom button.

```tsx
import {
  Conversation,
  ConversationContent,
  ConversationEmptyState,
  ConversationScrollButton,
} from '@/components/ai-elements/conversation';
import { Message, MessageContent, MessageResponse } from '@/components/ai-elements/message';

<Conversation>
  <ConversationContent>
    {messages.length === 0 ? (
      <ConversationEmptyState
        icon={<MessageSquare className="size-12" />}
        title="Start a conversation"
        description="Type a message below to begin chatting"
      />
    ) : (
      messages.map((message) => (
        <Message from={message.role} key={message.id}>
          <MessageContent>
            <MessageResponse>{message.content}</MessageResponse>
          </MessageContent>
        </Message>
      ))
    )}
  </ConversationContent>
  <ConversationScrollButton />
</Conversation>
```

### Message Component

Comprehensive message display with actions and branching.

```tsx
import {
  Message,
  MessageContent,
  MessageResponse,
  MessageActions,
  MessageAction,
  MessageBranch,
  MessageAttachments,
} from '@/components/ai-elements/message';
import { RefreshCcwIcon, CopyIcon, ThumbsUpIcon, ThumbsDownIcon } from 'lucide-react';

<Message from="assistant">
  <MessageContent>
    <MessageResponse>{part.text}</MessageResponse>
  </MessageContent>
</Message>

{/* With actions */}
<MessageActions>
  <MessageAction onClick={regenerate} label="Retry">
    <RefreshCcwIcon className="size-3" />
  </MessageAction>
  <MessageAction onClick={() => navigator.clipboard.writeText(text)} label="Copy">
    <CopyIcon className="size-3" />
  </MessageAction>
  <MessageAction onClick={handleLike} label="Like">
    <ThumbsUpIcon className="size-3" />
  </MessageAction>
  <MessageAction onClick={handleDislike} label="Dislike">
    <ThumbsDownIcon className="size-3" />
  </MessageAction>
</MessageActions>
```

### Prompt Input Component

Feature-rich input with attachments, model selection, and speech recognition.

```tsx
import {
  PromptInput,
  PromptInputTextarea,
  PromptInputSubmit,
  PromptInputFooter,
  PromptInputTools,
  PromptInputBody,
  PromptInputAttachments,
  PromptInputAttachment,
  PromptInputActionMenu,
  PromptInputActionMenuTrigger,
  PromptInputActionMenuContent,
  PromptInputActionAddAttachments,
  PromptInputSpeechButton,
  PromptInputSelect,
  PromptInputSelectContent,
  PromptInputSelectItem,
  PromptInputSelectTrigger,
  PromptInputSelectValue,
} from '@/components/ai-elements/prompt-input';

<PromptInput onSubmit={handleSubmit} globalDrop multiple>
  <PromptInputAttachments>
    {(attachment) => <PromptInputAttachment data={attachment} />}
  </PromptInputAttachments>
  
  <PromptInputBody>
    <PromptInputTextarea
      value={text}
      onChange={(e) => setText(e.target.value)}
      placeholder="Say something..."
    />
  </PromptInputBody>
  
  <PromptInputFooter>
    <PromptInputTools>
      <PromptInputActionMenu>
        <PromptInputActionMenuTrigger />
        <PromptInputActionMenuContent>
          <PromptInputActionAddAttachments />
        </PromptInputActionMenuContent>
      </PromptInputActionMenu>
      
      <PromptInputSpeechButton 
        onTranscriptionChange={setText} 
        textareaRef={textareaRef} 
      />
      
      <PromptInputSelect value={model} onValueChange={setModel}>
        <PromptInputSelectTrigger>
          <PromptInputSelectValue />
        </PromptInputSelectTrigger>
        <PromptInputSelectContent>
          <PromptInputSelectItem value="gpt-4o">GPT-4o</PromptInputSelectItem>
          <PromptInputSelectItem value="claude-opus-4-20250514">Claude 4</PromptInputSelectItem>
        </PromptInputSelectContent>
      </PromptInputSelect>
    </PromptInputTools>
    
    <PromptInputSubmit status={status} disabled={!text} />
  </PromptInputFooter>
</PromptInput>
```

### Reasoning Component

Display AI reasoning with auto-expand during streaming.

```tsx
import {
  Reasoning,
  ReasoningTrigger,
  ReasoningContent,
} from '@/components/ai-elements/reasoning';

{message.parts.map((part, i) => {
  switch (part.type) {
    case 'reasoning':
      return (
        <Reasoning key={i} isStreaming={status === 'streaming'}>
          <ReasoningTrigger>
            <span>View reasoning</span>
          </ReasoningTrigger>
          <ReasoningContent>
            <Streamdown>{part.reasoning}</Streamdown>
          </ReasoningContent>
        </Reasoning>
      );
    case 'text':
      return <MessageResponse key={i}>{part.text}</MessageResponse>;
  }
})}
```

**Backend Setup for Reasoning:**
```ts
import { streamText, convertToModelMessages } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: 'deepseek/deepseek-r1',  // or other reasoning model
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse({
    sendReasoning: true,  // Enable reasoning parts
  });
}
```

### Chain of Thought Component

Step-by-step visualization of AI reasoning.

```tsx
import {
  ChainOfThought,
  ChainOfThoughtHeader,
  ChainOfThoughtStep,
  ChainOfThoughtContent,
  ChainOfThoughtSearchResults,
  ChainOfThoughtSearchResult,
  ChainOfThoughtImage,
} from '@/components/ai-elements/chain-of-thought';

<ChainOfThought>
  <ChainOfThoughtHeader>
    Thinking process
  </ChainOfThoughtHeader>
  
  <ChainOfThoughtStep status="complete" icon={<SearchIcon />}>
    Searching for information
  </ChainOfThoughtStep>
  
  <ChainOfThoughtSearchResults>
    <ChainOfThoughtSearchResult 
      title="Result 1" 
      url="https://example.com" 
    />
  </ChainOfThoughtSearchResults>
  
  <ChainOfThoughtStep status="active">
    Analyzing results
  </ChainOfThoughtStep>
  
  <ChainOfThoughtContent>
    <Streamdown>{reasoningContent}</Streamdown>
  </ChainOfThoughtContent>
</ChainOfThought>
```

### Model Selector Component

Searchable command palette for AI model selection.

```tsx
import {
  ModelSelector,
  ModelSelectorTrigger,
  ModelSelectorContent,
  ModelSelectorDialog,
  ModelSelectorInput,
  ModelSelectorList,
  ModelSelectorEmpty,
  ModelSelectorGroup,
  ModelSelectorItem,
  ModelSelectorLogo,
  ModelSelectorName,
} from '@/components/ai-elements/model-selector';

<ModelSelector value={model} onValueChange={setModel}>
  <ModelSelectorTrigger>
    <ModelSelectorName />
  </ModelSelectorTrigger>
  
  <ModelSelectorContent>
    <ModelSelectorDialog>
      <ModelSelectorInput placeholder="Search models..." />
      <ModelSelectorList>
        <ModelSelectorEmpty>No models found</ModelSelectorEmpty>
        
        <ModelSelectorGroup heading="OpenAI">
          <ModelSelectorItem value="gpt-4o">
            <ModelSelectorLogo src="/openai.svg" />
            <ModelSelectorName>GPT-4o</ModelSelectorName>
          </ModelSelectorItem>
        </ModelSelectorGroup>
        
        <ModelSelectorGroup heading="Anthropic">
          <ModelSelectorItem value="claude-opus-4-20250514">
            <ModelSelectorLogo src="/anthropic.svg" />
            <ModelSelectorName>Claude 4 Opus</ModelSelectorName>
          </ModelSelectorItem>
        </ModelSelectorGroup>
      </ModelSelectorList>
    </ModelSelectorDialog>
  </ModelSelectorContent>
</ModelSelector>
```

### Inline Citation Component

Hoverable citations with source information.

```tsx
import {
  InlineCitation,
  InlineCitationText,
  InlineCitationCard,
  InlineCitationCardTrigger,
  InlineCitationCardBody,
  InlineCitationSource,
  InlineCitationQuote,
} from '@/components/ai-elements/inline-citation';

<InlineCitation>
  <InlineCitationText>
    According to research
    <InlineCitationCard>
      <InlineCitationCardTrigger>[1]</InlineCitationCardTrigger>
      <InlineCitationCardBody>
        <InlineCitationSource 
          title="Research Paper" 
          url="https://example.com/paper"
        />
        <InlineCitationQuote>
          "The relevant quote from the source..."
        </InlineCitationQuote>
      </InlineCitationCardBody>
    </InlineCitationCard>
    , the findings show...
  </InlineCitationText>
</InlineCitation>
```

### Queue Component

Task lists and message queues with status indicators.

```tsx
import {
  Queue,
  QueueSection,
  QueueSectionTrigger,
  QueueSectionLabel,
  QueueSectionContent,
  QueueList,
  QueueItem,
  QueueItemIndicator,
  QueueItemContent,
  QueueItemDescription,
} from '@/components/ai-elements/queue';

<Queue>
  <QueueSection defaultOpen>
    <QueueSectionTrigger>
      <QueueSectionLabel>In Progress</QueueSectionLabel>
    </QueueSectionTrigger>
    <QueueSectionContent>
      <QueueList>
        <QueueItem status="active">
          <QueueItemIndicator />
          <QueueItemContent>
            Processing request
            <QueueItemDescription>Started 2 mins ago</QueueItemDescription>
          </QueueItemContent>
        </QueueItem>
      </QueueList>
    </QueueSectionContent>
  </QueueSection>
  
  <QueueSection>
    <QueueSectionTrigger>
      <QueueSectionLabel>Completed</QueueSectionLabel>
    </QueueSectionTrigger>
    <QueueSectionContent>
      <QueueList>
        <QueueItem status="complete">
          <QueueItemIndicator />
          <QueueItemContent>Previous task</QueueItemContent>
        </QueueItem>
      </QueueList>
    </QueueSectionContent>
  </QueueSection>
</Queue>
```

---

## Styling & Theming

### CSS Variables (Recommended)

```css
/* globals.css */
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --border: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --border: 217.2 32.6% 17.5%;
  }
}
```

### Tailwind Configuration

**Tailwind v4:**
```css
/* globals.css */
@import "tailwindcss";
@source "../node_modules/streamdown";
```

**Tailwind v3:**
```js
// tailwind.config.js
module.exports = {
  content: [
    './node_modules/streamdown/**/*.{js,ts,jsx,tsx}',
    // ... your paths
  ],
};
```

### Custom Components

```tsx
<Streamdown
  components={{
    h1: ({ children }) => (
      <h1 className="text-4xl font-bold text-primary mb-4">{children}</h1>
    ),
    a: ({ href, children }) => (
      <a href={href} className="text-blue-500 hover:underline" target="_blank">
        {children}
      </a>
    ),
    code: ({ inline, children, className }) => 
      inline ? (
        <code className="bg-muted px-1.5 py-0.5 rounded text-sm">{children}</code>
      ) : (
        <pre className={className}>{children}</pre>
      ),
  }}
>
  {markdown}
</Streamdown>
```

---

## Backend Integration

### API Route with AI SDK

```ts
// app/api/chat/route.ts
import { streamText, UIMessage, convertToModelMessages } from 'ai';

export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages, model, webSearch }: { 
    messages: UIMessage[]; 
    model: string; 
    webSearch?: boolean 
  } = await req.json();

  const result = streamText({
    model: webSearch ? 'perplexity/sonar' : model,
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse({
    sendReasoning: true,  // Include reasoning parts
  });
}
```

---

## Best Practices

### Performance
1. Use `isAnimating` prop only when actively streaming
2. Enable memoization (on by default) for long conversations
3. Use `mode="static"` for pre-generated content like blog posts

### UX
1. Always show empty states with `ConversationEmptyState`
2. Add `ConversationScrollButton` for long conversations
3. Include message actions (copy, retry, feedback)
4. Use `Reasoning` component for transparent AI thinking

### Security
1. Streamdown includes built-in security hardening
2. Use `rehype-harden` for additional protection
3. Restrict URL protocols if needed with configuration

### Accessibility
1. All components include proper ARIA labels
2. Keyboard navigation is built-in
3. Responsive design adapts to screen sizes

---

## Common Patterns

### Complete Chat Interface

```tsx
'use client';

import { useState, useRef } from 'react';
import { useChat } from '@ai-sdk/react';
import { Streamdown } from 'streamdown';
import {
  Conversation,
  ConversationContent,
  ConversationEmptyState,
  ConversationScrollButton,
} from '@/components/ai-elements/conversation';
import {
  Message,
  MessageContent,
  MessageResponse,
  MessageActions,
  MessageAction,
} from '@/components/ai-elements/message';
import {
  PromptInput,
  PromptInputBody,
  PromptInputTextarea,
  PromptInputFooter,
  PromptInputSubmit,
} from '@/components/ai-elements/prompt-input';
import { Reasoning, ReasoningTrigger, ReasoningContent } from '@/components/ai-elements/reasoning';
import { RefreshCcwIcon, CopyIcon, MessageSquare } from 'lucide-react';

export default function ChatPage() {
  const [text, setText] = useState('');
  const textareaRef = useRef<HTMLTextAreaElement>(null);
  const { messages, status, sendMessage, regenerate } = useChat();

  const handleSubmit = () => {
    if (text.trim()) {
      sendMessage({ text });
      setText('');
    }
  };

  return (
    <div className="h-screen flex flex-col max-w-4xl mx-auto p-6">
      <Conversation className="flex-1">
        <ConversationContent>
          {messages.length === 0 ? (
            <ConversationEmptyState
              icon={<MessageSquare className="size-12" />}
              title="Welcome!"
              description="Start a conversation to begin"
            />
          ) : (
            messages.map((message, idx) => (
              <Message from={message.role} key={message.id}>
                <MessageContent>
                  {message.parts.map((part, i) => {
                    switch (part.type) {
                      case 'reasoning':
                        return (
                          <Reasoning key={i} isStreaming={status === 'streaming'}>
                            <ReasoningTrigger>View reasoning</ReasoningTrigger>
                            <ReasoningContent>
                              <Streamdown>{part.reasoning}</Streamdown>
                            </ReasoningContent>
                          </Reasoning>
                        );
                      case 'text':
                        return (
                          <MessageResponse key={i}>
                            <Streamdown 
                              isAnimating={status === 'streaming' && idx === messages.length - 1}
                            >
                              {part.text}
                            </Streamdown>
                          </MessageResponse>
                        );
                      default:
                        return null;
                    }
                  })}
                </MessageContent>
                
                {message.role === 'assistant' && idx === messages.length - 1 && (
                  <MessageActions>
                    <MessageAction onClick={regenerate} label="Retry">
                      <RefreshCcwIcon className="size-3" />
                    </MessageAction>
                    <MessageAction 
                      onClick={() => navigator.clipboard.writeText(
                        message.parts.filter(p => p.type === 'text').map(p => p.text).join('')
                      )} 
                      label="Copy"
                    >
                      <CopyIcon className="size-3" />
                    </MessageAction>
                  </MessageActions>
                )}
              </Message>
            ))
          )}
        </ConversationContent>
        <ConversationScrollButton />
      </Conversation>

      <PromptInput onSubmit={handleSubmit} className="mt-4">
        <PromptInputBody>
          <PromptInputTextarea
            ref={textareaRef}
            value={text}
            onChange={(e) => setText(e.target.value)}
            placeholder="Type your message..."
          />
        </PromptInputBody>
        <PromptInputFooter>
          <PromptInputSubmit 
            status={status === 'streaming' ? 'streaming' : 'ready'} 
            disabled={!text.trim()} 
          />
        </PromptInputFooter>
      </PromptInput>
    </div>
  );
}
```

---

## Resources

- [Streamdown Documentation](https://streamdown.ai/docs)
- [AI SDK Elements](https://ai-sdk.dev/elements)
- [Vercel AI SDK](https://sdk.vercel.ai/docs)
- [Shiki Themes](https://shiki.style/themes)
- [Mermaid Documentation](https://mermaid.js.org/)
- [KaTeX Supported Functions](https://katex.org/docs/supported.html)
