# BWLNG Hugo Template

## Setup

Requires Hugo extended **v0.158.0** or newer and Node.js **20 or newer** (Tailwind CSS v4).

Run `npm install` to install dev dependencies.

## Local development

```bash
hugo serve
```

Hugo compiles Tailwind itself (`css.TailwindCSS`) and rebuilds when layouts, content or `assets/css/` change. No separate watcher is needed. Hugo must be able to find Node 20+ on your `PATH`.

## Build for production

Compile and minify the CSS that production uses, then commit `static/css/styles.css`:

```bash
npm run build
```
