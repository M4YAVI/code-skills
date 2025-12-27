# Migration Guide

Migrate from react-markdown and other markdown renderers to Streamdown.

---

## From react-markdown

### Basic Migration

**Before (react-markdown):**
```tsx
import ReactMarkdown from 'react-markdown';
import remarkGfm from 'remark-gfm';
import rehypeHighlight from 'rehype-highlight';

<ReactMarkdown
  remarkPlugins={[remarkGfm]}
  rehypePlugins={[rehypeHighlight]}
  components={{
    h1: ({ children }) => <h1 className="text-2xl">{children}</h1>,
    code: ({ inline, children, className }) => {
      if (inline) return <code className="bg-gray-100">{children}</code>;
      return <pre className={className}>{children}</pre>;
    },
  }}
>
  {markdown}
</ReactMarkdown>
```

**After (Streamdown):**
```tsx
import { Streamdown } from 'streamdown';

<Streamdown
  components={{
    h1: ({ children }) => <h1 className="text-2xl">{children}</h1>,
    // Code highlighting is built-in with Shiki!
  }}
>
  {markdown}
</Streamdown>
```

### Key Differences

| Feature | react-markdown | Streamdown |
|---------|----------------|------------|
| GFM Support | Requires `remark-gfm` plugin | Built-in |
| Syntax Highlighting | Requires `rehype-highlight` or similar | Built-in with Shiki |
| Math Rendering | Requires `remark-math` + `rehype-katex` | Built-in |
| Mermaid Diagrams | Requires custom plugin | Built-in |
| Streaming Support | None | Native support |
| Incomplete Markdown | Breaks rendering | Handled gracefully |
| Security Hardening | Requires `rehype-sanitize` | Built-in |

### Plugin Migration

**Before:**
```tsx
import remarkGfm from 'remark-gfm';
import remarkMath from 'remark-math';
import rehypeKatex from 'rehype-katex';
import rehypeHighlight from 'rehype-highlight';
import rehypeSanitize from 'rehype-sanitize';

<ReactMarkdown
  remarkPlugins={[remarkGfm, remarkMath]}
  rehypePlugins={[rehypeKatex, rehypeHighlight, rehypeSanitize]}
>
  {markdown}
</ReactMarkdown>
```

**After:**
```tsx
// All these are built-in! Just use:
<Streamdown>{markdown}</Streamdown>

// If you need custom plugins in addition:
<Streamdown
  remarkPlugins={[customRemarkPlugin]}
  rehypePlugins={[customRehypePlugin]}
>
  {markdown}
</Streamdown>
```

### Custom Components Migration

**Before:**
```tsx
<ReactMarkdown
  components={{
    a: ({ href, children }) => (
      <a href={href} target="_blank" rel="noopener noreferrer">
        {children}
      </a>
    ),
    img: ({ src, alt }) => (
      <img src={src} alt={alt} loading="lazy" className="rounded" />
    ),
    pre: ({ children }) => (
      <pre className="bg-gray-900 p-4 rounded">{children}</pre>
    ),
  }}
>
  {markdown}
</ReactMarkdown>
```

**After:**
```tsx
<Streamdown
  components={{
    a: ({ href, children }) => (
      <a href={href} target="_blank" rel="noopener noreferrer">
        {children}
      </a>
    ),
    img: ({ src, alt }) => (
      <img src={src} alt={alt} loading="lazy" className="rounded" />
    ),
    // No need to customize pre - Shiki handles it beautifully
  }}
>
  {markdown}
</Streamdown>
```

### Streaming Support (New!)

**react-markdown** has no streaming support. With Streamdown:

```tsx
import { useChat } from '@ai-sdk/react';

function Chat() {
  const { messages, isLoading } = useChat();

  return messages.map((message) => (
    <Streamdown
      key={message.id}
      isAnimating={isLoading && message.role === 'assistant'}
    >
      {message.content}
    </Streamdown>
  ));
}
```

---

## From marked

### Basic Migration

**Before (marked):**
```tsx
import { marked } from 'marked';
import DOMPurify from 'dompurify';

function Markdown({ content }) {
  const html = DOMPurify.sanitize(marked.parse(content));
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

**After (Streamdown):**
```tsx
import { Streamdown } from 'streamdown';

function Markdown({ content }) {
  return <Streamdown>{content}</Streamdown>;
}
```

### Benefits Over marked
- No `dangerouslySetInnerHTML` needed
- Built-in sanitization
- React components instead of raw HTML
- Streaming support
- Better TypeScript support

---

## From remark-react / rehype-react

**Before:**
```tsx
import { unified } from 'unified';
import remarkParse from 'remark-parse';
import remarkGfm from 'remark-gfm';
import remarkReact from 'remark-react';

async function renderMarkdown(content) {
  const result = await unified()
    .use(remarkParse)
    .use(remarkGfm)
    .use(remarkReact)
    .process(content);
  
  return result.result;
}
```

**After:**
```tsx
import { Streamdown } from 'streamdown';

// Synchronous and simple!
<Streamdown>{content}</Streamdown>
```

---

## Theme/Styling Migration

### From CSS to CSS Variables

**Before (custom CSS):**
```css
.markdown h1 { color: #333; font-size: 2rem; }
.markdown code { background: #f4f4f4; }
.markdown pre { background: #1e1e1e; }
.markdown a { color: blue; }
```

**After (CSS Variables):**
```css
:root {
  --foreground: 222.2 84% 4.9%;
  --muted: 210 40% 96.1%;
  --primary: 217 91% 60%;
}
```

### From highlight.js to Shiki

**Before:**
```tsx
import 'highlight.js/styles/github.css';
import 'highlight.js/styles/github-dark.css';
```

**After:**
```tsx
<Streamdown shikiTheme={['github-light', 'github-dark']}>
  {content}
</Streamdown>
```

Available themes: `github-light`, `github-dark`, `one-dark-pro`, `dracula`, `night-owl`, `material-theme`, and [many more](https://shiki.style/themes).

---

## Static Content Migration

For blog posts, documentation, and other static content:

```tsx
// Static mode skips streaming optimizations
<Streamdown mode="static">
  {blogPostContent}
</Streamdown>
```

---

## Checklist

- [ ] Remove `react-markdown` or `marked` package
- [ ] Install `streamdown`
- [ ] Remove remark/rehype plugins that are now built-in
- [ ] Update component imports
- [ ] Migrate custom components (same API)
- [ ] Replace CSS with CSS variables
- [ ] Replace highlight.js themes with Shiki themes
- [ ] Add `isAnimating` prop for streaming content
- [ ] Test Mermaid and math rendering
- [ ] Verify security hardening works
