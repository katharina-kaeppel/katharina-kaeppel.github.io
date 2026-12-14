---
permalink: /reading-group/
title: "Gender Economics Reading Group"
author_profile: false
---

<!-- ===================================================================
     Reading-group page. Not linked from the menu yet (see _data/navigation.yml).
     To update: edit the "Upcoming sessions" table and move finished
     sessions to "Past readings". Styles are scoped to .rg so the rest of
     the site is untouched; colours follow the light/dark theme toggle.
     =================================================================== -->

<style>
  .rg { --rg-accent: var(--global-base-color); }
  .rg-lead { font-size: 1.05em; line-height: 1.6; margin-bottom: 1.4em; }
  .rg-lead .rg-org { display: block; margin-top: .6em; font-size: .9em; color: var(--global-text-color-light); }

  /* Four key-facts cards */
  .rg-facts { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: .8em; margin: 1.2em 0 2em; }
  .rg-fact { border: 1px solid var(--global-border-color); border-top: 4px solid var(--rg-accent);
             border-radius: 6px; padding: .8em 1em; font-size: .85em; line-height: 1.45; overflow-wrap: break-word; }
  .rg-fact .rg-label { display: block; text-transform: uppercase; letter-spacing: .08em; font-size: .75em;
                       font-weight: 700; color: var(--rg-accent); margin-bottom: .3em; }

  /* Next-session highlight */
  .rg-next { display: flex; gap: 1.2em; align-items: center; border-radius: 8px; padding: 1.1em 1.3em;
             background: color-mix(in srgb, var(--rg-accent) 10%, transparent);
             border-left: 6px solid var(--rg-accent); margin: 1em 0 2em; }
  .rg-date { flex: 0 0 auto; text-align: center; background: var(--rg-accent); color: #fff;
             border-radius: 6px; padding: .45em .8em; line-height: 1.1; min-width: 4.2em; }
  .rg-date .rg-day { display: block; font-size: 1.7em; font-weight: 700; }
  .rg-date .rg-mon { display: block; font-size: .75em; text-transform: uppercase; letter-spacing: .1em; }
  .rg-next .rg-kicker { font-size: .75em; text-transform: uppercase; letter-spacing: .08em; font-weight: 700; color: var(--rg-accent); }
  .rg-next .rg-title { display: block; font-size: 1.1em; font-weight: 700; margin: .15em 0; }
  .rg-next .rg-authors { font-size: .85em; }

  /* Schedule and past readings */
  .rg table { width: 100%; font-size: .85em; display: table; }
  .rg td.rg-when { white-space: nowrap; font-weight: 600; width: 9em; }
  .rg .rg-tba { color: var(--global-text-color-light); font-style: italic; }
  .rg-past { list-style: none; padding-left: 0; margin-left: 0; }
  .rg-past li { padding: .55em 0 .55em 1em; border-left: 3px solid var(--global-border-color); margin-bottom: .4em; font-size: .9em; }
  .rg-past .rg-cite { font-size: .85em; color: var(--global-text-color-light); }

  /* Buttons */
  .rg-buttons { display: flex; flex-wrap: wrap; gap: .7em; margin: 1.5em 0 .5em; }
  .rg-btn { display: inline-block; padding: .55em 1.1em; border-radius: 999px; font-size: .85em; font-weight: 600;
            text-decoration: none !important; border: 2px solid var(--rg-accent); }
  .rg-btn.rg-primary { background: var(--rg-accent); color: #fff !important; }
  .rg-btn.rg-secondary { color: var(--rg-accent) !important; }
  .rg-note { font-size: .8em; color: var(--global-text-color-light); }
</style>

<div class="rg">

<p class="rg-lead">
  Every three weeks, we meet to discuss a key paper in the gender economics literature.
  Everyone is encouraged to read the paper beforehand so we can have an in-depth discussion.
  Each session starts with a short summary, so you are welcome to join even if you could not read it this time.
  <span class="rg-org">Organized by <a href="https://www.parisschoolofeconomics.eu/en/persons/sneha-subramanian/">Sneha Subramanian</a> (<a href="mailto:sneha.subramanian@psemail.eu?subject=Gender%20Economics%20Reading%20Group">sneha.subramanian@psemail.eu</a>) and Katharina Kaeppel (<a href="mailto:katharina.kaeppel@psemail.eu?subject=Gender%20Economics%20Reading%20Group">katharina.kaeppel@psemail.eu</a>) · Running since February 2026</span>
</p>

<div class="rg-facts">
  <div class="rg-fact"><span class="rg-label">When</span>Every three weeks<br>14:00–15:30</div>
  <div class="rg-fact"><span class="rg-label">Where</span>Paris School of Economics<br>Room R5-10</div>
  <div class="rg-fact"><span class="rg-label">Who</span>PhD students (visitors included) and faculty</div>
  <div class="rg-fact"><span class="rg-label">Join</span>Email us to join the mailing list, suggest a paper, or present</div>
</div>

<h2>Next session</h2>

<div class="rg-next">
  <div class="rg-date"><span class="rg-day">14</span><span class="rg-mon">Jan 2027</span></div>
  <div>
    <span class="rg-kicker">Thursday · 14:00–15:30 · R5-10</span>
    <a class="rg-title" href="https://www.nber.org/papers/w36124">Gender Views: A Mission Impossible for Women and a Restricted Path for Men</a>
    <span class="rg-authors">
      <a href="https://www.nber.org/people/joshua_dean">Joshua T. Dean</a>,
      <a href="https://www.nber.org/people/christine_exley">Christine L. Exley</a>,
      <a href="https://www.nber.org/people/davs_">David Klinowski</a>,
      <a href="https://www.nber.org/people/muriel_niederle">Muriel Niederle</a> and
      <a href="https://www.nber.org/people/heather_sarsons">Heather Sarsons</a>
    </span>
  </div>
</div>

<h2>Upcoming sessions</h2>

<table>
  <thead><tr><th>Date</th><th>Paper</th></tr></thead>
  <tbody>
    <tr><td class="rg-when">Thu 14 Jan 2027</td><td>Dean, Exley, Klinowski, Niederle and Sarsons: <a href="https://www.nber.org/papers/w36124"><em>Gender Views: A Mission Impossible for Women and a Restricted Path for Men</em></a></td></tr>

    <tr><td class="rg-when">Mon 1 Feb 2027</td><td>Gallen, Joensen, Johansen and Veramendi: <a href="https://www.iza.org/publications/dp/18529"><em>The Labor Market Returns to Delaying Pregnancy</em></a></td></tr>
    <tr><td class="rg-when">Thu 25 Feb 2027</td><td class="rg-tba">To be announced</td></tr>
    <tr><td class="rg-when">Thu 18 Mar 2027</td><td class="rg-tba">To be announced</td></tr>
    <tr><td class="rg-when">Thu 8 Apr 2027</td><td class="rg-tba">To be announced</td></tr>
    <tr><td class="rg-when">Thu 29 Apr 2027</td><td class="rg-tba">To be announced</td></tr>
  </tbody>
</table>

<div class="rg-buttons">
  <a class="rg-btn rg-primary" href="mailto:katharina.kaeppel@psemail.eu?cc=sneha.subramanian@psemail.eu&amp;subject=Gender%20Economics%20Reading%20Group">Sign up or suggest a paper</a>
  <a class="rg-btn rg-secondary" href="https://drive.google.com/drive/folders/1iUR9nJzEwkAlAzc8yQMg9v0-0PzocKoO?usp=sharing">Reading folder (Google Drive)</a>
</div>
<p class="rg-note">The reading folder is restricted: request access through Google Drive and we will approve it.</p>

<h2>Past readings</h2>

<ul class="rg-past">
  <li><a href="https://www.nber.org/papers/w34716">Gender Norms and the Labor Market</a><br>
      <span class="rg-cite">Patricia Cortés, Jisoo Hwang, Jessica Pan and Uta Schönberg · NBER Working Paper 34716</span></li>
  <li><a href="https://cepr.org/publications/dp19493">Masculinity Around the World</a><br>
      <span class="rg-cite">Ralph De Haas, Victoria Baranov, Ieda Matavelli and Pauline Grosjean · CEPR Discussion Paper 19493</span></li>
  <li><a href="https://www.aeaweb.org/articles?id=10.1257/jel.20160995">The Gender Wage Gap: Extent, Trends, and Explanations</a><br>
      <span class="rg-cite">Francine D. Blau and Lawrence M. Kahn · <em>Journal of Economic Literature</em>, 2017</span></li>
  <li><a href="https://docs.iza.org/dp15217.pdf">Gender Economics: Dead-Ends and New Opportunities</a><br>
      <span class="rg-cite">Shelly Lundberg · <em>Research in Labor Economics</em>, 2023 (IZA DP 15217)</span></li>
</ul>

</div>
