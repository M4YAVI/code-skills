# Advanced Patterns & Edge Cases

Production-ready patterns for complex scenarios.

---

## File Upload Handling

### Complete File Upload with Validation

```tsx
'use client';

import { useState, useCallback } from 'react';
import {
  PromptInput,
  PromptInputBody,
  PromptInputTextarea,
  PromptInputFooter,
  PromptInputSubmit,
  PromptInputAttachments,
  PromptInputAttachment,
  PromptInputActionMenu,
  PromptInputActionMenuTrigger,
  PromptInputActionMenuContent,
  PromptInputActionAddAttachments,
} from '@/components/ai-elements/prompt-input';
import { toast } from 'sonner';

const MAX_FILE_SIZE = 10 * 1024 * 1024; // 10MB
const MAX_FILES = 5;
const ACCEPTED_TYPES = ['image/*', '.pdf', '.txt', '.md', '.json'];

export function FileUploadChat() {
  const [text, setText] = useState('');
  const [uploadError, setUploadError] = useState<string | null>(null);
  const { messages, status, sendMessage } = useChat();

  const validateFile = useCallback((file: File): string | null => {
    if (file.size > MAX_FILE_SIZE) {
      return `${file.name} exceeds 10MB limit`;
    }
    
    const isValidType = ACCEPTED_TYPES.some(type => {
      if (type.startsWith('.')) {
        return file.name.endsWith(type);
      }
      if (type.endsWith('/*')) {
        return file.type.startsWith(type.replace('/*', '/'));
      }
      return file.type === type;
    });
    
    if (!isValidType) {
      return `${file.name} is not a supported file type`;
    }
    
    return null;
  }, []);

  const handleSubmit = async (message: PromptInputMessage) => {
    setUploadError(null);
    
    // Validate all files
    if (message.files?.length) {
      for (const file of message.files) {
        const error = validateFile(file);
        if (error) {
          setUploadError(error);
          toast.error(error);
          return;
        }
      }
    }

    try {
      await sendMessage({
        text: message.text || '',
        files: message.files,
      });
      setText('');
    } catch (error) {
      toast.error('Failed to send message');
      console.error(error);
    }
  };

  return (
    <PromptInput
      onSubmit={handleSubmit}
      globalDrop
      multiple
      maxFiles={MAX_FILES}
      maxSize={MAX_FILE_SIZE}
      accept={ACCEPTED_TYPES.join(',')}
      onError={(error) => {
        setUploadError(error.message);
        toast.error(error.message);
      }}
    >
      <PromptInputAttachments>
        {(attachment) => (
          <PromptInputAttachment
            key={attachment.id}
            data={attachment}
            onRemove={() => {
              // Attachment removal is handled automatically
              setUploadError(null);
            }}
          />
        )}
      </PromptInputAttachments>
      
      {uploadError && (
        <div className="text-destructive text-sm px-3 py-1">
          {uploadError}
        </div>
      )}
      
      <PromptInputBody>
        <PromptInputTextarea
          value={text}
          onChange={(e) => setText(e.target.value)}
          placeholder="Type a message or drop files..."
        />
      </PromptInputBody>
      
      <PromptInputFooter>
        <PromptInputActionMenu>
          <PromptInputActionMenuTrigger />
          <PromptInputActionMenuContent>
            <PromptInputActionAddAttachments />
          </PromptInputActionMenuContent>
        </PromptInputActionMenu>
        <PromptInputSubmit status={status} />
      </PromptInputFooter>
    </PromptInput>
  );
}
```

### Image Preview with Lightbox

```tsx
import { useState } from 'react';
import { MessageAttachments, MessageAttachment } from '@/components/ai-elements/message';
import { Dialog, DialogContent } from '@/components/ui/dialog';

function ImageLightbox({ src, alt }: { src: string; alt: string }) {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)} className="cursor-zoom-in">
        <img src={src} alt={alt} className="max-w-xs rounded-lg" />
      </button>
      
      <Dialog open={open} onOpenChange={setOpen}>
        <DialogContent className="max-w-4xl">
          <img src={src} alt={alt} className="w-full h-auto" />
        </DialogContent>
      </Dialog>
    </>
  );
}

function MessageWithAttachments({ message }) {
  return (
    <Message from={message.role}>
      <MessageContent>
        <MessageAttachments>
          {message.attachments?.map((att, i) => (
            att.type === 'image' ? (
              <ImageLightbox key={i} src={att.url} alt={att.name} />
            ) : (
              <MessageAttachment key={i} data={att} />
            )
          ))}
        </MessageAttachments>
        <MessageResponse>{message.content}</MessageResponse>
      </MessageContent>
    </Message>
  );
}
```

