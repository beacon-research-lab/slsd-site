# South Lane School District · RHTP Catalyst project website

Microsite for **Belonging and Community Connection: A Continuum of Care for Rural Prevention and Wellness**, South Lane School District's two-year Rural Health Transformation Program (RHTP) Catalyst grant project, led by Heather Murphy of the South Lane Early Learning Center.

Built from the [labsyspharm/blank-method-microsite](https://github.com/labsyspharm/blank-method-microsite) template (Jekyll + the `labsyspharm/just-the-docs-lsp` remote theme). All site files live in `docs/`.

## Pages

| File | Page |
|:--|:--|
| `docs/index.markdown` | Home (hero, at-a-glance figures) |
| `docs/overview.md` | Project overview, approach, RHTP targets |
| `docs/goals.md` | Goals and deliverables |
| `docs/timeline/` | Timeline (Gantt chart) with Year 1 and Year 2 pages |
| `docs/people.md` | Project lead, roles, partners (UO, Beacon Research Lab) |
| `docs/funding.md` | Award amounts and RHTP background |
| `docs/contact.md` | Contact information |

## Editing the timeline

Every activity lives in **`docs/_data/activities.yml`**. The Gantt chart (`docs/_includes/gantt.html`) and the activity cards (`docs/_includes/activity_table.html`) are generated from it, so edit dates, leads, or deliverables there and both update.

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
