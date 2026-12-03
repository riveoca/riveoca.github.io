# Iker Rivera · Portfolio

[Español](README.md) · **English**

Personal portfolio of Iker Santiago Rivera Ocampo, Mechatronics Engineering student and software developer.

**🌐 [riveoca.github.io](https://riveoca.github.io)**

![Portfolio home page: the "How I work" loop shows the projects for each step](img/demo-en.gif)

## What it includes

- Home section with general details and CV download.
- About me, projects, experience, education, skills and contact.
- Spanish and English versions (ES/EN button or the `?lang=en` link).
- Light and dark mode, and animations that turn off when the system asks for reduced motion.
- Responsive layout for mobile.

## How it is built

- HTML, CSS and JavaScript with no frameworks or build step.
- Hosted on GitHub Pages.
- **Projects:** generated from `config.js`, with language and last update filled in from the GitHub API.
- **CV:** the download button takes the PDF from a Google Docs document (`CV_URL` in `config.js`), so it updates without changing the repository.
- **Language:** English texts live in `i18n.js`, and each project's in the `*_en` fields of `config.js`.
- **Visits:** counter powered by GoatCounter.

## Run locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

### In GitHub Codespaces

Open it in the browser with nothing to install; the site is served on port 8000:

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/riveoca/riveoca.github.io?quickstart=1)

## License

The code is under the [MIT](LICENSE) license. The photo and CV are personal and are not covered by the license.
