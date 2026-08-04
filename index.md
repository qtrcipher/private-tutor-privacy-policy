---
layout: policy
title: سياسة الخصوصية · Private Tutor Privacy Policy
description: سياسة الخصوصية لتطبيق Private Tutor باللغتين العربية والإنجليزية
lang: ar
text_direction: rtl
combined: true
permalink: /
---

<section id="arabic" class="policy-language" lang="ar" dir="rtl" markdown="1">

{% assign arabic_policy = site.pages | where: "permalink", "/ar/" | first %}
{{ arabic_policy.content | markdownify }}

</section>

<section id="english" class="policy-language" lang="en" dir="ltr" markdown="1">

{% assign english_policy = site.pages | where: "permalink", "/en/" | first %}
{{ english_policy.content | markdownify }}

</section>
