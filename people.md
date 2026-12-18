---
layout: default
title: People
permalink: /people/
---

<p class="lede">The UB AIS Clinic is run by the <a href="{{ site.department_url }}">{{ site.department_name }}</a> at the University at Buffalo, working alongside UB students. Names link to full profiles.</p>

<div class="people">
{% assign sorted = site.data.people.people | sort: 'last_name' %}{% for p in sorted %}{% include person.html p=p %}{% endfor %}
</div>

## Affiliated faculty

The department's affiliated faculty come from across UB, which lets the clinic draw on expertise in management, social work, education, the arts, linguistics, and architecture.

<ul class="affiliated">
{% assign aff = site.data.people.affiliated | sort: 'last_name' %}{% for p in aff %}
  <li><a href="{{ p.url }}">{{ p.name }}</a>, {{ p.role }}</li>
{% endfor %}
</ul>
