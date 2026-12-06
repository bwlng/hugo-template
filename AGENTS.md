# AGENTS.md

Guidance for AI coding agents working in this repo (Claude Code, Codex, Cursor, Copilot, etc.).

## Project

A Hugo theme/site (Hugo 0.158 extended) for bwlng.com, deployed through micro.blog. Styling is Tailwind CSS 3 compiled with PostCSS.

## Local development

```bash
hugo serve
```

- Serves at `http://localhost:1313/`. It uses the `development` environment, so no flags are needed.
- Under `hugo serve`, CSS is compiled by Hugo (`css.PostCSS`) from `assets/css/styles.css`. No separate watcher is needed.
- Requires Node and `npm install`.

## Config

- Config lives in `config/_default/config.json`, with `config/development/config.json` overriding `baseURL` for local runs.
- Keep the `[SCHEME]://[HOSTNAME]/` and other `[PLACEHOLDER]` values in `config/_default/config.json`. They are filled in by micro.blog at deploy time. Never replace them with real values, and never delete `baseURL` to make local runs work.
- Whether micro.blog accepts the `config/` directory layout is untested. Don't assume prod behaviour; flag it when touching config structure.

## CSS

- Source: `assets/css/styles.css`. Compiled prod CSS: `static/css/styles.css`, which is committed because prod is not assumed to run Node/PostCSS.
- Run `npm run build` (minified) and commit the result as its own `chore: build styles` commit whenever CSS-affecting source changes. Don't commit watcher output.

## Images

Post content uses relative `uploads/...` paths. The image partials rewrite them to `https://cdn.uploads.micro.blog/50/...`. Keep that rewrite in any new image partial.

## Commits

- Use semantic (conventional) commit prefixes: `feat:`, `fix:`, `chore:`, `content:`, `refactor:`, `test:`.
- Lowercase, imperative subject, no trailing period.
- One logical change per commit. Split unrelated work (config, templates, built CSS) into separate commits.
- Don't commit build output or local files: `public/`, `resources/`, `.hugo_build.lock`, `.vscode/`, `node_modules/`.
- Commit only when asked. Don't push unless asked.
- Attribute AI-assisted commits with a `Co-Authored-By:` trailer.

## Working style

- Verify claims before stating them; say when something is an inference or untested.
- Confirm before anything outward-facing or hard to reverse (pushing, deploying, deleting).
- Don't edit unrelated files. Mention stray modifications (for example, watcher-generated CSS) instead of committing them.