---

## Error States & Recovery

### Comprehensive Error Handling

```tsx
'use client';

import { useState, useEffect, useCallback } from 'react';
import { useChat } from '@ai-sdk/react';
import { AlertCircle, RefreshCcw, WifiOff } from 'lucide-react';
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert';
import { Button } from '@/components/ui/button';

type ErrorType = 'network' | 'rate_limit' | 'server' | 'timeout' | 'unknown';

interface ChatError {
  type: ErrorType;
  message: string;
  retryable: boolean;
}

function categorizeError(error: Error): ChatError {
  const message = error.message.toLowerCase();
  
  if (message.includes('network') || message.includes('fetch')) {
    return { type: 'network', message: 'Connection lost', retryable: true };
  }
  if (message.includes('429') || message.includes('rate limit')) {
    return { type: 'rate_limit', message: 'Too many requests. Please wait.', retryable: true };
  }
  if (message.includes('500') || message.includes('server')) {
    return { type: 'server', message: 'Server error. Try again later.', retryable: true };
  }
  if (message.includes('timeout')) {
    return { type: 'timeout', message: 'Request timed out', retryable: true };
  }
  return { type: 'unknown', message: error.message, retryable: false };
}

export function RobustChat() {
  const [chatError, setChatError] = useState<ChatError | null>(null);
  const [retryCount, setRetryCount] = useState(0);
  const [isOnline, setIsOnline] = useState(true);

  const { messages, status, sendMessage, regenerate, error } = useChat({
    onError: (err) => {
      const categorized = categorizeError(err);
      setChatError(categorized);
    },
    onFinish: () => {
      setChatError(null);
      setRetryCount(0);
    },
  });

  // Monitor online status
  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);
    
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  const handleRetry = useCallback(() => {
    if (retryCount >= 3) {
      setChatError({
        type: 'unknown',
        message: 'Max retries reached. Please try again later.',
        retryable: false,
      });
      return;
    }
    
    setRetryCount((c) => c + 1);
    setChatError(null);
    regenerate();
  }, [retryCount, regenerate]);

  // Auto-retry on reconnection
  useEffect(() => {
    if (isOnline && chatError?.type === 'network') {
      handleRetry();
    }
  }, [isOnline, chatError, handleRetry]);

  return (
    <div className="flex flex-col h-full">
      {/* Offline banner */}
      {!isOnline && (
        <Alert variant="destructive" className="rounded-none">
          <WifiOff className="h-4 w-4" />
          <AlertTitle>You're offline</AlertTitle>
          <AlertDescription>
            Messages will be sent when connection is restored.
          </AlertDescription>
        </Alert>
      )}

      <Conversation className="flex-1">
        <ConversationContent>
          {messages.map((msg) => (
            <Message key={msg.id} from={msg.role}>
              <MessageContent>
                <MessageResponse>{msg.content}</MessageResponse>
              </MessageContent>
            </Message>
          ))}
          
          {/* Error display */}
          {chatError && (
            <Alert variant="destructive" className="mx-4 my-2">
              <AlertCircle className="h-4 w-4" />
              <AlertTitle>Error</AlertTitle>
              <AlertDescription className="flex items-center justify-between">
                <span>{chatError.message}</span>
                {chatError.retryable && (
                  <Button size="sm" variant="outline" onClick={handleRetry}>
                    <RefreshCcw className="h-3 w-3 mr-1" />
                    Retry ({3 - retryCount} left)
                  </Button>
                )}
              </AlertDescription>
            </Alert>
          )}
        </ConversationContent>
      </Conversation>

      {/* ... input */}
    </div>
  );
}
```

### Graceful Degradation for Mermaid

