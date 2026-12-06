# BWLNG Hugo Template

## Setup

Requires Hugo extended **v0.158.0** or newer.

Run `npm install` to install dev dependencies

## Local development

Start the dev server:

```bash
docker run --rm -it   -v $(pwd):/src   -p 1313:1313   hugomods/hugo:exts-0.158.0   serve
```

Compile Tailwind styles as files are changed:

```bash
node npx tailwindcss -i ./assets/css/styles.css -o ./static/css/styles.css --watch
```

## Build for production

Compile CSS:

```bash
node npx tailwindcss  -i ./assets/css/styles.css  -o ./static/css/styles.css --minify
```