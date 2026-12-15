# South Lane School District · RHTP Catalyst project website

Microsite for **Belonging and Community Connection: A Continuum of Care for Rural Prevention and Wellness**, South Lane School District's two-year Rural Health Transformation Program (RHTP) Catalyst grant project, led by Heather Murphy of the South Lane Early Learning Center.

Built from the [labsyspharm/blank-method-microsite](https://github.com/labsyspharm/blank-method-microsite) template (Jekyll + the `labsyspharm/just-the-docs-lsp` remote theme). All site files live in `docs/`.

## Pages

| File | Page |
|:--|:--|
| `docs/index.markdown` | Home (hero, at-a-glance figures, timeline chart, latest news) |
| `docs/overview.md` | Project overview, approach, RHTP targets |
| `docs/goals.md` | Goals and deliverables |
| `docs/news.md` | News & updates, listed from `docs/_data/news.yml` |
| `docs/people.md` | Project lead, roles, partners (UO, Beacon Research Lab) |
| `docs/contact.md` | Contact information |

## Editing the timeline

Every activity lives in **`docs/_data/activities.yml`**. The Gantt chart on the home page (`docs/_includes/gantt.html`) is generated from it.

## Posting news

Add an entry at the top of **`docs/_data/news.yml`** (date, title, body). The News & updates page lists all entries and the home page shows the latest two.

Sources: the project plan (Table 5.1, RHTP-0122), OHA's Catalyst award notice of 6/30/2026, and the [OHA RHTP Awards page](https://www.oregon.gov/oha/hpa/hp/pages/rhtp-awards.aspx). Four end dates in the plan named days that don't exist (09/31, 11/31, 04/31, 06/31); they are shown as the last day of that month.

## Publishing with GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/docs**. GitHub builds the site automatically on each push.

## Local preview

```
cd docs
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/. On Ruby 3.2 or newer, the older Liquid version pinned by `github-pages` can fail with ``undefined method `tainted?'``; use Ruby 3.1, or preview via GitHub Pages.

## Photos

Add photos of district buildings and landscapes (no people) to `docs/assets/images/photos/` and list them in `docs/_data/photos.yml` with alt text and a credit. They then appear on the Home and Overview pages.

## Partner logos

Partners are listed in `docs/_data/partners.yml` and shown as a logo strip on the Home and People & partners pages. To add a logo, put the file (SVG or PNG, transparent background works best) in `docs/assets/images/logos/` and set that partner's `logo:` to the file name. Partners without a logo show their name.
