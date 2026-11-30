# Aethronix Innovations — Static Website

A responsive, modern business website built with plain HTML, CSS and JavaScript. It is ready for GitHub Pages and does not require a backend, build tools or paid hosting.

## Preview locally

Open `index.html` in a browser. For the best local development experience, use the VS Code Live Server extension.

## Publish with GitHub Pages

1. Create a GitHub repository named `aethronix-innovations` (or use an existing repository).
2. Upload **all files and folders** in this project. `index.html` must be in the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait a minute or two. GitHub will show your published website URL in the Pages section.

Your default URL will look like:
`https://YOUR-USERNAME.github.io/aethronix-innovations/`

For a user/organization site repository named `YOUR-USERNAME.github.io`, the URL is:
`https://YOUR-USERNAME.github.io/`

## Before publishing

- Confirm the contact email in `index.html` (`hello@aethronix.com`) is the address you want visitors to use.
- Update the page title, description, services and company copy to match your actual offering.
- If using a custom domain, configure it under **Settings → Pages → Custom domain** and add the DNS records required by GitHub.

## Project structure

```text
aethronix-innovations/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    └── images/
        ├── favicon.svg
        └── mark.svg
```

## Notes

- No framework, package installation or build command is needed.
- Google Fonts are loaded from Google Fonts; system fallbacks are included.
- The contact button opens the visitor's email app using a `mailto:` link.
