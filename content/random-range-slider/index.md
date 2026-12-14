---
layout: layouts/post.njk
title: Custom Range Slider with a Random Default Value
description: Another fancy experiment using random()
date: 2026-12-14
tags: posts
---

What if we turn the range slider's default value into a random one? Surprise your visitors with a dynamic range slider that shows a different value on each page load!

{% image "./image.png", "Custom range slider" %}

Another experiment using `random()` and modern features.

<p class="codepen" data-theme-id="39604" data-height="550" data-pen-title="Custom Range Slider with Random Value" data-preview="true" data-version="2" data-default-tab="result" data-slug-hash="QwvRNga" data-user="t_afif" style="height: 550px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/t_afif/pen/01a2743b-0c9e-7018-8aef-eebb91c2ab0c">
  Custom Range Slider with Random Value</a> by Temani Afif (<a href="https://codepen.io/t_afif">@t_afif</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>
<script async src="https://public.codepenassets.com/embed/index.js"></script>

⚠️ Use with caution or don't use it at all!

What you see is only a CSS illusion, and the default value is kept the same behind the scenes. Reading it using JS (before updating the slider) will reveal the real default value. It works well once once you update the slider.