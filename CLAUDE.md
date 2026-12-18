# UB AIS Clinic website

Static Jekyll site for the UB AIS Clinic, run by the University at Buffalo's Department of AI and Society. Hosted on GitHub Pages from `main`: https://kennyjoseph.github.io/ub-ais-clinic/ (repo `kennyjoseph/ub-ais-clinic`, public).

## Layout of the repo

- Pages: `index.md` (About, with the `hero:` front matter), `services.md` (How we might help, at `/services/`), `projects.md` (Partners & projects, TBD), `students.md`, `people.md`, `interested.html` (interest form, at `/interested/`)
- Menu: `_data/nav.yml`. Keep it out of `_config.yml`, because `jekyll serve` doesn't reload `_config.yml`.
- People: `_data/people.yml`, with `people` for the main cards and `affiliated` for the list. Each page sorts by `last_name` (plain ASCII), so entry order in the file doesn't matter. Photos go in `assets/img/`.
- Template: `_layouts/default.html`, `_includes/{header,footer,person}.html`, CSS in `assets/css/site.css`
- Settings: `_config.yml` (`clinic_email`, `form_endpoint`, department info, `baseurl: "/ub-ais-clinic"`)

## Build, preview, deploy

- Preview: `bundle exec jekyll serve`, then open http://localhost:4000/ub-ais-clinic/. Restart after editing `_config.yml`.
- Test build without touching `_site/`: `bundle exec jekyll build -d <scratch dir>`
- Deploy: push to `main`. GitHub Pages rebuilds in about 1 minute. Check the build with `gh api repos/kennyjoseph/ub-ais-clinic/pages/builds/latest --jq '.status+" "+.commit'`, then curl the live page.
- To check layout, take screenshots with headless Chrome (`--headless=new --screenshot`) at a few widths (around 1300, 1100 and 600px).
- The local git is 2.24, which doesn't support `git init -b`.

## Gotchas (each of these has bitten us before)

- The `github-pages` gem applies the Primer theme, and its `assets/css/style.css` overwrites any file with the same name. Our stylesheet is named `site.css` to avoid that. Don't rename it to `style.css`.
- The global `p, ul, ol { max-width }` rule also hits the nav `<ul>`. The header overrides it with `.site-header nav ul { max-width: none; }`.
- `html { overflow-y: scroll; scrollbar-gutter: stable; }` keeps the header from shifting between short and long pages. Keep it.
- The header puts the name on top and the menu on its own row below. With more menu items, check that the menu still fits on one row at about 1100px.
- Redirects use `jekyll-redirect-from` (`redirect_from:` in front matter): `/get-involved/` → `/interested/` and `/partners/` → `/services/`. Keep redirects when renaming pages, because links have already been shared.
- New root-level files that aren't pages (like this one) must be added to `exclude:` in `_config.yml`, or Jekyll will publish them.
- Never commit data files (`*.jsonl`, `*.jsonl.gz`) or the Word docs. The repo is public.

## Content conventions

- The name is **"UB AIS Clinic"**. Don't use "UB AI Clinic". The clinic is run by the *department*, not by individual faculty.
- The only clinic contact is `clinic_email` (aisclinic@buffalo.edu, a placeholder for now). Don't name any person, including Laura Hill Rao, as a point of contact. She appears only as a card on the People page.
- The clinic is new. Describe offerings as possibilities ("might," "could," "we're exploring"), never as completed work or guaranteed services. Partners, projects and student involvement are marked TBD.
- Say up front that capacity is limited ("we're starting small"), so a flood of interest doesn't lead to many disappointed people.
- Cover both organizations deciding whether to use AI and those already using it. "AI isn't the right fit" is a legitimate outcome.
- Geography: Western New York and the broader Upstate region only.
- The Empire AI local-models idea depends on GPU access that hasn't been confirmed yet. Keep it framed as something being explored.
- Use UB's own logo only if the department provides an approved file. The site icon is a plain "AIS" mark.
- The interest form posts to `form_endpoint`, which is empty for now, so Submit is disabled and the page shows the email instead.

## Open TODOs

- Real clinic email address and a Formspree (or similar) form endpoint
- Trim `_data/people.yml` to the faculty actually involved
- Whether to mention cost-sharing for partners (TODO comment in `services.md`)
- Capstone course numbers (source docs disagreed: AI 494 vs. AI 420), so they're left off for now
