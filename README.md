# bostonwritingtutor.com

Static site for college essay, SAT Reading & Writing and history tutoring. Plain HTML, no build step, served by GitHub Pages from the root of `main`.

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `404.html` | Not-found page (GitHub Pages serves it automatically) |
| `style.css`, `ciaran.jpg` | Styles and photo (copied from `marginalia-english/sites/shared/`) |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Serve files as-is, skip Jekyll |
| `robots.txt`, `sitemap.xml` | For search engines |

Copied on 2026-12-02 from `marginalia-english/sites/tutoring/`, which was served by a Cloudflare Worker. Edits made here are not synced back there.

## Preview locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## DNS (Porkbun)

| Type | Host | Answer |
| --- | --- | --- |
| A | (blank) | 185.199.108.153 |
| A | (blank) | 185.199.109.153 |
| A | (blank) | 185.199.110.153 |
| A | (blank) | 185.199.111.153 |
| CNAME | www | ciaran-conners.github.io |

Remove Porkbun's default ALIAS/CNAME/URL-forward records for the domain and `www` first.
