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
  border: none;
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
  background: linear-gradient(140deg, #243b50, #1c3042);
}

html[data-theme="dark"] .home-research-item:nth-child(2) {
  background: linear-gradient(140deg, #233e46, #1b333b);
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
  border: none;
  border-radius: 999px;
  background: #c5dff1;
  font-size: 0.66rem;
  font-weight: 650;
  line-height: 1.5;
}

.home-research-item:nth-child(2) .home-research-tag {
  background: #c5e3e2;
}
  
html[data-theme="dark"] .home-research-title {
  box-shadow: inset 0 -0.3em 0 rgba(105, 200, 226, 0.22);
}

html[data-theme="dark"] .home-research-tag {
  border: none;
  background: #344858;
}

html[data-theme="dark"] .home-research-item:nth-child(2) .home-research-tag {
  background: #344b50;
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
  background: url("/images/mountain-light.png") right bottom / 42% 43% no-repeat, linear-gradient(125deg, #f0f6fc, #dcebf7);
  box-shadow: 0 2px 12px rgba(89, 136, 160, 0.06);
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
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  align-content: start;
  align-self: start;
}

.home-interest {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 9px 10px;
  color: var(--home-navy);
  border: none;
  border-radius: 999px;
  background: var(--home-chip-surface, #eaf4fc);
  box-shadow: none;
  font-size: 0.78rem;
  font-weight: 660;
  min-width: 0;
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
  --home-surface: #24394b;
  --home-chip-surface: #30495c;
  --home-border: #40596b;
}


html[data-theme="dark"] .home-beyond-layout {
  background-color: #203345;
  background-image: url("/images/mountain-dark.png"), linear-gradient(125deg, #24394b, #1c3042);
  background-blend-mode: normal;
}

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
    background-size: 70% 23%, auto;
  }

  .home-interest-cloud {
    border-left: 0;
    padding-left: 0;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    padding-bottom: 90px;
  }

  .home-interest {
    padding: 7px 8px;
    gap: 5px;
    font-size: 0.72rem;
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
  opacity: 1;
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
html[data-theme="dark"] .home-card-art { opacity: 1; filter: none; }
html[data-theme="dark"] .home-seascape { opacity: .55; }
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
          <span class="home-research-tag">Delivery Systems</span>
          <span class="home-research-tag">Oral Vaccines</span>
          <span class="home-research-tag">Functional Feeds</span>
        </div>

            <img class="home-card-art" alt="" aria-hidden="true" src="/images/seafood.png">
      </article>

            <!-- Passive cooling -->

      <article class="home-research-item">

        <div class="home-research-header">
          <div class="home-research-number"><span class="home-research-index">02</span><span class="home-research-slash">/</span><h3 class="home-research-title">Passive Cooling Materials</h3></div>
        </div>

        <p class="home-research-text">
          Developing bio-based passive cooling materials that provide electricity-free
          temperature reduction for sustainable food preservation and
          cold-chain management.
        </p>

        <div class="home-research-tags">
          <span class="home-research-tag">Passive Cooling</span>
          <span class="home-research-tag">Food Packaging</span>
          <span class="home-research-tag">Food Preservation</span>
        </div>

            <img class="home-card-art" alt="" aria-hidden="true" src="/images/vegetables.png">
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
