# satwikwats.github.io

Source of my personal website, **https://satwikwats.github.io**.
GitHub Pages builds the site with Jekyll automatically every time `master` is pushed
(progress and errors: the **Actions** tab of this repository).

## Where things are

| To change ... | edit this file |
|---|---|
| publications (home page, Publications page, CV) | `_data/publications.yml` |
| talks and posters | `_data/talks.yml` |
| teaching and teaching-related work (Teaching page and CV) | `_data/teaching.yml` |
| CV PDF ("download CV as PDF" on the CV page) | `files/Satwik_Wats_CV.pdf` — recompile `Satwik_Wats_CV.tex` and replace it |
| CV: education, research, teaching, awards, projects, skills | `_data/cv.yml` |
| text of the home page | `_pages/about.md` |
| research page | `_pages/research.md` |
| notes (one Markdown file per note; equations with `$$ ... $$`) | `_notes/` |
| menu at the top | `_data/navigation.yml` |
| name, email, photo, short bio, ORCID and Google Scholar links | `_config.yml` (the `author:` block) |
| tab icon | `favicon.svg`, `images/favicon-32.png`, `images/apple-touch-icon.png` |
| photo | `images/satwik.jpg` |
| colours and fonts | `assets/css/notebook.css` (colours are the five values at the top) |
| layout of every page (header, footer) | `_layouts/notebook.html` |

The `.yml` files are plain lists; copy an existing entry and change the text.
Course pages from Ashoka are in `_teaching/`; they are listed at `/courses/`, linked from the Teaching page.

## Updating the site

```
git add -A
git commit -m "what changed"
git push
```

## Previewing on my own computer (optional)

Needs Ruby. Once: `bundle install`. Then `bundle exec jekyll serve` and open http://localhost:4000.

## Notes

- `_template_archive/` holds the example pages from the original template; it is not built into the site.
- `*.tex` files are ignored by git on purpose (the CV source has private details in comments).
- Started from the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template
  (MIT license, see `LICENSE`); the current look and pages are my own.
