# UB AIS Clinic website

A small Jekyll site, built to be hosted on GitHub Pages.

## Editing

| What | Where |
|---|---|
| Faculty / people | `_data/people.yml` (photos go in `assets/img/`) |
| Page text | `index.md`, `services.md`, `projects.md`, `students.md` |
| Interest form | `interested.html` |
| Menu | `_data/nav.yml` |
| Site title, contact info, form endpoint | `_config.yml` |
| Look and feel | `assets/css/site.css` |

## Turning on the interest form

GitHub Pages only serves static files, so form submissions go to an outside service.
1. Create a free form at https://formspree.io (sign up with the address that should receive submissions).
2. Paste its endpoint (`https://formspree.io/f/xxxxxxx`) into `form_endpoint` in `_config.yml`.

Until then, the form page shows an email fallback and the Submit button is disabled.
(Another option: replace the form with an embedded Google Form or UB Qualtrics survey.)

## Previewing locally

    bundle install
    bundle exec jekyll serve      # http://localhost:4000

## Publishing on GitHub Pages

1. Push this folder to a GitHub repo.
2. Repo **Settings → Pages → Build and deployment**: Source = "Deploy from a branch", branch = `main`, folder = `/ (root)`.
3. If the site lives at `https://<user>.github.io/<repo>/`, set `baseurl: "/<repo>"` in `_config.yml`.
