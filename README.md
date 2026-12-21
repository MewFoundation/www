# MewOS Website

The official website of **MewOS**, an independent, source-based Linux distribution by
[MewFoundation](https://github.com/MewFoundation). This site also serves as a living
example of [Zynk](https://github.com/MewFoundation/zynk-framework), the web framework
it is built with: routing, middleware, server-rendered templates and static assets in
one static Zig binary.

## Stack

- [Zig](https://ziglang.org) **0.17.1** — no C toolchain, no libc
- [Zynk](https://github.com/MewFoundation/zynk-framework) — web framework, fetched as
  a build dependency
- Server-rendered HTML through Zynk's template engine (`views/`), plain CSS/JS in
  `public/`

## Layout

```
build.zig            build script: fetches zynk, compiles src/main.zig
build.zig.zon        package manifest (pins the zynk dependency)
src/main.zig         routes, handlers and startup
src/root.zig         library root (unused by the site, kept by zig init)
views/               HTML templates rendered by Zynk's template engine
  partials/          shared header, footer and head fragments
public/              static assets served by dedicated routes
  style.css          the whole stylesheet
  app.js             progressive enhancement
  favicon.svg        favicon
  og.jpg             social preview image
  robots.txt         crawler rules
```

## Build and run

You need Zig 0.17.1. From this folder:

```sh
zig build            # fetches zynk and compiles the site
zig build run        # build and serve on http://localhost:3000
```

The binary is `zig-out/bin/my-site` and can be run directly. It serves `views/` and
`public/` relative to the directory it is launched from, so all of these work:

```sh
cd www && ./zig-out/bin/my-site     # from the project root
cd www/src && ../zig-out/bin/my-site
cd .. && www/zig-out/bin/my-site    # one level up
```

Pass `--port=8080` or set `PORT=8080` to change the port (default 3000).

## Routes

| Path | What it is |
| --- | --- |
| `/` | Home page |
| `/docs` | Documentation page |
| `/about` | About page |
| `/blog` | Blog index |
| `/hello/:name` | Template demo with a path parameter |
| `/style.css`, `/app.js`, `/favicon.svg`, `/og.jpg`, `/robots.txt` | Static assets |
| `/sitemap.xml` | Sitemap generated from the named routes |
| `/health` | JSON health check (`{"status":"ok"}`) |
| `/metrics` | Prometheus text metrics |
| `/api/json` | JSON demo |
| `/api/users/:id` | JSON demo with a path parameter |
| `/api/v1/status` | JSON service status (uptime, request counts) |
| `/api/v1/echo/:msg` | JSON echo |

Pages are served with `cache-control: no-cache` so template edits show up on reload;
assets are cached for 5 minutes (favicon and OG image for a day).

## Editing content

All copy lives in `views/*.html`. Templates support `{% if %}`, `{% for %}`,
`{% include %}`, `{% block %}` and HTML escaping; shared chrome is in
`views/partials/`. After editing a template, just reload the page: the server reads
templates from disk on every request.

## Deploying

`zig build -Doptimize=ReleaseFast` produces a static binary with no runtime
dependencies. Copy `zig-out/bin/my-site` plus `views/` and `public/` to the server
and run it behind a reverse proxy (or directly, it listens on `0.0.0.0`):

```sh
zig build -Doptimize=ReleaseFast
rsync -a zig-out/bin/my-site views/ public/ server:/srv/www/
ssh server 'cd /srv/www && PORT=80 ./my-site'
```

## License

MIT — see [LICENSE](LICENSE).
