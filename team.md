---
layout: page
title: Our Team
permalink: /team/
---

# Principal Investigator

<div class="team-grid">

{% assign faculty = site.data.team | where:"group","Faculty" %}

{% for member in faculty %}

{% include team-card.html member=member %}

{% endfor %}

</div>

---

# PhD Scholars

<div class="team-grid">

{% assign phd = site.data.team | where:"group","PhD" %}

{% for member in phd %}

{% include team-card.html member=member %}

{% endfor %}

</div>
---

# Research Staff

<div class="team-grid">

{% assign staff = site.data.team | where:"group","Staff" %}

{% for member in staff %}

{% include team-card.html member=member %}

{% endfor %}

</div>


