---
layout: page
permalink: /publications/
title: publications
description: Conference papers, journal articles and technical reports, grouped by year.
nav: true
nav_order: 2
---

{% assign profiles = site.data.socials %}
[Google Scholar](https://scholar.google.com/citations?hl=en&user={{ profiles.scholar_userid }}) ·
[DBLP]({{ profiles.dblp_url }}) ·
[ORCID](https://orcid.org/{{ profiles.orcid_id }}) ·
[Semantic Scholar](https://www.semanticscholar.org/author/{{ profiles.semanticscholar_id }}) ·
[ACL Anthology]({{ profiles.acl_anthology.url }})

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
