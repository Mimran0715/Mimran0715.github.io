# Maleeha Imran: portfolio and blog

A plain Jekyll site deployed to GitHub Pages with GitHub Actions (`.github/workflows/jekyll.yml`).

## Editing

- **Projects:** `_data/projects.yml` (name, url, description)
- **Skills:** `_data/skills.yml` (group, items)
- **Profile links (LinkedIn, GitHub, resume):** `links:` in `_config.yml`
- **Resume:** add the PDF at `assets/resume.pdf`
- **Posts:** add Markdown files to `_posts/` named `YYYY-MM-DD-title.md` with `layout: post` and `title` front matter
- **Styles:** `styles.scss` (the only stylesheet)

## Local development

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open <http://localhost:4000>.
