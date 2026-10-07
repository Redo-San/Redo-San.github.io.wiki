# Deployment

How `redo-san.github.io` is built, published, and kept discoverable.

---

## GitHub Pages

- Static site published by GitHub Pages directly from the `main` branch of this repository — **no build step**.
- The main application is *not* built here: it is published by its own Pages workflow from [RedoSan-Authenticity](https://github.com/Redo-San/RedoSan-Authenticity) to `https://redo-san.github.io/RedoSan-Authenticity/`.
- Because this repo owns the host root (`{user}.github.io`), Pages serves it at `/` automatically.

### `.nojekyll` (required)

GitHub Pages runs Jekyll by default, which **silently drops dot-folders** — including `/.well-known/`. The `.nojekyll` file disables that processing so `/.well-known/security.txt` stays reachable. Removing it would break RFC 9116 discovery.

---

## 404 mapping

`404.html` is served by GitHub Pages for every unmatched path at the host root. It maps unknown paths onto `/RedoSan-Authenticity/<path>` so links like:

```text
https://redo-san.github.io/watermark
```

land on:

```text
https://redo-san.github.io/RedoSan-Authenticity/watermark
```

The page is `noindex` — it exists for navigation, not for crawling.

---

## SEO and discovery chain

| Layer | File | Behavior |
| ----- | ---- | -------- |
| Crawlers | `robots.txt` | Declared at host root (the only place crawlers fetch it), points at the absolute project sitemap |
| Sitemaps | `sitemap.xml` → `root-pages.xml` + project sitemap | Host-root **index** so `/sitemap.xml` resolves to a parseable file instead of a 404 |
| AI crawlers | `llms.txt` | Tool catalog with canonical URLs |
| Humans | `humans.txt` | Classic credits file |
| Landing page | `index.html` | Canonical URL, OG image + Twitter card, JSON-LD, Google site verification |

The main app adds its own SEO layer (canonical URLs, followable MPA links, project sitemap) — documented in the [main wiki](https://github.com/Redo-San/RedoSan-Authenticity/wiki).

---

## Security posture

- **Security contact**: `.well-known/security.txt` per RFC 9116 (kept servable by `.nojekyll`)
- **Page hardening**: CSP and Referrer-Policy metas in `index.html`
- **CI**: CodeQL workflow (`.github/workflows/codeql.yml`) + Dependabot (`.github/dependabot.yml`)
- **Disclosure**: vulnerabilities are handled through the main project's [security policy](https://github.com/Redo-San/RedoSan-Authenticity/security/policy)

---

## License

Code here follows the project's GPL-2.0 licensing — see [LICENSE](https://github.com/Redo-San/RedoSan-Authenticity/blob/main/LICENSE) in the main repository.

---

## Related

- [[Home]]
- [[Site Files]]
- [Live site](https://redo-san.github.io/)
- [Main application](https://redo-san.github.io/RedoSan-Authenticity/)
