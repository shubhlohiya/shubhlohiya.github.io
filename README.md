# shubhlohiya.github.io

Personal website: one page built by GitHub Pages' built-in Jekyll. No theme, no plugins, no build step to maintain.

## Edit content

All content lives in `_data/`, one YAML file per section, newest entry first:

| File | Section |
|---|---|
| `_data/profile.yml` | Name, photo, intro paragraph, links row |
| `_data/news.yml` | News |
| `_data/experience.yml` | Experience (the `description` shows on hover) |
| `_data/publications.yml` | Publications (your name, set as `me` in `_config.yml`, is bolded) |
| `_data/patents.yml` | Patents |
| `_data/teaching.yml` | Teaching & Mentorship |
| `_data/awards.yml` | Awards |

Markdown links (`[text](url)`) work in intro, news, description, detail and award text. The page layout is `index.html`; styles are in `assets/css/main.css`. Images go in `assets/img/` (`logos/` for experience, `papers/` for publication thumbnails).

## Preview locally

```sh
docker run --rm -p 4000:4000 -v "$PWD":/site -w /site ruby:3.3-slim \
  sh -c 'gem install -N jekyll -v 3.10.0 kramdown-parser-gfm webrick csv bigdecimal base64 logger && jekyll serve -H 0.0.0.0'
```

Then open http://localhost:4000. Pushing to `master` publishes the site.