```tsx
import { useState, useEffect } from 'react';
import { Streamdown } from 'streamdown';

function MermaidWithFallback({ content }: { content: string }) {
  const [mermaidFailed, setMermaidFailed] = useState(false);

  return (
    <Streamdown
      mermaid={{
        errorComponent: ({ error }) => {
          // Log for debugging
          console.error('Mermaid error:', error);
          
          // Show code block as fallback
          return (
            <div className="space-y-2">
              <div className="text-sm text-muted-foreground">
                ⚠️ Diagram couldn't render. Showing source:
              </div>
              <pre className="bg-muted p-4 rounded-lg overflow-x-auto text-sm">
                <code>{content}</code>
              </pre>
            </div>
          );
        },
      }}
    >
      {content}
    </Streamdown>
  );
}
```

---

## Streaming Edge Cases

### Handle Partial JSON in Tool Calls

```tsx
function StreamingToolCall({ part }) {
  const [parsedArgs, setParsedArgs] = useState(null);
  const [parseError, setParseError] = useState(false);

  useEffect(() => {
    if (part.toolInvocation.state === 'result') {
      try {
        setParsedArgs(JSON.parse(part.toolInvocation.args));
        setParseError(false);
      } catch {
        setParseError(true);
      }
    }
  }, [part.toolInvocation]);

  if (part.toolInvocation.state === 'partial-call') {
    return (
      <div className="flex items-center gap-2 text-muted-foreground">
        <Loader2 className="h-4 w-4 animate-spin" />
        <span>Calling {part.toolInvocation.toolName}...</span>
      </div>
    );
  }

  if (parseError) {
    return (
      <div className="text-destructive">
        Failed to parse tool result
      </div>
    );
  }

  return (
    <div className="border rounded-lg p-3">
      <div className="font-medium">{part.toolInvocation.toolName}</div>
      <pre className="text-sm mt-2">
        {JSON.stringify(parsedArgs, null, 2)}
      </pre>
    </div>
  );
}
```

### Long Message Virtualization

```tsx
import { useVirtualizer } from '@tanstack/react-virtual';
import { useRef } from 'react';

function VirtualizedConversation({ messages }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: messages.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 100, // Estimated message height
    overscan: 5,
  });

  return (
    <div ref={parentRef} className="h-full overflow-auto">
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: '100%',
          position: 'relative',
        }}
      >
        {virtualizer.getVirtualItems().map((virtualRow) => {
          const message = messages[virtualRow.index];
          return (
            <div
              key={message.id}
              style={{
                position: 'absolute',
                top: 0,
                left: 0,
                width: '100%',
                transform: `translateY(${virtualRow.start}px)`,
              }}
            >
              <Message from={message.role}>
                <MessageContent>
                  <MessageResponse>
                    <Streamdown mode="static">{message.content}</Streamdown>
                  </MessageResponse>
                </MessageContent>
              </Message>
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

---

## Multi-Model & Branching

### Response Branching with History

```tsx
'use client';

import { useState, useCallback } from 'react';
import {
  Message,
  MessageContent,
  MessageResponse,
  MessageBranch,
  MessageBranchContent,
  MessageBranchSelector,
  MessageBranchPrevious,
  MessageBranchNext,
  MessageBranchPage,
} from '@/components/ai-elements/message';

interface Branch {
  id: string;
  content: string;
  model: string;
  timestamp: Date;
}

interface MessageWithBranches {
  id: string;
  role: 'user' | 'assistant';
  branches: Branch[];
  activeBranch: number;
}

function BranchableMessage({ message, onBranchChange, onRegenerate }) {
  const [activeBranch, setActiveBranch] = useState(message.activeBranch);
  const currentBranch = message.branches[activeBranch];

  const handleBranchChange = (newIndex: number) => {
    setActiveBranch(newIndex);
    onBranchChange(message.id, newIndex);
  };

  return (
    <Message from={message.role}>
      <MessageContent>
        <MessageBranch>
          <MessageBranchContent>
            <MessageResponse>
              <Streamdown>{currentBranch.content}</Streamdown>
            </MessageResponse>
          </MessageBranchContent>
          
          {message.branches.length > 1 && (
            <MessageBranchSelector>
              <MessageBranchPrevious
                onClick={() => handleBranchChange(Math.max(0, activeBranch - 1))}
                disabled={activeBranch === 0}
              />
              <MessageBranchPage>
                {activeBranch + 1} / {message.branches.length}
              </MessageBranchPage>
              <MessageBranchNext
                onClick={() => handleBranchChange(
                  Math.min(message.branches.length - 1, activeBranch + 1)
                )}
                disabled={activeBranch === message.branches.length - 1}
              />
            </MessageBranchSelector>
          )}
        </MessageBranch>
        
        <div className="text-xs text-muted-foreground mt-1">
          Generated with {currentBranch.model}
        </div>
      </MessageContent>
      
      <MessageActions>
        <MessageAction
          onClick={() => onRegenerate(message.id)}
          label="Regenerate (creates new branch)"
        >
          <RefreshCcwIcon className="size-3" />
        </MessageAction>
      </MessageActions>
    </Message>
  );
}
```

### Compare Models Side-by-Side

```tsx
'use client';

