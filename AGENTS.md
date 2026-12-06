# AGENTS.md

Guidance for AI coding agents working in this repo (Claude Code, Codex, Cursor, Copilot, etc.).

## Project

A Hugo theme/site (Hugo 0.158 extended) for bwlng.com, deployed through micro.blog. Styling is Tailwind CSS v4, configured in CSS (no `tailwind.config` or PostCSS config).

## Local development

```bash
hugo serve
```

- Serves at `http://localhost:1313/`. It uses the `development` environment, so no flags are needed.
- Under `hugo serve`, CSS is compiled by Hugo (`css.TailwindCSS`) from `assets/css/styles.css`. No separate watcher is needed.
- Requires Node 20+ on `PATH` (Tailwind v4) and `npm install`.

## Config

- `config.json` in the repo root is micro.blog's default config (with its `[PLACEHOLDER]` values) plus the theme's overrides: `outputs.home`, `cascade` (enables the `DEBUG` output for posts only; its media type uses a single-part `html` suffix because Hugo cannot match templates to dotted suffixes), `pagination.pagerSize`, `build.cacheBusters`, and `params.form_action_url`. Keep it that way: add only what differs from micro.blog's defaults.
- Keep the `[SCHEME]://[HOSTNAME]/` and other `[PLACEHOLDER]` values. micro.blog fills them in at deploy time. Never replace them with real values, and never delete `baseURL` to make local runs work.
- `config/development/config.json` overrides `baseURL` and the language settings for local runs. Hugo merges it over the root file and loads it automatically under `hugo serve`. The `[LANGUAGE]` placeholder is not a valid language name locally, which is why it is overridden there.
- Don't put a second copy of the config in `config/_default/`: micro.blog may not substitute placeholders in files under `config/`.

## CSS

- Source: `assets/css/styles.css`. Theme tokens (colors, fonts) live in its `@theme` block; content sources are detected automatically, plus an explicit `@source` for `content/` (which is gitignored).
- Tailwind v4 handles nesting, vendor prefixes and minification itself, so there is no PostCSS, autoprefixer, cssnano or `postcss-nesting`. Don't re-add them.
- Compiled prod CSS: `static/css/styles.css`, which is committed because prod (micro.blog) is not assumed to run Node.
- Run `npm run build` (minified) and commit the result as its own `chore: build styles` commit whenever CSS-affecting source changes. Don't commit watcher output.
- Use v4 utility names (`rounded-sm`, `shadow-sm`, `grow`, `shrink-0`, `outline-hidden`, `max-w-(--breakpoint-sm)`).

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
