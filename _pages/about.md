---
layout: archive
title: ""
permalink: /
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>

/* ==================================================
   Homepage design system
   ================================================== */

.home-welcome {
  --home-navy: #24344d;
  --home-text: #536174;
  --home-muted: #738092;
  --home-blue-dark: #267f9c;
  --home-gold: #dba655;
  --home-surface: #ffffff;
  --home-border: #dde8ed;

  width: 100%;
  margin-top: -0.7rem;
  color: var(--home-text);
}

.home-welcome *,
.home-welcome *::before,
.home-welcome *::after {
  box-sizing: border-box;
}


/* ==================================================
   Hero
   ================================================== */

.home-hero {
  max-width: 1080px;
  position: relative;
  isolation: isolate;
  margin: 0 0 2.8rem;
}

.home-greeting {
  max-width: 900px;
  margin: 0 0 0.9rem;
  color: var(--home-navy);
  font-size: clamp(1.85rem, 3.4vw, 2.55rem);
  font-weight: 760;
  letter-spacing: -0.025em;
  line-height: 1.2;
}

.home-greeting-highlight {
  position: relative;
  display: inline-block;
  color: var(--home-blue-dark);
}

.home-greeting-highlight::after {
  content: "";
  position: absolute;
  right: 0;
  bottom: -3px;
  left: 0;
  height: 5px;
  border-radius: 999px;
  background: rgba(219, 166, 85, 0.38);
  transform: rotate(-1.5deg);
}

.home-description {
  max-width: 900px;
  margin: 0;
  color: var(--home-text);
  font-size: 0.98rem;
  line-height: 1.82;
}

.home-description:first-of-type {
  border-left: 4px solid #3199ba;
  padding-left: 1rem;
}

.home-description + .home-description {
  margin-top: 0.85rem;
}


/* ==================================================
   Section headings
   ================================================== */

.home-section {
  max-width: 1080px;
  margin: 0 0 2.9rem;
}

.home-section-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 1.35rem;
}

.home-section-heading {
  flex: 0 1 auto;
  margin: 0;
  color: var(--home-navy);
  font-size: 1.34rem;
  line-height: 1.35;
}


/* ==================================================
   Current research
   ================================================== */

.home-research-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: clamp(1.6rem, 4vw, 3.5rem);
}

