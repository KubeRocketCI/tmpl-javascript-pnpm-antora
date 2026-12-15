# tmpl-javascript-pnpm-antora

KubeRocketCI template for a documentation site built with [Antora](https://antora.org) and served by nginx.

The playbook `docs-site/antora-playbook.yml` builds the public Antora demo components, so the template works out of the box. Replace the content sources with your own repositories.

## Stack

| Component       | Version                                            |
| --------------- | -------------------------------------------------- |
| Node.js (build) | 24 LTS                                             |
| Antora          | 3.2                                                |
| Package manager | pnpm                                               |
| Runtime image   | `nginxinc/nginx-unprivileged:1.31-alpine3.23-slim` |

## Build

```bash
pnpm install --frozen-lockfile
pnpm run build    # writes the site to docs-site/build/site/
```

The build downloads the content sources and the UI bundle named in the playbook, so it needs network access.

## Docker

The Dockerfile copies the built site, so build it first. nginx listens on port 8080.

```bash
pnpm run build
docker build -t tmpl-javascript-pnpm-antora .
docker run --rm -p 8080:8080 tmpl-javascript-pnpm-antora
```

## Configure

Edit `docs-site/antora-playbook.yml`: `site.title`, `site.url`, `content.sources` and `ui.bundle`.

## License

Apache License 2.0, see [LICENSE](LICENSE).
