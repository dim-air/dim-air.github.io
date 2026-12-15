---
layout: about
title: about
permalink: /
subtitle: >-
  <span data-lang="en">Stochastic by <span class="theme-word" data-theme-set="light" role="button" tabindex="0" aria-label="day, switch to light theme">day</span>, integrable by <span class="theme-word" data-theme-set="dark" role="button" tabindex="0" aria-label="night, switch to dark theme">night</span>.</span><span data-lang="ru">Стохастичен <span class="theme-word" data-theme-set="light" role="button" tabindex="0" aria-label="днём, светлая тема">днём</span>, интегрируем <span class="theme-word" data-theme-set="dark" role="button" tabindex="0" aria-label="ночью, тёмная тема">ночью</span>.</span>

profile:
  align: right
  image:
  image_circular: false # crops the image to make it circular
  more_info:

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

{% include lang-switch.liquid %}

<div data-lang="en" markdown="1">

By day I am a quantitative researcher, modelling electronic markets from stochastic models to order-book microstructure.

By night I am a mathematician. My PhD and research are on **cluster algebras**, **discrete Painlevé equations** and [**exact WKB analysis**](https://dim-air.github.io/wkb-stokes-graphs/), different faces of integrability.

Since 2017 I have also been [tutoring](https://profi.ru/profile/RachenkovDE) mathematics, from calculus to probability theory.

Away from the desk I [dance]({{ "/dance/" | relative_url }}) salsa, play piano and football, and keep counting rhythms.

I also wrote Danceteka, an Android [app]({{ "/danceteka/privacy/" | relative_url }}) for reviewing dance figures from your own videos.

</div>
<div data-lang="ru" markdown="1">

Днём я работаю квантом: моделирую электронные рынки, от стохастических моделей до микроструктуры стакана.

Ночью я математик. Моя диссертация и исследования посвящены **кластерным алгебрам**, **дискретным уравнениям Пенлеве** и [**точному ВКБ-анализу**](https://dim-air.github.io/wkb-stokes-graphs/), разным граням интегрируемости.

С 2017 года я также [преподаю](https://profi.ru/profile/RachenkovDE) математику, от матанализа до теории вероятностей.

Вне работы я [танцую]({{ "/dance/" | relative_url }}) сальсу, играю на фортепиано и в футбол и продолжаю считать ритмы.

Ещё я написал Danceteka, Android-[приложение]({{ "/danceteka/privacy/" | relative_url }}) для повторения танцевальных фигур по своим видео.

</div>

<a class="wkb-fab" href="https://dim-air.github.io/wkb-stokes-graphs/" title="Exact WKB: Stokes graphs and gray-line map" aria-label="Exact WKB: Stokes graphs and gray-line map">
  <img class="wkb-fab-light" src="{{ '/assets/img/wkb/stokes-icon-light.svg' | relative_url }}" alt="" width="56" height="56">
  <img class="wkb-fab-dark" src="{{ '/assets/img/wkb/stokes-icon-dark.svg' | relative_url }}" alt="" width="56" height="56">
</a>

<style>
  .wkb-fab {
    position: fixed;
    right: 1.25rem;
    bottom: 4.5rem; /* clears the fixed footer (35px desktop, 53px mobile) */
    z-index: 1031;
    width: 56px;
    height: 56px;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.18);
    transition: transform 0.15s ease, box-shadow 0.15s ease;
  }
  .wkb-fab:hover,
  .wkb-fab:focus-visible {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.25);
  }
  .wkb-fab img {
    display: block;
    width: 56px;
    height: 56px;
  }
  .wkb-fab-dark,
  html[data-theme="dark"] .wkb-fab-light {
    display: none !important;
  }
  html[data-theme="dark"] .wkb-fab-dark {
    display: block !important;
  }
</style>

<style>
  .theme-word { cursor: pointer; border-radius: 3px; transition: background-color 0.3s; }
  .theme-word:hover, .theme-word:focus-visible { background-color: rgba(127, 127, 127, 0.12); outline: none; }
</style>
<script>
  document.querySelectorAll(".theme-word").forEach(function (el) {
    var set = function () {
      if (typeof setThemeSetting === "function") setThemeSetting(el.dataset.themeSet);
    };
    el.addEventListener("click", set);
    el.addEventListener("keydown", function (e) {
      if (e.key === "Enter" || e.key === " ") { e.preventDefault(); set(); }
    });
  });
</script>
