# seminarica.de

Jekyll site for seminarica – Holger Klemm (Supervision · Beratung · Coaching).

## Structure

- `index.html` – the single page template
- `impressum.html` – the impressum as required by German law
- `datenschutz.html` – data protection declaration as also required by German law
- `seminarica.css` – styles (processed by Jekyll so Liquid paths work)
- `_data/content.yml` – all page texts; service texts are written in Markdown
- `_config.yml` – site name, contact details

## Local preview

```sh
jekyll serve
```

Then open http://localhost:4000. The generated `_site/` folder is not tracked in git.

