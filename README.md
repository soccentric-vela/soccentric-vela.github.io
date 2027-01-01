# soccentric-vela.github.io

Source of the Vela project site, published with GitHub Pages at https://soccentric-vela.github.io/. It introduces Vela, links to the public repositories of [soccentric-vela](https://github.com/soccentric-vela), and has 10 pages for specific industries.

## Preview

The site is plain HTML, CSS and JavaScript with no build step:

```bash
git clone https://github.com/soccentric-vela/soccentric-vela.github.io.git
cd soccentric-vela.github.io
python3 -m http.server 8000
```

Open http://localhost:8000. The contact form is loaded from soccentric.com, so it needs internet access.

## Making changes

These pages are generated, together with the sites of the other SOCCENTRIC platforms, from a private repository. Direct edits here are overwritten the next time the site is generated. To report a mistake, open an issue.

## Layout

| Path | Contents |
|---|---|
| `index.html` | Main page |
| `industries/` | Industry pages |
| `404.html` | Page for unknown addresses |
| `style.css`, `contact.js` | Styling and the contact dialog |
| `assets/`, `fonts/` | Images and fonts |
| `robots.txt`, `sitemap.xml` | Search engine files |

`make build`, `make test` and `make lint` only print a notice.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