.home-research-item {
  min-width: 0;
  background: linear-gradient(140deg, #eaf5fd, #cfe7f8);
  border: 1px solid var(--home-border);
  box-shadow: 0 10px 25px rgba(89,136,160,.08);
  border-radius: 12px;
  padding: 20px 20px 82px;
  position: relative;
  overflow: hidden;
}

.home-research-item:nth-child(2) {
  background: linear-gradient(140deg, #eef8f9, #d2eeee);
}

html[data-theme="dark"] .home-research-item {
  background: #29343e;
}

.home-research-header {
  margin-bottom: 0.9rem;
}

.home-research-number {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 0.3rem;
  margin-bottom: 0;
  color: var(--home-muted);
  font-size: 1rem;
  font-weight: 750;
  letter-spacing: 0;
  line-height: 1.3;
}

.home-research-index {
  color: var(--home-blue-dark);
  font-size: 1rem;
  font-weight: 750;
  letter-spacing: -0.025em;
}

.home-research-slash {
  color: #9db8c4;
  font-size: 1rem;
  font-weight: 400;
  letter-spacing: 0;
}

.home-research-title {
  display: inline;
  margin: 0;
  color: var(--home-navy);
  font-size: clamp(1.02rem, 1.35vw, 1.2rem);
  font-weight: 750;
  line-height: 1.4;
  letter-spacing: 0;
  box-shadow: inset 0 -0.25em 0 rgba(72, 169, 197, 0.13);
  -webkit-box-decoration-break: clone;
  box-decoration-break: clone;
}

.home-research-text {
  margin: 0;
  color: var(--home-text);
  font-size: 0.91rem;
  line-height: 1.72;
}

.home-research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-top: 1.1rem;
}

.home-research-tag {
  padding: 4px 10px;
  color: var(--home-navy);
  border: 1px solid #c6dce5;
  border-radius: 999px;
  font-size: 0.66rem;
  font-weight: 650;
  line-height: 1.5;
}

html[data-theme="dark"] .home-research-title {
  box-shadow: inset 0 -0.3em 0 rgba(105, 200, 226, 0.22);
}

html[data-theme="dark"] .home-research-tag {
  border-color: var(--home-border);
}

/* Use the actual research section width, including when a sidebar is present. */
.home-current-research {
  container-type: inline-size;
}

@container (max-width: 570px) {
  .home-research-grid {
    grid-template-columns: 1fr;
    gap: 1.8rem;
  }
}

/* ==================================================
   Beyond the laboratory
   ================================================== */

.home-beyond-layout {
  background: linear-gradient(140deg, #eef8f9, #d2eeee);
  border-radius: 12px;
  padding: 20px;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 310px;
  gap: 2.1rem;
  align-items: center;
}

.home-beyond-copy p {
  margin: 0 0 1rem;
  color: var(--home-text);
  font-size: 0.97rem;
  line-height: 1.8;
}

.home-beyond-copy p:last-child {
  margin-bottom: 0;
}

.home-interest-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 16px 14px;
  align-content: center;
}

.home-interest {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 9px 13px;
  color: var(--home-navy);
  border: 1px solid var(--home-border);
  border-radius: 999px;
  background: var(--home-surface);
  font-size: 0.78rem;
  font-weight: 660;
}

.home-interest svg {
  width: 17px;
  height: 17px;
  color: var(--home-blue-dark);
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}


/* ==================================================
   Dark mode
   ================================================== */

html[data-theme="dark"] .home-welcome {
  --home-navy: #f1f5f8;
  --home-text: #c7d0da;
  --home-muted: #aeb9c4;
  --home-blue-dark: #69c8e2;
  --home-surface: #343a40;
  --home-border: #4c5661;
}


html[data-theme="dark"] .home-beyond-layout { background: #29343e; }

/* ==================================================
   Responsive
   ================================================== */

@media (max-width: 768px) {

  .home-welcome {
    margin-top: 0;
  }

  .home-hero {
    margin-bottom: 2.3rem;
  }

  .home-greeting {
    font-size: 1.75rem;
  }

  .home-description,
  .home-beyond-copy p {
    font-size: 0.94rem;
    line-height: 1.74;
  }

  .home-section {
    margin-bottom: 2.4rem;
  }

  .home-section-heading {
    font-size: 1.22rem;
  }

  .home-research-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .home-beyond-layout {
    grid-template-columns: 1fr;
    gap: 1.4rem;
  }
}

.home-seascape {
  position: absolute;
  right: 0;
  top: -1.4rem;
  width: 38%;
  height: 90px;
  z-index: -1;
  pointer-events: none;
  opacity: .65;
}
.home-card-art {
  position: absolute;
  right: 14px;
  bottom: 13px;
  width: 142px;
  max-width: 48%;
  height: 53px;
  color: #6babc7;
  opacity: .65;
  pointer-events: none;
}
.home-research-item:nth-child(2) .home-card-art { color: #65a9a0; }
.home-card-wave {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 38px;
  pointer-events: none;
  color: #a8d5ec;
}
.home-research-item:nth-child(2) .home-card-wave { color: #a4d7d2; }
html[data-theme="dark"] .home-seascape,
html[data-theme="dark"] .home-card-wave { opacity: .25; }
@media (max-width: 48em) {
  .home-seascape { display: none; }
}
</style>


<div class="home-welcome">

  <!-- Hero -->

  <section class="home-hero">
    <svg class="home-seascape" viewBox="0 0 500 120" aria-hidden="true" preserveAspectRatio="xMaxYMid meet">
      <defs>
        <linearGradient id="sea-fade"><stop stop-color="#8ebfda" stop-opacity="0"/><stop offset=".65" stop-color="#8ebfda" stop-opacity=".45"/><stop offset="1" stop-color="#8ebfda" stop-opacity=".1"/></linearGradient>
        <linearGradient id="sea-depth" x2="0" y2="1"><stop stop-color="#8ebfda" stop-opacity=".4"/><stop offset="1" stop-color="#8ebfda" stop-opacity="0"/></linearGradient>
      </defs>
      <path d="M0 88 Q90 84 160 91 T290 80 Q370 68 500 82 L500 120H0Z" fill="url(#sea-depth)"/>
      <path d="M0 94 Q100 83 190 98 T350 91 T500 92 L500 108 Q400 99 320 107 T150 104Z" fill="url(#sea-fade)"/>
      <!-- Three leaping fish, in successive phases of a jump -->
      <g fill="#78abc7" opacity=".76">
        <g transform="translate(174 65) rotate(-48)">
          <path d="M-12 2 Q-5 -8 5 -6 Q12 -5 16 0 Q10 5 3 5 Q-5 5 -12 3 L-21 9 L-18 1 L-21 -6Z"/>
          <path d="M-5 -5 L0 -10 L5 -6 M0 4 L-5 9 L7 4"/>
        </g>
        <g transform="translate(224 48) rotate(8) scale(.85)">
          <path d="M-12 3 Q-5 -7 5 -5 Q12 -3 16 2 Q9 6 2 3 Q-5 0 -12 5 L-20 12 L-18 4 L-23 -2Z"/>
          <path d="M-4 -4 L1 -9 L5 -5 M1 3 L-3 8 L8 5"/>
        </g>
        <g transform="translate(276 67) rotate(51) scale(.68)">
          <path d="M-12 0 Q-5 -7 5 -5 Q12 -3 16 2 Q9 7 2 4 Q-5 2 -12 2 L-21 8 L-18 0 L-21 -7Z"/>
          <path d="M-5 -5 L0 -9 L5 -5 M0 4 L-4 8 L7 5"/>
        </g>
      </g>
      <g fill="none" stroke="#8ebfda" stroke-width="1" stroke-linecap="round" opacity=".65">
        <path d="M151 91q10-3 21 0m-16 4q11-2 23 0m-19-9-3-5m8 4 2-6M274 83q9-3 19 0m-15 4q10-2 20 0m-14-9 3-4"/>
      </g>
      <!-- Coastal fishing vessel -->
      <g transform="translate(335 15)" stroke-linejoin="round">
        <path d="M0 65Q15 69 35 68L94 62Q88 74 78 79Q44 85 14 77Z" fill="#6fa8c9"/>
        <path d="M9 71Q43 77 88 68" fill="none" stroke="#edf6fa" stroke-width="1.3" opacity=".85"/>
        <path d="M29 65V48H58L70 65Z" fill="#82b3ce"/>
        <path d="M26 48H60L63 51H26Z" fill="#6fa8c9"/>
        <path d="M34 52H43V59H34Z M46 52H54L59 59H46Z" fill="#edf6fa"/>
        <path d="M60 65V56H73L80 64Z" fill="#82b3ce"/>
        <path d="M65 58H72L75 62H65Z" fill="#edf6fa"/>
        <g fill="none" stroke="#6fa8c9" stroke-width="1.3" stroke-linecap="round">
          <path d="M38 48V10M38 15L68 27M38 19L14 65M38 20L59 48M34 32H46M42 32V27M12 65V59H27M19 59V65M79 64V57L90 55M85 56V63"/>
        </g>
        <path d="M38 10Q45 10 49 14L38 16Z" fill="#82b3ce"/>
        <path d="M4 82Q20 78 34 82T62 82T91 81M17 87Q40 84 67 86" fill="none" stroke="#edf6fa" stroke-width="1.6" stroke-linecap="round"/>
      </g>
      <path d="M425 16q9 -9 18 0q9 -9 18 0 M397 34q6 -6 12 0q6 -6 12 0" fill="none" stroke="#76adcb" stroke-width="2" stroke-linecap="round"/>
    </svg>

    <h1 class="home-greeting">
      Welcome, I’m
      <span class="home-greeting-highlight">Yu Liu</span>.
    </h1>

    <p class="home-description">
      I am a Ph.D. student in the Department of Biological Systems Engineering at Virginia Tech,
      and a member of both the Sustainable &amp; Intelligent Seafood Bioprocessing Laboratory
      and the Biopolymer Engineering Laboratory.
    </p>

    <p class="home-description" style="margin-top: 18px;">
  My research integrates food science, seafood processing, and biomaterials, with a focus on aquatic animal health, seafood flavor and quality, and sustainable food preservation.
</p>

  </section>


  <!-- Current research -->

  <section class="home-section home-current-research">

    <div class="home-section-header">
      <h2 class="home-section-heading">
        What I Am Working On 🧑‍🔬
      </h2>
    </div>

    <div class="home-research-grid">

      <!-- Oral delivery -->

      <article class="home-research-item">

        <div class="home-research-header">
          <div class="home-research-number"><span class="home-research-index">01</span><span class="home-research-slash">/</span><h3 class="home-research-title">Oral Delivery Systems</h3></div>
        </div>

        <p class="home-research-text">
          Developing PLGA-based delivery systems that protect vaccines and
          immunostimulants during digestive transit and deliver them to
          immune-responsive sites.
        </p>

        <div class="home-research-tags">
          <span class="home-research-tag">PLGA-based Delivery</span>
          <span class="home-research-tag">Oral Vaccines</span>
          <span class="home-research-tag">Functional Feeds</span>
        </div>

      <svg class="home-card-wave" viewBox="0 0 500 80" preserveAspectRatio="none" aria-hidden="true"><path d="M0 45Q80 0 180 40T350 35T500 10V80H0Z" fill="currentColor" opacity=".35"/><path d="M0 60Q90 20 190 60T360 48T500 28V80H0Z" fill="currentColor" opacity=".5"/></svg>
      <svg class="home-card-art" viewBox="0 0 180 65" aria-hidden="true" fill="currentColor">
  <g transform="translate(4 13)"><path d="M24 43C13 39 0 23 5 13C8 7 14 8 18 11C20 0 29 0 33 10C41 4 49 10 47 18C55 22 43 38 29 43Z"/><path d="M25 40L13 17M26 40L25 9M28 40L39 16" fill="none" stroke="#eaf5fd" stroke-width="1.6" opacity=".7"/></g>
  <g transform="translate(60 4)"><path d="M35 10C15 4 1 17 5 33C8 46 24 50 34 40L24 34C17 40 11 31 16 24C20 18 30 19 35 24L46 20Z"/><path d="M34 40L46 37L43 48L34 46L28 53L24 44Z"/><path d="M39 15Q55 0 62 9M40 17Q57 9 65 17M15 22L9 17M14 29L6 28M17 36L10 40" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><circle cx="36" cy="16" r="1.5" fill="#eaf5fd"/></g>
  <g transform="translate(118 20)"><path d="M0 15Q20 -4 43 12L57 3L54 16L57 29L43 21Q20 38 0 15Z"/><path d="M17 7L26 0L34 7M20 24L29 31L34 23"/><circle cx="10" cy="13" r="1.8" fill="#eaf5fd"/><path d="M17 9Q22 15 17 22" fill="none" stroke="#eaf5fd" opacity=".7"/></g>
</svg>
      </article>

            <!-- Passive cooling -->

      <article class="home-research-item">

        <div class="home-research-header">
          <div class="home-research-number"><span class="home-research-index">02</span><span class="home-research-slash">/</span><h3 class="home-research-title">Passive Cooling Materials</h3></div>
        </div>

        <p class="home-research-text">
          Developing bio-based materials that provide electricity-free
          temperature reduction for sustainable food preservation and
          cold-chain management.
        </p>

        <div class="home-research-tags">
          <span class="home-research-tag">Passive Cooling</span>
          <span class="home-research-tag">Food Packaging</span>
          <span class="home-research-tag">Food Preservation</span>
        </div>

      <svg class="home-card-wave" viewBox="0 0 500 80" preserveAspectRatio="none" aria-hidden="true"><path d="M0 45Q80 0 180 40T350 35T500 10V80H0Z" fill="currentColor" opacity=".35"/><path d="M0 60Q90 20 190 60T360 48T500 28V80H0Z" fill="currentColor" opacity=".5"/></svg>
      <svg class="home-card-art" viewBox="0 0 180 65" aria-hidden="true" fill="currentColor">
  <g transform="translate(4 8)"><path d="M25 13C4 8 1 25 12 40Q25 58 38 40C49 25 46 8 25 13Z"/><path d="M25 15L12 7L22 8L25 0L29 8L40 6L31 16Z"/><g fill="#eef8f9" opacity=".8"><ellipse cx="15" cy="24" rx="1.3" ry="2"/><ellipse cx="26" cy="22" rx="1.3" ry="2"/><ellipse cx="36" cy="25" rx="1.3" ry="2"/><ellipse cx="20" cy="34" rx="1.3" ry="2"/><ellipse cx="31" cy="34" rx="1.3" ry="2"/><ellipse cx="25" cy="43" rx="1.3" ry="2"/></g></g>
  <g transform="translate(60 14)"><path d="M25 12C8 3 0 19 4 33C8 51 43 51 48 33C53 17 42 5 25 12Z"/><path d="M25 15L10 8L22 9L25 0L29 9L41 7L32 15L26 12Z"/><path d="M12 23Q8 32 15 37" stroke="#eef8f9" fill="none" stroke-width="2" opacity=".6"/></g>
  <g transform="translate(121 4)"><path d="M27 55C10 47 0 33 5 23C0 11 12 6 20 12C20 0 36 0 39 12C51 5 59 18 51 29C58 42 39 51 27 55Z"/><path d="M27 54L28 12M27 42L13 26M28 36L43 21M27 49L42 38" stroke="#eef8f9" stroke-width="1.8" fill="none" opacity=".75"/></g>
</svg>
      </article>

    </div>

  </section>


  <!-- Beyond the laboratory -->

  <section class="home-section home-beyond-section">

    <div class="home-section-header">
      <h2 class="home-section-heading">
        Beyond the Laboratory 🏃‍♂️‍➡️
      </h2>
    </div>

    <div class="home-beyond-layout">

      <div class="home-beyond-copy">

        <p>
Outside the lab, I enjoy traveling, hiking, photography, and watching movies. I especially enjoy exploring new places, experiencing different cultures, and capturing landscapes and everyday moments through photography.
        </p>

        <p>
These activities give me opportunities to unwind, discover new perspectives, and appreciate the world beyond my research. They also help me stay curious, creative, and open to new experiences, both in my personal life and scientific work.
        </p>

      </div>


      <div class="home-interest-cloud" aria-label="Personal interests">

        <span class="home-interest">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <circle cx="12" cy="12" r="9"></circle>
            <path d="M3 12h18"></path>
            <path d="M12 3c3 3.5 3 14 0 18"></path>
            <path d="M12 3c-3 3.5-3 14 0 18"></path>
          </svg>
          Travel
        </span>

        <span class="home-interest">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="m3 19 6-9 3 4 3-5 6 10Z"></path>
          </svg>
          Hiking
        </span>

        <span class="home-interest">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <rect x="3" y="6" width="18" height="13" rx="2"></rect>
            <circle cx="12" cy="12.5" r="3.5"></circle>
            <path d="M8 6 9.2 4h5.6L16 6"></path>
          </svg>
          Photography
        </span>

        <span class="home-interest">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <rect x="3" y="5" width="18" height="14" rx="2"></rect>
            <path d="m10 9 5 3-5 3Z"></path>
          </svg>
          Movies
        </span>

        <span class="home-interest">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M9 18V6l10-2v12"></path>
            <circle cx="6.5" cy="18" r="2.5"></circle>
            <circle cx="16.5" cy="16" r="2.5"></circle>
          </svg>
          Music
        </span>

        <span class="home-interest">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M6 10a4 4 0 0 1 6-4 4 4 0 0 1 6 4"></path>
            <path d="M5 10h14l-2 10H7L5 10Z"></path>
            <path d="M10 13v4M14 13v4"></path>
          </svg>
          Baking
        </span>

      </div>

    </div>

  </section>

</div>
