---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

<iframe src="/files/pdf/MarquezCorro CV.pdf" width="100%" height="500" frameborder="no" border="0" marginwidth="0" marginheight="0"></iframe>

You can download a PDF copy of my CV [here](/files/pdf/MarquezCorro CV.pdf).

{% assign cv = site.static_files | where: "name", "MarquezCorro CV.pdf" | first %}

<footer class="page__meta">
    <p class="page__date">
        <strong><i class="fas fa-fw fa-calendar-alt" aria-hidden="true"></i> Updated:</strong>
        <time datetime="{{ cv.modified_time | date: '%Y-%m-%d' }}">
            {{ cv.modified_time | date: "%B %-d, %Y" }}
        </time>
    </p>
</footer>