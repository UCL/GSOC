---
layout: default
title: Mentors
permalink: /mentors/
short: mentors
---
# Who are we?

<!-- Capture the list of mentors across all the projects  -->
{% assign mentors = "" | split: ',' %}
{% capture year %}{{ site.season }}{% endcapture %}
{% assign groups = site.projects %}
{% assign notwanted = "next,content,previous,output,excerpt,draft" %}
{% for project in groups %}
  {% if project.relative_path contains year %}
    {% for mentor in project.mentors %}
      {% assign mentors = mentors | push: mentor %}
    {% endfor %}
  {% endif %}
{% endfor %}
{% assign mentors = mentors | sort: "name" | uniq %}

<div class="row-fluid">
{% for mentor in mentors %}
{% include mentor.html mentor=mentor%}
  {% cycle '', '', '', '</div>' %}
  {% cycle '', '', '', '<div class="row-fluid">' %}
{% endfor %}
</div>

## ORG admins
<!-- Needs to convert into a number as that's what's the key -->
{% assign year_n = year | plus: 0 %}

{% assign admins = site.data.orgadmins[year_n] %}
<!-- {{ admins | inspect }} -->
<div class="row-fluid">
{% for mentor in admins %}
{% include mentor.html mentor=mentor%} <!-- Ha! can't accept a different variable name?? -->
  {% cycle '', '', '', '</div>' %}
  {% cycle '', '', '', '<div class="row-fluid">' %}
{% endfor %}
</div>

