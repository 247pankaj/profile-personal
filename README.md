# Personal Portfolio – Pankaj Yadav

## Features

- Responsive portfolio with Home, Resume, Projects, and Contact pages
- Pug templates and Sass styles, compiled with the included Node scripts
- Optional Formspree contact form integration

## Getting started

Install dependencies and build the site:

```bash
npm install
npm run build
```

The generated site is written to `dist/`. Run `npm start` to build and start a
local development server with live reload.

## Contact form setup

Create a form at [Formspree](https://formspree.io/) and build with its form ID:

```bash
FORMSPREE_ID=your-form-id npm run build
```

Set `FORMSPREE_ID` before running `npm start` as well. If it is not set, the
contact page shows a setup message instead of a form that cannot submit.

## Available scripts

| Script | Description |
| --- | --- |
| `npm run build` | Compiles templates, styles, scripts, and assets into `dist/` |
| `npm run build:pug` | Compiles Pug templates |
| `npm run build:scss` | Compiles Sass styles |
| `npm run build:assets` | Copies static assets into `dist/` |
| `npm run clean` | Removes generated output |
| `npm start` | Builds the site and starts the development server |
