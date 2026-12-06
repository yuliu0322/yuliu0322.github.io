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
  padding: 20px 20px 48px;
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
  top: 5px;
  right: 5px;
  width: 24%;
  height: auto;
  opacity: .78;
  pointer-events: none;
}
.home-research-header { padding-right: 22%; }
@media (max-width: 75em) {
  .home-card-art { width: 18%; }
  .home-research-header { padding-right: 17%; }
}
@media (max-width: 38em) {
  .home-card-art { width: 15%; }
  .home-research-header { padding-right: 15%; }
}
html[data-theme="dark"] .home-card-art { opacity: .35; }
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
      <img class="home-card-art" alt="" aria-hidden="true" src="data:image/webp;base64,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">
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
      <img class="home-card-art" alt="" aria-hidden="true" src="data:image/webp;base64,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">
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
