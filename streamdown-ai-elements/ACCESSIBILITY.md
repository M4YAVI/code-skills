# Accessibility Guide

Build inclusive AI chat interfaces that work for everyone.

---

## Core Principles

1. **Perceivable** - Content must be presentable in ways users can perceive
2. **Operable** - Interface must be operable with keyboard and assistive tech
3. **Understandable** - Information and UI must be understandable
4. **Robust** - Content must work with current and future assistive tech

---

## Keyboard Navigation

### Built-in Support

All AI Elements components include keyboard navigation:

| Component | Keys | Action |
|-----------|------|--------|
| PromptInput | `Enter` | Submit message |
| PromptInput | `Shift+Enter` | New line |
| PromptInput | `Escape` | Cancel/clear |
| ModelSelector | `↑/↓` | Navigate options |
| ModelSelector | `Enter` | Select option |
| ModelSelector | `Escape` | Close |
| Reasoning | `Enter/Space` | Toggle expanded |
| MessageActions | `Tab` | Navigate actions |
| MessageActions | `Enter/Space` | Activate action |

### Custom Keyboard Handling

```tsx
function AccessibleChat() {
  const inputRef = useRef<HTMLTextAreaElement>(null);

  // Focus input on Cmd/Ctrl + K
  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault();
        inputRef.current?.focus();
      }
    };
    
    document.addEventListener('keydown', handleKeyDown);
    return () => document.removeEventListener('keydown', handleKeyDown);
  }, []);

  return (
    <PromptInput>
      <PromptInputTextarea
        ref={inputRef}
        aria-label="Chat message input"
      />
    </PromptInput>
  );
}
```

### Skip Links

```tsx
function ChatLayout() {
  return (
    <>
      {/* Skip link for keyboard users */}
      <a
        href="#chat-input"
        className="sr-only focus:not-sr-only focus:absolute focus:z-50 
                   focus:p-4 focus:bg-background focus:text-foreground"
      >
        Skip to chat input
      </a>
      
      <Conversation>
        <ConversationContent>
          {/* messages */}
        </ConversationContent>
      </Conversation>
      
      <PromptInput id="chat-input">
        {/* input */}
      </PromptInput>
    </>
  );
}
```

---

## Screen Reader Support

### ARIA Labels

```tsx
<Conversation
  role="log"
  aria-label="Chat conversation"
  aria-live="polite"
  aria-relevant="additions"
>
  <ConversationContent>
    {messages.map((message, index) => (
      <Message
        key={message.id}
        from={message.role}
        aria-label={`${message.role === 'user' ? 'You' : 'Assistant'}: ${message.content.slice(0, 100)}...`}
        aria-setsize={messages.length}
        aria-posinset={index + 1}
      >
        <MessageContent>
          <MessageResponse>{message.content}</MessageResponse>
        </MessageContent>
      </Message>
    ))}
  </ConversationContent>
</Conversation>
```

### Announce New Messages

```tsx
import { useEffect, useRef } from 'react';

function ChatWithAnnouncements({ messages, status }) {
  const announcerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (status === 'streaming') {
      announce('Assistant is typing...');
    }
  }, [status]);

  useEffect(() => {
    const lastMessage = messages[messages.length - 1];
    if (lastMessage?.role === 'assistant' && status !== 'streaming') {
      announce(`Assistant: ${lastMessage.content.slice(0, 200)}`);
    }
  }, [messages, status]);

  const announce = (text: string) => {
    if (announcerRef.current) {
      announcerRef.current.textContent = text;
    }
  };

  return (
    <>
      {/* Screen reader announcements */}
      <div
        ref={announcerRef}
        role="status"
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
      />
      
      {/* Chat content */}
      <Conversation>
        {/* ... */}
      </Conversation>
    </>
  );
}
```

### Descriptive Labels for Actions

```tsx
<MessageActions aria-label="Message actions">
  <MessageAction
    onClick={handleCopy}
    aria-label="Copy message to clipboard"
  >
    <CopyIcon aria-hidden="true" className="size-3" />
    <span className="sr-only">Copy</span>
  </MessageAction>
  
  <MessageAction
    onClick={handleRetry}
    aria-label="Regenerate response"
  >
    <RefreshIcon aria-hidden="true" className="size-3" />
    <span className="sr-only">Retry</span>
  </MessageAction>
  
  <MessageAction
    onClick={handleLike}
    aria-label="Mark response as helpful"
    aria-pressed={isLiked}
  >
    <ThumbsUpIcon aria-hidden="true" className="size-3" />
    <span className="sr-only">{isLiked ? 'Liked' : 'Like'}</span>
  </MessageAction>
</MessageActions>
```

---

## Visual Accessibility

### Color Contrast

Ensure proper contrast ratios (WCAG AA: 4.5:1 for text, 3:1 for UI):

