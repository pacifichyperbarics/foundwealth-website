# Foundwealth Website

Static public website for Foundwealth, a browser-only asset discovery estimator that points visitors to official unclaimed-property and benefits resources.

## Project Structure

- `index.html` - self-contained website with inline HTML, CSS, and JavaScript.
- `.gitignore` - excludes operating system files, dependency folders, logs, and common build output.

## Local Preview

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

This project is designed for GitHub Pages. The production site is served from the repository root on the `main` branch.
