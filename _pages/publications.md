---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% capture pub_section %}{% bibliography --group_by none --query @*[preprint=true] %}{% endcapture %}
{% if pub_section contains '<li' %}
<h2 class="bibliography-section">Preprints</h2>
{{ pub_section }}
{% endif %}

{% capture pub_section %}{% bibliography --query @inproceedings[preprint!=true] %}{% endcapture %}
{% if pub_section contains '<li' %}
<h2 class="bibliography-section">Conference Papers</h2>
{{ pub_section }}
{% endif %}

{% capture pub_section %}{% bibliography --query @article[preprint!=true] %}{% endcapture %}
{% if pub_section contains '<li' %}
<h2 class="bibliography-section">Journal Papers</h2>
{{ pub_section }}
{% endif %}

</div>
