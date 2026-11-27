# seminarica.de

Jekyll site for seminarica – Holger Klemm (Ausbildung · Beratung · Coaching).

## Structure

- `index.html` – the single page template
- `seminarica.css` – styles (processed by Jekyll so Liquid paths work)
- `_data/content.yml` – all page texts; service texts are written in Markdown
- `_config.yml` – site name, contact details

## Local preview

```sh
jekyll serve
```

Then open http://localhost:4000. The generated `_site/` folder is not tracked in git.

## TODO

- colorful headers
- coffe thingys less
- image bigger, remove right, top more seeable
- textid korda
- Referenzen: add list of clients after "bei:"
- Intro: replace placeholder "Hier ist Platz für Werdegang …"
- Logo: replace the favicon used as logo with a sharper PNG/SVG
