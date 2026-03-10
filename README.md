# Personal Website — Agnello Noronha

A personal portfolio and blog built with [Astro](https://astro.build), featuring a warm editorial design inspired by [delba.dev](https://delba.dev/).

## Quick Start

```bash
npm install       # install dependencies
npm run dev       # start dev server at localhost:4321
npm run build     # build for production
npm run preview   # preview production build
```

---

## 📝 Updating Your Info

### About / Bio (Sidebar)

Edit **`src/components/Sidebar.astro`**:

- **Bio text** — Update the `<p class="bio-text">` block (~line 34):
  ```html
  <p class="bio-text">
    Hey, I'm <strong>Agnello</strong>. Your bio here...
  </p>
  ```

- **Social links** — Update the `socialLinks` array (~line 10):
  ```js
  const socialLinks = [
    { label: 'LinkedIn', href: 'https://linkedin.com/in/YOUR-HANDLE', icon: '🔗' },
    { label: 'GitHub', href: 'https://github.com/YOUR-HANDLE', icon: '💻' },
    { label: 'X', href: 'https://x.com/YOUR-HANDLE', icon: '🐦' },
  ];
  ```

- **Contact email** — Update the `mailto:` link in the CTA button (~line 39).

### Homepage Content

Edit **`src/pages/index.astro`**:

- **Hero tagline** — Update the `<p class="hero-tagline">` text (~line 10)
- **CTA button email** — Update the `mailto:` href (~line 16)
- **Projects** — Edit the `<ProjectCard>` components (~line 20–48). Each card takes:
  ```astro
  <ProjectCard
    title="Project Name"
    description="What the project does."
    href="https://github.com/..."   <!-- optional: link to project -->
    current={true}                  <!-- optional: shows "(Current)" badge -->
    tags={['React', 'Node.js']}     <!-- optional: tech tags -->
  />
  ```

### Site Title & Meta

Edit **`src/layouts/BaseLayout.astro`** (~line 13):
```html
<title>{title} | Your Name</title>
```

---

## 📰 Adding a New Blog Post

1. Create a new `.md` file in **`src/content/blog/`**:

   ```
   src/content/blog/my-new-post.md
   ```

2. Add frontmatter at the top of the file:

   ```markdown
   ---
   title: "Your Post Title"
   description: "A short summary for the listing page"
   pubDate: "2026-03-01"
   tags: ["Tag1", "Tag2"]
   draft: false
   ---
   
   Your content here. Supports all standard Markdown:
   **bold**, *italic*, [links](https://...), code blocks, etc.
   ```

3. The filename becomes the URL slug:
   - `my-new-post.md` → `/blog/my-new-post`
   - `learning-rust.md` → `/blog/learning-rust`

4. Set `draft: true` to hide a post while you're still writing it.

The dev server auto-reloads — no restart needed.

---

## 🖼️ Adding Images

### Profile Avatar

Replace the avatar file in `public/`:

- **SVG**: Replace `public/avatar.svg` directly
- **JPG/PNG**: Add your image to `public/` (e.g., `public/avatar.jpg`), then update the `<img>` src in `src/components/Sidebar.astro` (~line 27):
  ```html
  <img src="/avatar.jpg" alt="Your Name" ... />
  ```

### Images in Blog Posts

1. Place images in `public/images/` (create the folder if needed)
2. Reference them in Markdown:
   ```markdown
   ![Description of image](/images/my-photo.jpg)
   ```

### General Static Assets

Any file placed in `public/` is served at the root URL:
- `public/resume.pdf` → `yoursite.com/resume.pdf`
- `public/images/hero.jpg` → `yoursite.com/images/hero.jpg`

---

## 🎨 Customizing the Design

All design tokens are in **`src/styles/global.css`**. Key variables:

```css
:root {
  --bg:          #fcfaf8;   /* page background */
  --text:        #1c1917;   /* main text color */
  --accent:      #4f46e5;   /* link/accent color */
  --font-serif:  'Newsreader', Georgia, serif;    /* headings */
  --font-sans:   'Inter', system-ui, sans-serif;  /* body */
}
```

---

## 📁 Project Structure

```
src/
├── components/
│   ├── Nav.astro           # top navigation bar
│   ├── Sidebar.astro       # "About me" sidebar
│   ├── ProjectCard.astro   # project list item
│   └── BlogCard.astro      # blog listing card
├── content/
│   └── blog/               # ← drop .md files here for blog posts
├── layouts/
│   ├── BaseLayout.astro    # root HTML shell
│   ├── TwoColumnLayout.astro
│   └── BlogPostLayout.astro
├── pages/
│   ├── index.astro         # homepage
│   └── blog/
│       ├── index.astro     # blog listing
│       └── [slug].astro    # individual posts
├── styles/
│   └── global.css          # design system
└── content.config.ts       # blog collection schema
public/
├── avatar.svg              # profile image
└── favicon.svg             # browser tab icon
```
