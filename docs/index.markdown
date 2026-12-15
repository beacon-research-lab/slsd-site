---
layout: default
title: Home
nav_order: 1
hero_heading: "Belonging & Community Connection"
hero_body: "A Continuum of Care for Rural Prevention and Wellness. A two-year South Lane School District project funded by Oregon's Rural Health Transformation Program (RHTP) Catalyst Grants."
hero_ctas:
  - label: "ABOUT THE PROJECT"
    link: "overview.html"
  - label: "TIMELINE"
    link: "#project-timeline"
---

# About this project

South Lane School District, through the **South Lane Early Learning Center** in Cottage Grove, Oregon, is building a connected system of prevention and wellness supports for children, families, and school staff in our rural community. The project brings together three proven frameworks, **Transformative Social-Emotional Learning (TSEL)**, **Positive Behavioral Interventions and Supports (PBIS)**, and the **Pyramid Model**, with Community Care Specialists who help connect children and families to behavioral health and social supports.

The project is led by **Heather Murphy**, Early Learning Center Program Administrator, in partnership with the **University of Oregon** and its **[Beacon Research Lab](https://beacon-research-lab.github.io/beacon-research-lab/)** in the College of Education, which supports the project's needs assessment, data collection, and evaluation.

{% include photo_band.html limit=3 %}

<div class="glance">
  <div class="glance-tile"><span class="glance-value">$1,024,220</span><span class="glance-label">Total RHTP Catalyst award</span></div>
  <div class="glance-tile"><span class="glance-value">2 years</span><span class="glance-label">July 1, 2026 – September 30, 2028</span></div>
  <div class="glance-tile"><span class="glance-value">{{ site.data.activities | size }}</span><span class="glance-label">Planned activities across two budget periods</span></div>
  <div class="glance-tile"><span class="glance-value">3</span><span class="glance-label">RHTP targets: HC2a, HC2f, HC4c</span></div>
</div>

## Latest news

{% for n in site.data.news limit: 2 %}
**{{ n.date | date: "%B %-d, %Y" }}: {{ n.title }}.** {{ n.body }}

{% endfor %}
## Funding

This project is supported by a Catalyst Grant from the **Oregon Health Authority's Rural Health Transformation Program**, funded by the Centers for Medicare & Medicaid Services (CMS). Learn more on the [OHA RHTP Awards page](https://www.oregon.gov/oha/hpa/hp/pages/rhtp-awards.aspx).

## Partners

{% include partner_logos.html %}

## What we're doing

**Year 1 (budget period 1): plan together.** Form an implementation team and an SEL/CCS team, map services and community partners, run a needs assessment with students, staff, and families, agree on a shared vision, choose evidence-based curricula, write an implementation plan, train staff, and open regular channels for family and community voice.

**Year 2 (budget period 2): implement, measure, and improve.** Pilot TSEL and the Pyramid Model, run monthly professional learning communities, share quarterly data dashboards on behavioral health access, hold mid-year adjustment sessions, and offer specialized workshops.

## Project timeline

The project runs from **July 1, 2026 to September 30, 2028**. Budget period 1 runs through September 30, 2027, and budget period 2 runs from October 1, 2027 to September 30, 2028. Hover over a bar to see its dates and who leads it.

{% include gantt.html %}

[Project goals](goals.html){: .btn .btn-primary .mr-2 }
[News & updates](news.html){: .btn .btn-outline }
