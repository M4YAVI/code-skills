# Troubleshooting Guide

Common issues and solutions for Streamdown and AI SDK Elements.

---

## Installation Issues

### Package shiki can't be external warning

**Problem:** Warning when using Streamdown with bundlers.

**Solution:** This is expected for SSR scenarios. The warning can be ignored, or configure your bundler:

```js
// next.config.js
module.exports = {
  experimental: {
    serverComponentsExternalPackages: ['shiki'],
  },
};
```

### CSS loading error with Vite SSR

**Problem:** CSS import errors in SSR mode.

**Solution:** Import CSS in your client entry:

```ts
// client entry
import 'streamdown/styles.css';
```

### Module not found: vscode-jsonrpc (Next.js)

**Problem:** Build error with Next.js.

**Solution:** Add to next.config.js:

```js
module.exports = {
  webpack: (config) => {
    config.resolve.fallback = {
      ...config.resolve.fallback,
      net: false,
    };
    return config;
  },
};
```

---

## Styling Issues

### Components have no styles

**Problem:** Components render but look unstyled.

**Solutions:**

1. **Ensure Tailwind is configured:**

```js
// tailwind.config.js (v3)
module.exports = {
  content: [
    './node_modules/streamdown/**/*.{js,ts,jsx,tsx}',
    './node_modules/@ai-sdk/elements/**/*.{js,ts,jsx,tsx}',
  ],
};
```

```css
/* globals.css (Tailwind v4) */
@import "tailwindcss";
@source "../node_modules/streamdown";
```

2. **Check CSS variables are defined:**

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  /* ... other variables */
}
```

### Dark mode not working

**Problem:** Components don't respond to dark mode.

**Solution:** Ensure dark mode class is applied:

```tsx
// With next-themes
<html className={theme}>
```

```css
.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  /* ... dark mode variables */
}
```

### Code blocks have wrong colors

**Problem:** Syntax highlighting colors are off.

**Solution:** Specify themes explicitly:

```tsx
<Streamdown shikiTheme={['github-light', 'github-dark']}>
  {content}
</Streamdown>
```

---

## Streaming Issues

### Content flickers during streaming

**Problem:** Markdown re-renders cause flickering.

**Solution:** Use `isAnimating` prop correctly:

```tsx
// ✓ Correct - only animate for the current streaming message
<Streamdown isAnimating={isLoading && isLastMessage}>
  {content}
</Streamdown>

// ✗ Wrong - animating all messages
<Streamdown isAnimating={isLoading}>
  {content}
</Streamdown>
```

### Incomplete markdown renders incorrectly

**Problem:** Partial syntax like `**bold` shows as text.

**Solution:** Ensure `parseIncompleteMarkdown` is enabled (default):

```tsx
<Streamdown parseIncompleteMarkdown={true}>
  {streamingContent}
</Streamdown>
```

### Tables/code blocks break during streaming

**Problem:** Complex blocks render incorrectly mid-stream.

**Solution:** This is expected behavior. Streamdown handles this automatically. If issues persist:

1. Check that content is being streamed correctly
2. Ensure `mode="streaming"` (default)
3. Check for malformed markdown in the source

---

## Component Issues

### Conversation doesn't auto-scroll

**Problem:** Messages don't scroll into view.

**Solution:** Ensure ConversationScrollButton is included:

```tsx
<Conversation>
  <ConversationContent>
    {/* messages */}
  </ConversationContent>
  <ConversationScrollButton /> {/* Required! */}
</Conversation>
```

### PromptInput attachments not working

**Problem:** File uploads don't appear.

**Solution:** Ensure state is properly managed:

```tsx
<PromptInput onSubmit={handleSubmit} globalDrop multiple>
  <PromptInputAttachments>
    {(attachment) => (
      <PromptInputAttachment 
        key={attachment.id} 
        data={attachment} 
      />
    )}
  </PromptInputAttachments>
  {/* ... rest */}
</PromptInput>
```

### Reasoning component doesn't expand

**Problem:** Reasoning panel stays collapsed during streaming.

**Solution:** Pass `isStreaming` prop:

```tsx
<Reasoning isStreaming={status === 'streaming'}>
  <ReasoningTrigger>View reasoning</ReasoningTrigger>
  <ReasoningContent>{content}</ReasoningContent>
</Reasoning>
```

### Message actions don't show

**Problem:** Copy/retry buttons not visible.

**Solution:** Ensure MessageActions is inside Message but visible:

```tsx
<Message from="assistant">
  <MessageContent>
    <MessageResponse>{content}</MessageResponse>
  </MessageContent>
