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
  padding: 20px;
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
html[data-theme="dark"] .home-seascape { opacity: .25; }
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
