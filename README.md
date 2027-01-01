# Personal Portfolio | Vanilla JavaScript Edition

An earlier static portfolio implementation, using HTML, CSS and JavaScript to present projects, experience, certificates and contact information without a frontend framework.

## Features

- Multiple pages for home, about, certificates and contact.
- Dynamic recent GitHub repositories and Google Sheets-based content.
- Dark/light theme saved in browser localStorage, certificate image modal, preloader and animated visual elements.
- Contact form submission to a configured external endpoint.

## Run

```bash
python -m http.server 8000
```

Open http://localhost:8000. The web pages use [style.css](style.css) and [script.js](script.js), with media in [media](media/). Replace external endpoints and data-source configuration with your own if reusing the site. API calls require network access, and contact form delivery depends on the configured provider. Restrict browser-facing keys; do not expose secrets.

The more recent Angular implementation is [Personal-Portfolio](https://github.com/itz-youssef/Personal-Portfolio).
