---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
---

{% include base_path %}

<p style="font-size: 0.9em;">
  <a href="https://docs.google.com/document/d/12Ak77_8xl862GDTAaIhhNlRP5BJvtYIW8HAWIRU3DnI/edit?usp=drivesdk" target="_blank" rel="noopener">
    View CV (Google Drive)
  </a>
  <br>
  Email: <a href="mailto:ctse4@wisc.edu">ctse4@wisc.edu</a>
</p>

## Education

**University of Wisconsin–Madison**

- PhD in Mass Communications, 2024–Present

**The Chinese University of Hong Kong**

- MPhil in Communication, 2022–2024
  - Thesis: *The Power of Conversational Style: Examining the Influence of Topic, Writing Style, and Sourcing on Credibility in Citizen Journalism*
  - Supervisor: Prof. Fang Kecheng
- MSc in New Media, 2021–2022

**City University of Hong Kong**

- BA in Media and Communication, 2017–2021
  - Minor in Japanese Studies

## Selected Publications

{% for post in site.publications reversed %}
<div style="padding-left: 1.5em; text-indent: -1.5em; margin-bottom: 1.2em; overflow-wrap: anywhere;">
  {% if post.citation and post.citation != '' %}
    {{ post.citation | replace: 'Tse, C. H.', '<strong>Tse, C. H.</strong>' | markdownify }}
  {% else %}
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  {% endif %}
</div>
{% endfor %}

<p>
  <a href="{{ '/publications/' | relative_url }}">
    View publication details
  </a>
</p>

## Honors and Awards

- **2025** · Teaching Excellence Award, School of Journalism and Mass Communication, University of Wisconsin–Madison
- **2023** · Top Poster Award (Second Place), International Communication Association
- **2022/23 Fall Semester** · Best Teaching Assistant Award, School of Journalism and Communication, The Chinese University of Hong Kong
- **2022** · Top Student Paper Award, Journalism Studies Division, International Communication Association

## Teaching Experience

**University of Wisconsin–Madison**

*Teaching Assistant & Tutor*

- JOURN 201: Introduction to Mass Communication
  (Fall 2026; Spring 2027)
- JOURN 202: Mass Communication Practices
  (Fall 2024; Spring 2025; Fall 2025; Spring 2026)

---

**The Chinese University of Hong Kong**

*Teaching Assistant & Tutor*

- COMM 2160: Communication Research Methods
  (Spring 2023; Spring 2024)
- COMM 3191 / UGEC 3635: Film, Television and Hong Kong Culture
  (Fall 2022; Fall 2023)

---

**The Hong Kong Academy for Gifted Education**

*Instructor*

- HUMS 2840: Communication Course (Level II): Talk Like a TEDx Speaker
- E2JOU001C: Journalism Course (Level II): Introduction to Citizen Journalism