```css
:root {
  /* High contrast text */
  --foreground: 222.2 84% 4.9%;      /* Dark text on light */
  --muted-foreground: 215.4 16.3% 36%; /* Adjusted for contrast */
  
  /* Status colors with sufficient contrast */
  --destructive: 0 72% 45%;           /* Error red */
  --success: 142 76% 30%;             /* Success green */
  --warning: 38 92% 40%;              /* Warning yellow */
}

.dark {
  --foreground: 210 40% 98%;          /* Light text on dark */
  --muted-foreground: 215 20.2% 70%;  /* Adjusted for contrast */
}
```

### Focus Indicators

```css
/* Visible focus states */
:focus-visible {
  outline: 2px solid hsl(var(--ring));
  outline-offset: 2px;
}

/* Custom focus for components */
.message-action:focus-visible {
  ring: 2px;
  ring-offset: 2px;
  ring-color: hsl(var(--primary));
}
```

### Reduced Motion

```tsx
// Respect user preferences
function StreamdownWithReducedMotion({ children, isAnimating }) {
  const prefersReducedMotion = useMediaQuery('(prefers-reduced-motion: reduce)');

  return (
    <Streamdown
      isAnimating={!prefersReducedMotion && isAnimating}
    >
      {children}
    </Streamdown>
  );
}

// CSS approach
@media (prefers-reduced-motion: reduce) {
  .animate-pulse,
  .animate-spin {
    animation: none;
  }
  
  .streamdown-mermaid svg {
    transition: none;
  }
}
```

### Text Scaling

```css
/* Use relative units */
.streamdown {
  font-size: 1rem;        /* Respects user font size */
  line-height: 1.6;       /* Good for readability */
}

.streamdown h1 { font-size: 2em; }
.streamdown h2 { font-size: 1.5em; }
.streamdown code { font-size: 0.9em; }

/* Minimum tap target size */
.message-action {
  min-width: 44px;
  min-height: 44px;
  padding: 8px;
}
```

---

## Cognitive Accessibility

### Clear Status Indicators

```tsx
function StatusIndicator({ status }) {
  const statusConfig = {
    ready: {
      label: 'Ready to send',
      icon: <SendIcon />,
      color: 'text-muted-foreground',
    },
    streaming: {
      label: 'Generating response...',
      icon: <Loader2 className="animate-spin" />,
      color: 'text-primary',
    },
    error: {
      label: 'An error occurred',
      icon: <AlertCircle />,
      color: 'text-destructive',
    },
  };

  const config = statusConfig[status];

  return (
    <div
      role="status"
      aria-live="polite"
      className={`flex items-center gap-2 ${config.color}`}
    >
      {config.icon}
      <span>{config.label}</span>
    </div>
  );
}
```

### Progress Indication

```tsx
function StreamingProgress({ isStreaming, startTime }) {
  const [elapsed, setElapsed] = useState(0);

  useEffect(() => {
    if (!isStreaming) return;
    
    const interval = setInterval(() => {
      setElapsed(Math.floor((Date.now() - startTime) / 1000));
    }, 1000);
    
    return () => clearInterval(interval);
  }, [isStreaming, startTime]);

  if (!isStreaming) return null;

  return (
    <div
      role="progressbar"
      aria-label="Response generation in progress"
      aria-valuenow={elapsed}
      className="text-sm text-muted-foreground"
    >
      Generating response ({elapsed}s)...
    </div>
  );
}
```

### Error Messages

```tsx
function AccessibleError({ error, onRetry }) {
  return (
    <div
      role="alert"
      aria-live="assertive"
      className="bg-destructive/10 border border-destructive rounded-lg p-4"
    >
      <div className="flex items-center gap-2">
        <AlertCircle className="text-destructive" aria-hidden="true" />
        <span className="font-medium">Error</span>
      </div>
      
      <p className="mt-2">{error.message}</p>
      
      <div className="mt-3 flex gap-2">
        <Button
          onClick={onRetry}
          aria-label="Try again"
        >
          Retry
        </Button>
        <Button
          variant="outline"
          onClick={() => navigator.clipboard.writeText(error.message)}
          aria-label="Copy error details to clipboard"
        >
          Copy Error
        </Button>
      </div>
    </div>
  );
}
```

---

## Assistive Technology Testing

### Screen Reader Testing Checklist

- [ ] Messages are announced when they arrive
- [ ] User can distinguish between user and assistant messages
- [ ] Actions have descriptive labels
- [ ] Forms have proper labels
- [ ] Errors are announced
- [ ] Status changes are announced
- [ ] Navigation is logical

### Keyboard Testing Checklist

- [ ] All interactive elements are focusable
- [ ] Focus order is logical
- [ ] Focus is visible
- [ ] No keyboard traps
- [ ] Shortcuts are documented
- [ ] Skip links work

