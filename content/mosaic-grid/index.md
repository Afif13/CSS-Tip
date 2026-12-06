---
layout: layouts/post.njk
title: Responsive Mosaic Grid using Modern CSS
description: A responsive grid with irregular shapes built with random() and other modern features
date: 2026-12-03
tags: posts
---

Improving [the previous mosaic grid implementation](/random-grid/) with a responsive version that works with any number of elements. Powered by `random()`, `ident()`, `border-shape`, `sibling-*()` functions, and more!

{% image "./image.png", "A CSS-only responsive grid of irregular shapes" %}

```css
.container {
  --s: 130px; /* image size */
  --g: 10px;  /* gap */
  --d: 20px;  /* control the randomness */
  
  --_r:,-1*var(--d),var(--d);
  display: grid;
  grid-template-columns: repeat(auto-fill,minmax(var(--s),1fr));
  gap: var(--g);
  margin: calc(2*var(--d));
  container-type: inline-size;
}

img {
  width: calc(100% + 2*var(--d));
  aspect-ratio: 1;
  margin-block: calc(-1*var(--d));
  place-self: center;
  box-sizing: border-box;
  --n: round(down,(100cqw + var(--g))/(var(--s) + var(--g)));
  --m: round(up,sibling-count()/var(--n));
  --y: round(down,(sibling-index() - 1)/var(--n));
  --x: mod(sibling-index() - 1,var(--n));
  border: 3px solid;
  border-shape: polygon(
    calc(000% + var(--d) + random(ident(--x var(--x) var(--y)) var(--_r))) 
    calc(000% + var(--d) + random(ident(--y var(--x) var(--y)) var(--_r))),
    calc(100% - var(--d) + random(ident(--x calc(var(--x) + 1) var(--y)) var(--_r))) 
    calc(000% + var(--d) + random(ident(--y calc(var(--x) + 1) var(--y)) var(--_r))),
    calc(100% - var(--d) + random(ident(--x calc(var(--x) + 1) calc(var(--y) + 1)) var(--_r))) 
    calc(100% - var(--d) + random(ident(--y calc(var(--x) + 1) calc(var(--y) + 1)) var(--_r))),
    calc(000% + var(--d) + random(ident(--x var(--x) calc(var(--y) + 1)) var(--_r)))
    calc(100% - var(--d) + random(ident(--y var(--x) calc(var(--y) + 1)) var(--_r)))
  );
}
```

Fallback for old browsers included in the demo

<p class="codepen" data-theme-id="39604" data-height="700" data-pen-title="Random &amp;amp; Responsive mosaic grid" data-preview="true" data-version="2" data-default-tab="result" data-slug-hash="bNWzrNB" data-user="t_afif" style="height: 700px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/t_afif/pen/01a23b63-5c74-7fe9-8ad6-72013cc275b3">
  Random &amp; Responsive mosaic grid</a> by Temani Afif (<a href="https://codepen.io/t_afif">@t_afif</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>

Another version where the randomness is only inside the grid. The edges are kept straight.

{% image "./image1.png", "A CSS-only responsive mosaic grid with straight edges" %}

```css
.container {
  --s: 130px; /* image size */
  --g: 10px;  /* gap */
  --d: 20px;  /* control the randomness */
  
  --_r:,-1*var(--d),var(--d);
  display: grid;
  grid-template-columns: repeat(auto-fill,minmax(var(--s),1fr));
  gap: var(--g);
  margin: calc(2*var(--d));
  container-type: inline-size;
}

img {
  width: calc(100% + 2*var(--d));
  aspect-ratio: 1;
  margin-block: calc(-1*var(--d));
  place-self: center;
  box-sizing: border-box;
  --n: round(down,(100cqw + var(--g))/(var(--s) + var(--g)));
  --m: round(up,sibling-count()/var(--n));
  --y: round(down,(sibling-index() - 1)/var(--n));
  --x: mod(sibling-index() - 1,var(--n));
  border: 3px solid;
  border-shape: polygon(
    calc(000% + var(--d) + sign(var(--x))*random(ident(--x var(--x) var(--y)) var(--_r)))
    calc(000% + var(--d) + sign(var(--y))*random(ident(--y var(--x) var(--y)) var(--_r))),
    calc(100% - var(--d) + sign(var(--n) - var(--x) - 1)*random(ident(--x calc(var(--x) + 1) var(--y)) var(--_r))) 
    calc(000% + var(--d) + sign(var(--y))*random(ident(--y calc(var(--x) + 1) var(--y)) var(--_r))),
    calc(100% - var(--d) + sign(var(--n) - var(--x) - 1)*random(ident(--x calc(var(--x) + 1) calc(var(--y) + 1)) var(--_r))) 
    calc(100% - var(--d) + sign(var(--m) - var(--y) - 1)*random(ident(--y calc(var(--x) + 1) calc(var(--y) + 1)) var(--_r))),
    calc(000% + var(--d) + sign(var(--x))*random(ident(--x var(--x) calc(var(--y) + 1)) var(--_r)))
    calc(100% - var(--d) + sign(var(--m) - var(--y) - 1)*random(ident(--y var(--x) calc(var(--y) + 1)) var(--_r)))
  );
}
```

<p class="codepen" data-theme-id="39604" data-height="700" data-pen-title="Random &amp;amp; Responsive mosaic grid II" data-preview="true" data-version="2" data-default-tab="result" data-slug-hash="KwmJqOq" data-user="t_afif" style="height: 700px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/t_afif/pen/01a23b4d-8d17-76ea-b074-055ae4094870">
  Random &amp; Responsive mosaic grid II</a> by Temani Afif (<a href="https://codepen.io/t_afif">@t_afif</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>

Another idea with an entry effect

<p class="codepen" data-theme-id="39604" data-height="700" data-pen-title="Random &amp;amp; Responsive mosaic grid with entry effect" data-preview="true" data-version="2" data-default-tab="result" data-slug-hash="RNVdrqa" data-user="t_afif" style="height: 700px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/t_afif/pen/01a24b07-acb4-7386-b604-c26678f4315e">
  Random &amp; Responsive mosaic grid with entry effect</a> by Temani Afif (<a href="https://codepen.io/t_afif">@t_afif</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>
<script async src="https://public.codepenassets.com/embed/index.js"></script>