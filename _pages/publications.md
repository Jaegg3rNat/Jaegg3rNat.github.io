---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<style>
  .pub-tabs { display: flex; flex-wrap: wrap; gap: 0.75rem; margin: 1rem 0 0; }
  .pub-tabs button {
    border: 0; border-radius: 2rem; padding: 0.3rem 1.5rem; cursor: pointer;
    font-weight: 600; color: var(--global-theme-color);
    background: rgba(128, 128, 128, 0.12);
  }
  .pub-tabs button.active { background: var(--global-theme-color); color: var(--global-bg-color); }
</style>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="pub-tabs">
  <button type="button" data-tab="selected" class="active">Selected</button>
  <button type="button" data-tab="chronological">Chronological</button>
  <button type="button" data-tab="preprints">Preprints</button>
</div>

<div class="publications" data-panel="selected">

{% include selected_papers.liquid %}

</div>

<div class="publications" data-panel="chronological" hidden>

{% bibliography %}

</div>

<div class="publications" data-panel="preprints" hidden>

{% bibliography --query @misc %}

</div>

<script>
  (function () {
    var buttons = document.querySelectorAll(".pub-tabs button");
    var panels = document.querySelectorAll("[data-panel]");
    function show(name) {
      buttons.forEach(function (b) { b.classList.toggle("active", b.dataset.tab === name); });
      panels.forEach(function (p) { p.hidden = p.dataset.panel !== name; });
    }
    buttons.forEach(function (b) {
      b.addEventListener("click", function () { show(b.dataset.tab); });
    });
    // Nothing marked as selected yet: open the full list instead
    if (!document.querySelector('[data-panel="selected"] li')) show("chronological");
  })();
</script>