import { useState } from 'react';
import { Streamdown } from 'streamdown';

const MODELS = ['gpt-4o', 'claude-opus-4-20250514', 'gemini-1.5-pro'];

function ModelComparison({ prompt }) {
  const [responses, setResponses] = useState<Record<string, string>>({});
  const [loading, setLoading] = useState<Record<string, boolean>>({});

  const runComparison = async () => {
    setResponses({});
    
    for (const model of MODELS) {
      setLoading((prev) => ({ ...prev, [model]: true }));
      
      const response = await fetch('/api/chat', {
        method: 'POST',
        body: JSON.stringify({ model, messages: [{ role: 'user', content: prompt }] }),
      });
      
      const reader = response.body?.getReader();
      const decoder = new TextDecoder();
      
      while (reader) {
        const { done, value } = await reader.read();
        if (done) break;
        
        const chunk = decoder.decode(value);
        setResponses((prev) => ({
          ...prev,
          [model]: (prev[model] || '') + chunk,
        }));
      }
      
      setLoading((prev) => ({ ...prev, [model]: false }));
    }
  };

  return (
    <div className="space-y-4">
      <Button onClick={runComparison}>Compare Models</Button>
      
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        {MODELS.map((model) => (
          <div key={model} className="border rounded-lg p-4">
            <h3 className="font-semibold mb-2">{model}</h3>
            {loading[model] ? (
              <Loader2 className="animate-spin" />
            ) : (
              <Streamdown mode="static">{responses[model] || ''}</Streamdown>
            )}
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Persistence & History

### Save Conversation to Storage

```tsx
import { useEffect, useCallback } from 'react';
import { useChat } from '@ai-sdk/react';

const STORAGE_KEY = 'chat-history';

function PersistentChat({ conversationId }) {
  const { messages, setMessages, ...chat } = useChat({
    id: conversationId,
    initialMessages: loadMessages(conversationId),
  });

  // Auto-save on message change
  useEffect(() => {
    if (messages.length > 0) {
      saveMessages(conversationId, messages);
    }
  }, [messages, conversationId]);

  const clearHistory = useCallback(() => {
    localStorage.removeItem(`${STORAGE_KEY}-${conversationId}`);
    setMessages([]);
  }, [conversationId, setMessages]);

  return (
    <div>
      <Button onClick={clearHistory} variant="ghost" size="sm">
        Clear History
      </Button>
      {/* ... rest of chat UI */}
    </div>
  );
}

function loadMessages(id: string) {
  try {
    const saved = localStorage.getItem(`${STORAGE_KEY}-${id}`);
    return saved ? JSON.parse(saved) : [];
  } catch {
    return [];
  }
}

function saveMessages(id: string, messages: UIMessage[]) {
  localStorage.setItem(`${STORAGE_KEY}-${id}`, JSON.stringify(messages));
}
```

### Export Conversation

```tsx
function ExportChat({ messages }) {
  const exportAsMarkdown = () => {
    const md = messages
      .map((m) => `## ${m.role === 'user' ? 'You' : 'Assistant'}\n\n${m.content}`)
      .join('\n\n---\n\n');
    
    downloadFile(md, 'conversation.md', 'text/markdown');
  };

  const exportAsJSON = () => {
    const json = JSON.stringify(messages, null, 2);
    downloadFile(json, 'conversation.json', 'application/json');
  };

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="ghost" size="sm">
          <Download className="h-4 w-4" />
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent>
        <DropdownMenuItem onClick={exportAsMarkdown}>
          Export as Markdown
        </DropdownMenuItem>
        <DropdownMenuItem onClick={exportAsJSON}>
          Export as JSON
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}

function downloadFile(content: string, filename: string, type: string) {
  const blob = new Blob([content], { type });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}
```

---

## Rate Limiting & Throttling

### Client-Side Rate Limiting

```tsx
import { useState, useRef, useCallback } from 'react';

const RATE_LIMIT = {
  maxRequests: 10,
  windowMs: 60000, // 1 minute
};

function useRateLimitedChat() {
  const requestTimestamps = useRef<number[]>([]);
  const [isLimited, setIsLimited] = useState(false);
  const [remainingRequests, setRemainingRequests] = useState(RATE_LIMIT.maxRequests);

  const checkRateLimit = useCallback(() => {
    const now = Date.now();
    const windowStart = now - RATE_LIMIT.windowMs;
    
    // Remove old timestamps
    requestTimestamps.current = requestTimestamps.current.filter(
      (ts) => ts > windowStart
    );
    
    const remaining = RATE_LIMIT.maxRequests - requestTimestamps.current.length;
    setRemainingRequests(remaining);
    
    if (remaining <= 0) {
      setIsLimited(true);
      
      // Calculate reset time
      const oldest = requestTimestamps.current[0];
      const resetIn = oldest + RATE_LIMIT.windowMs - now;
      
      setTimeout(() => {
        setIsLimited(false);
        setRemainingRequests(RATE_LIMIT.maxRequests);
      }, resetIn);
      
      return false;
    }
    
    requestTimestamps.current.push(now);
    return true;
  }, []);

  return { isLimited, remainingRequests, checkRateLimit };
}

function RateLimitedChatInput({ onSubmit }) {
  const { isLimited, remainingRequests, checkRateLimit } = useRateLimitedChat();

  const handleSubmit = (message) => {
    if (!checkRateLimit()) {
      toast.error('Rate limit exceeded. Please wait.');
      return;
    }
    onSubmit(message);
  };

  return (
    <div>
      {isLimited && (
        <div className="text-yellow-600 text-sm mb-2">
          Rate limit reached. Please wait...
        </div>
      )}
      <PromptInput onSubmit={handleSubmit}>
        {/* ... */}
        <PromptInputSubmit disabled={isLimited} />
      </PromptInput>
      <div className="text-xs text-muted-foreground">
        {remainingRequests} requests remaining
      </div>
    </div>
  );
}
```

---

## Context & System Prompts

### Dynamic System Prompts

```tsx
function ChatWithContext({ systemPrompt, context }) {
  const { messages, sendMessage } = useChat({
    body: {
      systemPrompt,
      context,
    },
  });

  // Backend receives these in req.json()
  // and prepends to messages
}

// Backend
export async function POST(req: Request) {
  const { messages, systemPrompt, context } = await req.json();

  const result = streamText({
    model: 'gpt-4o',
    system: systemPrompt + (context ? `\n\nContext:\n${context}` : ''),
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

### RAG Integration

```tsx
async function searchRelevantDocs(query: string) {
  const response = await fetch('/api/search', {
    method: 'POST',
    body: JSON.stringify({ query }),
  });
  return response.json();
}

function RAGChat() {
  const { messages, sendMessage, status } = useChat();
  const [searchResults, setSearchResults] = useState([]);

  const handleSubmit = async (message) => {
    // Search for relevant context first
    const results = await searchRelevantDocs(message.text);
    setSearchResults(results);

    // Send with context
    await sendMessage(message, {
      body: {
        context: results.map((r) => r.content).join('\n\n'),
        sources: results.map((r) => ({ title: r.title, url: r.url })),
      },
    });
  };

  return (
    <div>
      <Conversation>
        {messages.map((msg) => (
          <Message key={msg.id} from={msg.role}>
            <MessageContent>
              <MessageResponse>
                <Streamdown>{msg.content}</Streamdown>
              </MessageResponse>
              {/* Show citations */}
              {msg.sources && (
                <InlineCitationCarousel>
                  {msg.sources.map((source, i) => (
                    <InlineCitationSource
                      key={i}
                      title={source.title}
                      url={source.url}
                    />
                  ))}
                </InlineCitationCarousel>
              )}
            </MessageContent>
          </Message>
        ))}
      </Conversation>
    </div>
  );
}
```
