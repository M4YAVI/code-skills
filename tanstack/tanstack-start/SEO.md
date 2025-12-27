# SEO & Head Management

## Head Configuration

### Route-Level Head

```tsx
export const Route = createFileRoute('/about')({
  head: () => ({
    meta: [
      { title: 'About Us | My App' },
      { name: 'description', content: 'Learn about our company.' },
    ],
  }),
})
```

### Dynamic Head from Loader

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async ({ params }) => {
    const post = await getPost({ data: { id: params.postId } })
    return { post }
  },
  head: ({ loaderData }) => ({
    meta: [
      { title: `${loaderData.post.title} | Blog` },
      { name: 'description', content: loaderData.post.excerpt },
      { property: 'og:title', content: loaderData.post.title },
      { property: 'og:image', content: loaderData.post.coverImage },
    ],
  }),
})
```

### Root Route (Global Defaults)

```tsx
// src/routes/__root.tsx
import appCss from '../styles/app.css?url'

export const Route = createRootRoute({
  head: () => ({
    meta: [
      { charSet: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { title: 'My App' },
      { property: 'og:site_name', content: 'My App' },
    ],
    links: [
      { rel: 'stylesheet', href: appCss },
      { rel: 'icon', href: '/favicon.ico' },
    ],
  }),
  component: RootComponent,
})

function RootComponent() {
  return (
    <html lang="en">
      <head><HeadContent /></head>
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  )
}
```

---

## Essential Meta Tags

```tsx
head: () => ({
  meta: [
    { charSet: 'utf-8' },
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { title: 'Page Title | Site' },
    { name: 'description', content: 'Page description (150-160 chars)' },
    { name: 'robots', content: 'index, follow' },
  ],
})
```

---

## Open Graph (Facebook/LinkedIn)

```tsx
head: ({ loaderData }) => ({
  meta: [
    { property: 'og:type', content: 'article' },
    { property: 'og:title', content: loaderData.title },
    { property: 'og:description', content: loaderData.description },
    { property: 'og:image', content: loaderData.image },
    { property: 'og:url', content: `https://site.com/${loaderData.slug}` },
    { property: 'og:image:width', content: '1200' },
    { property: 'og:image:height', content: '630' },
  ],
})
```

---

## Twitter Cards

```tsx
head: () => ({
  meta: [
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:site', content: '@yoursite' },
    { name: 'twitter:title', content: 'Page Title' },
    { name: 'twitter:description', content: 'Description' },
    { name: 'twitter:image', content: 'https://site.com/image.jpg' },
  ],
})
```

---

## Structured Data (JSON-LD)

```tsx
head: ({ loaderData }) => ({
  scripts: [
    {
      type: 'application/ld+json',
      children: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'Article',
        headline: loaderData.title,
        image: loaderData.image,
        datePublished: loaderData.publishedAt,
        author: { '@type': 'Person', name: loaderData.author },
      }),
    },
  ],
})
```

---

## Link Tags

```tsx
head: () => ({
  links: [
    // Stylesheet
    { rel: 'stylesheet', href: appCss },
    // Favicon
    { rel: 'icon', href: '/favicon.ico' },
    { rel: 'apple-touch-icon', href: '/apple-touch-icon.png' },
    // Canonical
    { rel: 'canonical', href: 'https://site.com/page' },
    // Preconnect
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
  ],
})
```

---

## robots.txt Server Route

```tsx
// routes/robots[.]txt.tsx
export const Route = createFileRoute('/robots.txt')({
  server: {
    handlers: {
      GET: async () => {
        return new Response(`User-agent: *\nAllow: /\nSitemap: https://site.com/sitemap.xml`, {
          headers: { 'Content-Type': 'text/plain' },
        })
      },
    },
  },
})
```

---

## Dynamic Sitemap

```tsx
// routes/sitemap[.]xml.tsx
export const Route = createFileRoute('/sitemap.xml')({
  server: {
    handlers: {
      GET: async () => {
        const posts = await getAllPosts()
        const urls = posts.map(p => 
          `<url><loc>https://site.com/posts/${p.slug}</loc></url>`
        ).join('')
        
        return new Response(
          `<?xml version="1.0"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">${urls}</urlset>`,
          { headers: { 'Content-Type': 'application/xml' } }
        )
      },
    },
  },
})
```

---

## No-Index for Private Pages

```tsx
// Login, admin, account pages
head: () => ({
  meta: [{ name: 'robots', content: 'noindex, nofollow' }],
})
```

---

## Best Practices

| Element | Best Practice |
|---------|---------------|
| **Title** | 50-60 chars, include brand |
| **Description** | 150-160 chars, compelling |
| **OG Image** | 1200x630 pixels |
| **Canonical** | Always set to prevent duplicates |
| **Structured Data** | Use for articles, products, events |
