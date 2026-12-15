---
layout: default
title: News & updates
nav_order: 4
---
# News & updates
{:.no_toc }

{% for n in site.data.news %}
<div class="news-item" markdown="1">
<p class="news-date">{{ n.date | date: "%B %-d, %Y" }}</p>
### {{ n.title }}
{:.no_toc }

{{ n.body }}
</div>
{% endfor %}
