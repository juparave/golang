# Go Dev Notes

Personal Go development notes and reference guides, published at
**https://juparave.github.io/golang/** (Jekyll + [Just the Docs](https://just-the-docs.com/)).

## Layout

| Path | Contents |
| :--- | :--- |
| `docs/` | The GitHub Pages site (source: `main` branch, `/docs` folder) |
| `docs/basics`, `web`, `databases`, `email`, `libraries`, `tooling` | Topic sections; each has an `index.md` |
| `docs/notebooks` | Jupyter notebooks (gophernotes kernel) |
| `utils/` | Small Go packages referenced by the notes |

## Adding a page

Create a Markdown file in a section folder with front matter:

```yaml
---
title: "My Topic"
parent: "Web Services"   # the section's title
nav_order: 4
---
```

Wrap pages that contain Go template syntax (`{{ .Field }}`) in
`{% raw %}` … `{% endraw %}` so Liquid leaves them alone.

## Preview locally

```bash
cd docs
bundle install
bundle exec jekyll serve   # http://localhost:4000/golang/
```