### Tools

```bash
# Automated accessibility testing
npm install -D axe-core @axe-core/react

# Usage in tests
import { axe, toHaveNoViolations } from 'jest-axe';
expect.extend(toHaveNoViolations);

test('chat is accessible', async () => {
  const { container } = render(<Chat />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

---

## Complete Accessible Chat Example

```tsx
'use client';

import { useRef, useEffect, useState } from 'react';
import { useChat } from '@ai-sdk/react';
import { Streamdown } from 'streamdown';

export function AccessibleChat() {
  const inputRef = useRef<HTMLTextAreaElement>(null);
  const announceRef = useRef<HTMLDivElement>(null);
  const [prefersReducedMotion] = useState(
    () => window.matchMedia('(prefers-reduced-motion: reduce)').matches
  );
  
  const { messages, status, sendMessage } = useChat();

  // Announce status changes
  useEffect(() => {
    if (status === 'streaming') {
      announce('Assistant is generating a response...');
    } else if (status === 'error') {
      announce('An error occurred. Please try again.');
    }
  }, [status]);

  // Announce new messages
  useEffect(() => {
    const last = messages[messages.length - 1];
    if (last?.role === 'assistant' && status !== 'streaming') {
      announce(`Assistant replied: ${last.content.slice(0, 150)}...`);
    }
  }, [messages, status]);

  const announce = (text: string) => {
    if (announceRef.current) {
      announceRef.current.textContent = text;
    }
  };

  return (
    <div className="flex flex-col h-screen">
      {/* Skip link */}
      <a
        href="#chat-input"
        className="sr-only focus:not-sr-only focus:absolute focus:z-50 
                   focus:p-4 focus:bg-background"
      >
        Skip to chat input
      </a>

      {/* Screen reader announcements */}
      <div
        ref={announceRef}
        role="status"
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
      />

      {/* Main conversation */}
      <main
        role="log"
        aria-label="Chat conversation"
        aria-live="polite"
        className="flex-1 overflow-auto p-4"
      >
        {messages.length === 0 ? (
          <div role="status" className="text-center text-muted-foreground">
            No messages yet. Start a conversation below.
          </div>
        ) : (
          messages.map((message, index) => (
            <article
              key={message.id}
              aria-label={`${message.role === 'user' ? 'You' : 'Assistant'}`}
              aria-setsize={messages.length}
              aria-posinset={index + 1}
              className="mb-4"
            >
              <div className="font-semibold mb-1">
                {message.role === 'user' ? 'You' : 'Assistant'}
              </div>
              
              <Streamdown
                isAnimating={!prefersReducedMotion && status === 'streaming'}
              >
                {message.content}
              </Streamdown>
              
              {message.role === 'assistant' && (
                <div
                  role="group"
                  aria-label="Message actions"
                  className="mt-2 flex gap-2"
                >
                  <button
                    aria-label="Copy message"
                    onClick={() => navigator.clipboard.writeText(message.content)}
                    className="p-2 hover:bg-muted rounded focus-visible:ring-2"
                  >
                    <CopyIcon aria-hidden="true" className="size-4" />
                  </button>
                </div>
              )}
            </article>
          ))
        )}
        
        {status === 'streaming' && (
          <div role="status" aria-live="polite" className="text-muted-foreground">
            Generating response...
          </div>
        )}
      </main>

      {/* Input form */}
      <form
        onSubmit={(e) => {
          e.preventDefault();
          const formData = new FormData(e.currentTarget);
          sendMessage({ text: formData.get('message') as string });
          e.currentTarget.reset();
        }}
        className="border-t p-4"
      >
        <label htmlFor="chat-input" className="sr-only">
          Type your message
        </label>
        
        <textarea
          ref={inputRef}
          id="chat-input"
          name="message"
          aria-describedby="input-help"
          placeholder="Type your message..."
          className="w-full p-3 border rounded-lg resize-none
                     focus-visible:ring-2 focus-visible:ring-primary"
          rows={2}
        />
        
        <div id="input-help" className="sr-only">
          Press Enter to submit, Shift+Enter for new line
        </div>
        
        <button
          type="submit"
          disabled={status === 'streaming'}
          aria-label={status === 'streaming' ? 'Waiting for response' : 'Send message'}
          className="mt-2 px-4 py-2 bg-primary text-primary-foreground rounded
                     disabled:opacity-50 focus-visible:ring-2"
        >
          {status === 'streaming' ? 'Generating...' : 'Send'}
        </button>
      </form>
    </div>
  );
}
```

---

## Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Inclusive Components](https://inclusive-components.design/)
- [Deque University](https://dequeuniversity.com/)
- [A11y Project Checklist](https://www.a11yproject.com/checklist/)
