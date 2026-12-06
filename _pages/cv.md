---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/rendercv/rendercv_output/Hyeongyu_Kang_CV.pdf
description: Curriculum Vitae of Hyeongyu Kang.
---

<!-- The CV tab shows the PDF itself. The PDF is rendered from _data/cv.yml by the render-cv workflow. -->

{% assign cv_url = page.cv_pdf | relative_url | bust_file_cache %}

<div class="cv-viewer">
  <object data="{{ cv_url }}#view=FitH" type="application/pdf" aria-label="CV of {{ site.first_name }} {{ site.last_name }}">
    <p>Your browser cannot display the PDF inline.</p>
  </object>
  <p class="cv-viewer-link">
    <a href="{{ cv_url }}" target="_blank" rel="noopener">Open the PDF in a new tab <i class="fa-solid fa-arrow-up-right-from-square"></i></a>
  </p>
</div>
