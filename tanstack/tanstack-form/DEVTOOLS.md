# TanStack Form DevTools

## Installation

```bash
npm install @tanstack/react-devtools @tanstack/react-form-devtools
```

## Setup

### Step 1: Import TanStackDevtools

Add to your application root:

```tsx
// main.tsx or App.tsx
import { TanStackDevtools } from '@tanstack/react-devtools'
import { formDevtoolsPlugin } from '@tanstack/react-form-devtools'
import App from './App'
import { createRoot } from 'react-dom/client'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
    <TanStackDevtools plugins={[formDevtoolsPlugin()]} />
  </StrictMode>
)
```

### Step 2: Configure (Optional)

```tsx
<TanStackDevtools
  plugins={[formDevtoolsPlugin()]}
  initialIsOpen={false}
  buttonPosition="bottom-right"   // or "bottom-left", "top-right", "top-left"
  panelPosition="bottom"          // or "right", "left", "top"
/>
```

## Features

The DevTools panel provides:

- **Form State Viewer**: See all form values in real-time
- **Field Inspector**: Inspect individual field state, meta, and validation
- **Error Tracking**: View all validation errors at once
- **State History**: Track form state changes over time
- **Submission Monitor**: Watch form submissions and their results

## Production Build

DevTools are automatically tree-shaken in production builds. To explicitly exclude:

```tsx
import { TanStackDevtools } from '@tanstack/react-devtools'

const showDevtools = process.env.NODE_ENV === 'development'

function App() {
  return (
    <>
      <MainApp />
      {showDevtools && (
        <TanStackDevtools plugins={[formDevtoolsPlugin()]} />
      )}
    </>
  )
}
```

## Combining with TanStack Query DevTools

```tsx
import { TanStackDevtools } from '@tanstack/react-devtools'
import { formDevtoolsPlugin } from '@tanstack/react-form-devtools'
import { queryDevtoolsPlugin } from '@tanstack/react-query-devtools'

<TanStackDevtools
  plugins={[
    formDevtoolsPlugin(),
    queryDevtoolsPlugin({ client: queryClient }),
  ]}
/>
```
