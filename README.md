# Places I've Kept

A personal digital travel museum for curating the objects, stories, and memories gathered from each journey. It complements a data-focused Flight Archive by presenting selected memories as public or private exhibitions.

## Included features

- Museum-style landing page and featured exhibition
- Searchable and filterable artifact collection
- New York, Thailand, and Milestones museum rooms
- Clickable artifact stories with curator notes
- Sharing flow for an entire museum, one exhibition, or selected objects
- Public, private-link, and password visibility choices
- Sensitive-data protection settings
- Visitor preview cards and social-sharing shortcuts
- Responsive desktop and mobile layouts

> The sharing controls currently demonstrate the complete user interface. Unique visitor links, passwords, user accounts, uploads, and persistent permissions require a database and authentication backend.

## Technology

- React 19
- Next.js-compatible Vinext runtime
- TypeScript
- Tailwind CSS 4
- Vite and Cloudflare Workers

## Run locally

Requirements: Node.js 22.13 or newer, npm, and a Linux-compatible shell.

```bash
npm install
npm run dev
```

Open the local address shown in the terminal.

## Production build

```bash
npm run build
npm run start
```

## Upload to GitHub

1. Create an empty GitHub repository.
2. Extract this ZIP.
3. Open a terminal inside the extracted folder.
4. Run:

```bash
git init
git add .
git commit -m "Initial Places I've Kept app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Deployment note

This is a server-capable React application, so it is best deployed through a compatible Cloudflare/Vinext environment. It is not configured as a plain static GitHub Pages site. GitHub can safely host the source repository, while the working application can remain deployed through its current hosting environment.

## Main files

- `app/page.tsx` — museum content and interactions
- `app/globals.css` — visual design and responsive styling
- `app/layout.tsx` — metadata and social preview configuration
- `public/og.png` — social-sharing preview image

## Current demo

[View Places I've Kept](https://places-ive-kept.joshreglos.chatgpt.site)
