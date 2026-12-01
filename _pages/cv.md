---
layout: single
title: "Curriculum Vitae"
permalink: /cv/
hide_title: true
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}
{% capture cv_pdf %}{{ base_path }}/files/CV/CV_RenatoMio.pdf?v={{ site.time | date: "%Y%m%d%H%M" }}{% endcapture %}

<div class="cv-actions">
  <a class="cv-btn cv-btn--primary" href="{{ cv_pdf }}" download><i class="fas fa-download" aria-hidden="true"></i> Download CV (PDF)</a>
  <a class="cv-btn" href="{{ cv_pdf }}" target="_blank" rel="noopener"><i class="fas fa-arrow-up-right-from-square" aria-hidden="true"></i> Open in a new tab</a>
</div>

<div class="cv-embed">
  <iframe src="{{ cv_pdf }}#view=FitH" title="Curriculum Vitae of Renato Mio (PDF)" loading="lazy"></iframe>
</div>