</Message>
{/* Actions AFTER Message, not inside */}
<MessageActions>
  <MessageAction onClick={handleCopy} label="Copy">
    <CopyIcon />
  </MessageAction>
</MessageActions>
```

---

## Mermaid Diagram Issues

### Diagrams not rendering

**Problem:** Mermaid blocks show as code.

**Solutions:**

1. **Check syntax:** Ensure code block has `mermaid` language:
   ````md
   ```mermaid
   graph TD
     A --> B
   ```
   ````

2. **Check for errors:** Use error component:
   ```tsx
   <Streamdown
     mermaid={{
       errorComponent: ({ error }) => (
         <div className="text-red-500">{error.message}</div>
       ),
     }}
   >
     {content}
   </Streamdown>
   ```

### Diagrams too small/large

**Solution:** Use CSS to control size:

```css
.streamdown-mermaid {
  max-width: 100%;
  overflow-x: auto;
}

.streamdown-mermaid svg {
  max-height: 500px;
}
```

### Theme mismatch

**Solution:** Match Mermaid theme to app:

```tsx
<Streamdown
  mermaid={{
    config: {
      theme: isDarkMode ? 'dark' : 'default',
    },
  }}
>
  {content}
</Streamdown>
```

---

## Math Rendering Issues

### LaTeX not rendering

**Problem:** Math equations show as raw text.

**Solution:** Check syntax:

```markdown
<!-- Inline: Use single $ -->
The formula $E = mc^2$ is famous.

<!-- Block: Use double $$ -->
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

### Currency symbols interpreted as math

**Problem:** `$100` renders as math.

**Solution:** Escape dollar signs:

```markdown
The price is \$100 or use USD 100.
```

---

## API/Backend Issues

### Reasoning not appearing

**Problem:** Model supports reasoning but it doesn't show.

**Solution:** Enable reasoning in response:

```ts
// Backend
return result.toUIMessageStreamResponse({
  sendReasoning: true, // Required!
});
```

### Stream stops unexpectedly

**Problem:** Response cuts off mid-stream.

**Solutions:**

1. **Increase timeout:**
   ```ts
   export const maxDuration = 60; // 60 seconds
   ```

2. **Check for errors:**
   ```tsx
   const { error } = useChat({
     onError: (e) => console.error('Chat error:', e),
   });
   ```

### Wrong model being used

**Problem:** Responses don't match expected model.

**Solution:** Verify model is passed to backend:

```tsx
// Frontend
sendMessage({ text: input }, { body: { model: selectedModel } });

// Backend
const { model, messages } = await req.json();
const result = streamText({ model, messages });
```

---

## Performance Issues

### Slow rendering with long conversations

**Solutions:**

1. **Virtualize messages:** Use react-window or similar
2. **Limit history:** Only render recent messages
3. **Use static mode for old messages:**
   ```tsx
   <Streamdown mode={isOldMessage ? 'static' : 'streaming'}>
     {content}
   </Streamdown>
   ```

### High memory usage

**Solutions:**

1. **Clear old conversations:** Implement pagination
2. **Optimize images:** Compress attachments
3. **Limit Mermaid complexity:** Simplify diagrams

---

## TypeScript Issues

### Type errors with components

**Problem:** Props not recognized.

**Solution:** Import types explicitly:

```tsx
import type { UIMessage } from 'ai';
import type { BundledTheme } from 'shiki';

const themes: [BundledTheme, BundledTheme] = ['github-light', 'github-dark'];
```

### Message parts type narrowing

**Solution:** Use switch statement:

```tsx
message.parts.map((part, i) => {
  switch (part.type) {
    case 'text':
      return <MessageResponse key={i}>{part.text}</MessageResponse>;
    case 'reasoning':
      return <Reasoning key={i}>{part.reasoning}</Reasoning>;
    case 'tool-invocation':
      return <ToolCall key={i} invocation={part.toolInvocation} />;
    default:
      return null;
  }
});
```

---

## Quick Fixes Checklist

- [ ] Tailwind configured to scan node_modules
- [ ] CSS variables defined in :root
- [ ] Dark mode class applied to html/body
- [ ] `isAnimating` only on streaming message
- [ ] `ConversationScrollButton` included
- [ ] `sendReasoning: true` in backend
- [ ] `maxDuration` set for long responses
- [ ] Mermaid code blocks use correct syntax
- [ ] Math uses proper `$` or `$$` delimiters
