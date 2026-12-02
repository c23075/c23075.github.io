# c23075.github.io

A personal site: projects, articles and resume. Plain Jekyll with no theme, built by
GitHub Pages on every push to `main`. No build step or Actions workflow to maintain.

## Where things are

| To change | Edit |
|---|---|
| Name, tagline, email, links | `_config.yml` |
| Home page intro | `index.md` |
| Projects | `_data/projects.yml` (`featured: true` also shows it on the home page) |
| Articles | add `_posts/YYYY-MM-DD-title.md` (see the sample post) |
| Resume | `resume.md`, then set `show_resume: true` in `_config.yml` (hidden until then); optionally add `assets/resume.pdf` and set `resume_pdf: true` |
| Diagrams in articles | SVGs in `_includes/diagrams/`, placed with `{% include diagrams/<name>.svg %}` |
| Article PDFs | `assets/papers/`; link one from a post with `pdf:` in its front matter |
| Look | `assets/style.css` |

## Publish

1. Make the repository public (Settings → General → Danger Zone → Change visibility).
   GitHub Pages serves private repositories only on paid plans.
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch `main`,
   folder `/ (root)`.
3. The site appears at https://c23075.github.io within a minute or two of each push.

## Preview locally

```bash
bundle install
bundle exec jekyll serve      # http://127.0.0.1:4000, rebuilds on save
```
