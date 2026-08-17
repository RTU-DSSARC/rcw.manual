# The RCW Desk

**RTU Research & Creative Works Manual (March 2026)**

A single-page, self-contained HTML reference — "The RCW Desk" — presenting the
Rizal Technological University Research & Creative Works Manual. Everything
(styles and layout) is inlined in `index.html`, so it runs in any modern browser
with no build step and no dependencies.

## View it

- **Locally:** open `index.html` in your browser, or serve the folder:
  ```bash
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```
- **Live (GitHub Pages):** once Pages is enabled, the site publishes at
  `https://<your-username>.github.io/rcw-desk/`.

## Deploying to GitHub Pages

This repo includes a workflow at `.github/workflows/deploy.yml` that publishes
the site automatically on every push to `main`.

To turn it on: in the repository, go to **Settings → Pages → Build and
deployment → Source** and select **GitHub Actions**. The next push (or a manual
run from the **Actions** tab) will deploy the page.

## Structure

```
rcw-desk/
├── index.html                  # the entire manual (self-contained)
├── README.md
├── LICENSE
├── .gitignore
└── .github/workflows/deploy.yml  # GitHub Pages deployment
```

## Editing

`index.html` is the only content file. Open it in any editor to change the
manual; the CSS lives in the `<style>` block at the top of the same file.
