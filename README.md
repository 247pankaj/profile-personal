# Pankaj Yadav — Portfolio

Personal portfolio for Pankaj Yadav, AI and full-stack software engineer. Profile details are based on the supplied CV and LinkedIn profile.

## Local development

```bash
npm ci
npm start
```

The production files are generated in `dist/`:

```bash
npm run build
```

## Contact form

The contact form uses Formspree. Set `FORMSPREE_ID` in the environment or configure the same repository secret for the GitHub Pages workflow. If no ID is available, the contact page offers a direct email link instead of a non-working form.

## Deployment

GitHub Pages serves the static site from the repository root on `main`. The Pug and Sass source remains in `src/`; after changing it, run `npm run build` and copy the generated HTML, CSS, JavaScript, and assets from `dist/` to the repository root before publishing.
