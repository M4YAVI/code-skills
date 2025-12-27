# Project Starter Template

Copy this boilerplate to quickly start a new project with Streamdown and AI Elements.

---

## Quick Start

```bash
# Create Next.js app
npx -y create-next-app@latest my-ai-chat --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"

cd my-ai-chat

# Install dependencies
npm install streamdown ai @ai-sdk/react @ai-sdk/openai

# Add AI Elements components
npx ai-elements@latest add message
npx ai-elements@latest add conversation
npx ai-elements@latest add prompt-input
npx ai-elements@latest add reasoning
```

---

## File Structure

```
src/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts      # API route
│   ├── layout.tsx            # Root layout
│   ├── page.tsx              # Home page
│   └── globals.css           # Global styles
├── components/
│   ├── ai-elements/          # AI Elements (auto-generated)
│   │   ├── conversation/
│   │   ├── message/
│   │   └── prompt-input/
│   └── chat/
│       ├── chat-page.tsx     # Main chat component
│       └── message-item.tsx  # Message rendering
└── lib/
    └── utils.ts              # Utilities
```

---

## Core Files

### `src/app/api/chat/route.ts`

```typescript
import { streamText, UIMessage, convertToModelMessages } from 'ai';
import { openai } from '@ai-sdk/openai';

export const maxDuration = 60;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: openai('gpt-4o'),
    system: 'You are a helpful AI assistant.',
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

### `src/app/page.tsx`

```tsx
import { ChatPage } from '@/components/chat/chat-page';

export default function Home() {
  return (
    <main className="min-h-screen bg-background">
      <ChatPage />
    </main>
  );
}
```

### `src/components/chat/chat-page.tsx`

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
import { MessageSquare, RefreshCcw, Copy, ThumbsUp, ThumbsDown } from 'lucide-react';

export function ChatPage() {
  const [text, setText] = useState('');
  const textareaRef = useRef<HTMLTextAreaElement>(null);
  
  const { messages, status, sendMessage, regenerate } = useChat();

  const handleSubmit = () => {
    if (text.trim()) {
      sendMessage({ text });
      setText('');
    }
  };

  const copyToClipboard = (content: string) => {
    navigator.clipboard.writeText(content);
  };

  return (
    <div className="flex flex-col h-screen max-w-4xl mx-auto">
      {/* Header */}
      <header className="border-b p-4">
        <h1 className="text-xl font-semibold">AI Chat</h1>
      </header>

      {/* Conversation */}
      <Conversation className="flex-1 overflow-hidden">
        <ConversationContent className="p-4">
          {messages.length === 0 ? (
            <ConversationEmptyState
              icon={<MessageSquare className="size-12 text-muted-foreground" />}
              title="Start a conversation"
              description="Type a message below to chat with AI"
            />
          ) : (
            messages.map((message, index) => (
              <div key={message.id} className="mb-6">
                <Message from={message.role}>
                  <MessageContent>
                    {message.parts.map((part, i) => {
                      if (part.type === 'text') {
                        return (
                          <MessageResponse key={i}>
                            <Streamdown
                              isAnimating={
                                status === 'streaming' && 
                                index === messages.length - 1
                              }
                            >
                              {part.text}
                            </Streamdown>
                          </MessageResponse>
                        );
                      }
                      return null;
                    })}
                  </MessageContent>
                </Message>

                {/* Actions for assistant messages */}
                {message.role === 'assistant' && index === messages.length - 1 && (
                  <MessageActions className="mt-2">
                    <MessageAction onClick={regenerate} label="Regenerate">
                      <RefreshCcw className="size-3" />
                    </MessageAction>
                    <MessageAction
                      onClick={() => copyToClipboard(
                        message.parts
                          .filter((p) => p.type === 'text')
                          .map((p) => p.text)
                          .join('')
                      )}
                      label="Copy"
                    >
                      <Copy className="size-3" />
                    </MessageAction>
                    <MessageAction onClick={() => {}} label="Like">
                      <ThumbsUp className="size-3" />
                    </MessageAction>
                    <MessageAction onClick={() => {}} label="Dislike">
                      <ThumbsDown className="size-3" />
                    </MessageAction>
                  </MessageActions>
                )}
              </div>
            ))
          )}
        </ConversationContent>
        <ConversationScrollButton />
      </Conversation>

      {/* Input */}
      <div className="border-t p-4">
        <PromptInput onSubmit={handleSubmit} className="max-w-2xl mx-auto">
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
    </div>
  );
}
```

### `src/app/globals.css`

```css
@import "tailwindcss";

/* Include Streamdown styles */
@source "../node_modules/streamdown";

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

### `.env.local`

```bash
# OpenAI
OPENAI_API_KEY=sk-your-key-here

# Or use other providers:
# ANTHROPIC_API_KEY=sk-ant-...
# GOOGLE_GENERATIVE_AI_API_KEY=...
```

---

## Optional: Add Reasoning Support

### Update API Route

```typescript
// src/app/api/chat/route.ts
import { streamText, UIMessage, convertToModelMessages } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-4o'),
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse({
    sendReasoning: true, // Enable reasoning
  });
}
```

### Update Chat Component

```tsx
import {
  Reasoning,
  ReasoningTrigger,
  ReasoningContent,
} from '@/components/ai-elements/reasoning';

// Inside message rendering:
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
          <Streamdown isAnimating={status === 'streaming'}>
            {part.text}
          </Streamdown>
        </MessageResponse>
      );
  }
})}
```

---

## Optional: Add File Attachments

```bash
npx ai-elements@latest add prompt-input
```

```tsx
<PromptInput onSubmit={handleSubmit} globalDrop multiple>
  <PromptInputAttachments>
    {(attachment) => <PromptInputAttachment data={attachment} />}
  </PromptInputAttachments>
  <PromptInputBody>
    <PromptInputTextarea value={text} onChange={(e) => setText(e.target.value)} />
  </PromptInputBody>
  <PromptInputFooter>
    <PromptInputTools>
      <PromptInputActionMenu>
        <PromptInputActionMenuTrigger />
        <PromptInputActionMenuContent>
          <PromptInputActionAddAttachments />
        </PromptInputActionMenuContent>
      </PromptInputActionMenu>
    </PromptInputTools>
    <PromptInputSubmit status={status} />
  </PromptInputFooter>
</PromptInput>
```

---

## Run the Project

```bash
# Development
npm run dev

# Production build
npm run build
npm run start
```

Open [http://localhost:3000](http://localhost:3000) to see your chat app!

---

## Next Steps

1. **Add authentication** - NextAuth.js, Clerk, or custom
2. **Persist conversations** - Database with Prisma, Drizzle
3. **Add model selection** - Use ModelSelector component
4. **Implement citations** - InlineCitation for RAG
5. **Add error handling** - See PATTERNS.md
6. **Improve accessibility** - See ACCESSIBILITY.md
