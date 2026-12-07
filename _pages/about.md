---
layout: about
title: about
permalink: /
subtitle: Stochastic by day, integrable by night.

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

I am a quantitative researcher by profession and a mathematician at heart.

At work, I model electronic markets, from stochastic processes to order book data.

My mathematical research is on **cluster algebras** and **discrete Painlevé equations**: integrable systems, their symmetries, and the combinatorics behind them.

Side project: [exact WKB](https://dim-air.github.io/wkb-stokes-graphs/), a Claude skill that draws Stokes graphs and gray lines, where Boutroux curves degenerate. The page has an interactive gray-line map and the skill to download.

Away from the desk, I [dance]({{ "/dance/" | relative_url }}) and explore rhythm.

Email: {% al_email_protect_link site.contact_email %}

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
