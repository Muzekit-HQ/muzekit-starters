# Muzekit Starters

Starter apps for [Muzekit](https://muzekit.com), the white-label image and video editor you embed in your product. Pick your stack, copy its starter, add your Test key and run it: your users design from your templates inside your app and download PNG, PDF or MP4.

**[Try the live demo](https://muzekit.com/demo?utm_source=github&utm_medium=starter&utm_campaign=muzekit-starters)**

## Starters

| Starter | Built with | Folder |
|---|---|---|
| [React Image Editor](https://github.com/Muzekit-HQ/muzekit-react-image-editor) | React, Vite and Express | [`react/`](react) |
| [JavaScript Image Editor](https://github.com/Muzekit-HQ/muzekit-javascript-image-editor) | Plain HTML, one script tag and Express | [`javascript/`](javascript) |
| [Angular Image Editor](https://github.com/Muzekit-HQ/muzekit-angular-image-editor) | Angular 22 (standalone, signals) and Express | [`angular/`](angular) |
| [Next.js Image Editor](https://github.com/Muzekit-HQ/muzekit-nextjs-image-editor) | Next.js App Router: a Route Handler and a Client Component | [`nextjs/`](nextjs) |
| [React Video Editor](https://github.com/Muzekit-HQ/muzekit-react-video-editor) | React, Vite and Express, with MP4, WEBM and GIF downloads | [`react-video-editor/`](react-video-editor) |

Each folder is its own repo (a git submodule), with a README, an `AGENTS.md` for coding agents, a smoke test and deploy buttons for Vercel and Render.

### Use cases

| Starter | What it shows | Folder |
|---|---|---|
| [Reseller Marketing Toolkit](https://github.com/Muzekit-HQ/muzekit-reseller-marketing-toolkit) | Your team makes templates; resellers fill them in with your products and their own logo, then download. React, Vite and Express | [`reseller-marketing-toolkit/`](reseller-marketing-toolkit) |

Each has a step-by-step recipe in its `AGENTS.md` for adding the same thing to an app you already have.

## Get one

```bash
npx degit Muzekit-HQ/muzekit-react-image-editor my-editor
```

Or all of them:

```bash
git clone --recurse-submodules https://github.com/Muzekit-HQ/muzekit-starters
```

## How every starter works

1. Your server opens a session: `POST /v1/sessions` with your secret key and your signed-in user's id. Muzekit answers a short-lived `client_secret`.
2. Your page loads the SDK and calls `Muzekit.mount()` with that secret. The editor opens for that user, with your templates, brand and look.

The secret key never reaches the browser. Test keys (`mk_test_…`) are free on localhost; a deployed app needs a Live key and its domain under **Live domains** (dashboard, **Custom Domains**). See [sessions](https://muzekit.com/docs/sessions) and the [browser SDK](https://muzekit.com/docs/embed-sdk).

## Other stacks

No starter for your stack yet? Each of these docs guides has the same two files for it:

- [Next.js (Pages Router)](https://muzekit.com/docs/examples/nextjs-pages-router)
- [React Router and Remix](https://muzekit.com/docs/examples/react-router)
- [Vue](https://muzekit.com/docs/examples/vue)
- [Nuxt](https://muzekit.com/docs/examples/nuxt)
- [SvelteKit](https://muzekit.com/docs/examples/sveltekit)
- [Astro](https://muzekit.com/docs/examples/astro)
- [Ruby on Rails](https://muzekit.com/docs/examples/rails)
- [Laravel](https://muzekit.com/docs/examples/laravel)
- [PHP](https://muzekit.com/docs/examples/php)
- [Django](https://muzekit.com/docs/examples/django)
- [Flask](https://muzekit.com/docs/examples/flask)
- [FastAPI](https://muzekit.com/docs/examples/fastapi)
- [Go](https://muzekit.com/docs/examples/go)

With the [Muzekit MCP server](https://muzekit.com/docs/mcp) connected, Claude Code, Cursor or Codex reads your repo and writes them for your stack.

## License

MIT. The starter code is yours to copy and change. The editor itself runs on [Muzekit](https://muzekit.com) and needs a Muzekit account.
