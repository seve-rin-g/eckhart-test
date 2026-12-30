# eckhart-test

A static site built with [Hugo](https://gohugo.io/). No theme or other
dependencies are required.

## Development

Install Hugo, then run:

```sh
hugo server -D
```

Open the address printed by Hugo to preview the site. Add Markdown pages under
`content/`; `-D` includes draft pages in the preview.

## Build

```sh
hugo
```

The generated site is written to `public/`. Deploy that directory to any
static web host. For a site hosted at a subpath, build with its full URL:

```sh
hugo --baseURL https://example.com/subpath/
```