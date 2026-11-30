---
title: 2. Is phone use connected?
toc: false
theme: [near-midnight, wide]
---

<article class="sleep-story">
  <header class="story-hero">
    <p class="story-kicker">Research question 2 · Social media and sleep</p>
    <h1>Phones vs. Sleep: Is Phone Use Connected?</h1>
    <p class="story-subtitle">Do students who spend more time on social media sleep less?</p>
    <p class="story-intro">Page 1 showed that most teenagers don’t get enough sleep. This analysis checks whether heavy social media use goes along with that, using the CDC’s 2025 Youth Risk Behavior Survey (YRBS) and a sample of individual students from a Kaggle survey.</p>
  </header>

  <aside class="finding-card" aria-labelledby="key-finding-title">
    <p class="finding-label" id="key-finding-title">Key finding</p>
    <p>Only <strong>20% of teens who check social media about once an hour or more sleep eight or more hours</strong>, compared with 37% of teens who don’t use it. About half of the heaviest users <strong>(51%) sleep six hours or less</strong>, compared with 38% of non-users.</p>
  </aside>

<script type="module" src="https://public.tableau.com/javascripts/api/tableau.embedding.3.latest.min.js"></script>

<div class="grid grid-cols-1">
  <tableau-viz id="tableau-social-media-sleep" class="fit-1000" src="https://public.tableau.com/views/PhonesvsSleep-SocialMediaandSleep/Dashboard1" toolbar="bottom" hide-tabs width="1000" height="827"></tableau-viz>
</div>

<script type="module">
const fitTableau = () => document.querySelectorAll("tableau-viz.fit-1000").forEach((v) => { v.style.zoom = Math.min(1, v.parentElement.clientWidth / 1000); });
fitTableau();
addEventListener("resize", fitTableau);
</script>

  <section class="story-section" aria-labelledby="trend-heading">
    <p class="section-label">Interpreting the pattern</p>
    <h2 id="trend-heading">What does the pattern reveal?</h2>
    <p>The clearest gap is between the lightest and the heaviest users. The middle groups are not perfectly smooth: students who use social media “about once a day” (32%) sleep enough slightly more often than those who use it “less than once a day” (30%). Individual students in the Kaggle sample point the same way: almost every student who uses social media six or more hours a day sleeps under the recommended seven hours.</p>
    <p class="transition">If heavy social media use goes along with short sleep, does that short sleep actually matter? Our next research question looks at mental health and grades.</p>
  </section>

  <section class="method-card" aria-labelledby="method-heading">
    <div class="method-heading">
      <p class="section-label">About the analysis</p>
      <h2 id="method-heading">Data and methodology</h2>
    </div>
    <dl class="method-grid">
      <div>
        <dt>Source</dt>
        <dd>CDC Youth Risk Behavior Survey (YRBS) 2025, 8,338 U.S. high school students, plus a 300-student sample of the Kaggle “Student Social Media &amp; Mental Health Impact” dataset.</dd>
      </div>
      <div>
        <dt>Measure</dt>
        <dd>The share of students sleeping eight or more hours, or six hours or less, by how often they use social media. Use the toggle to switch between the two, and the slider to highlight students who use social media about as much as you.</dd>
      </div>
      <div>
        <dt>Estimates</dt>
        <dd>Survey weights are applied so the CDC estimates represent U.S. high school students. The Kaggle data appears partly simulated, so it only illustrates the pattern for individual students.</dd>
      </div>
      <div>
        <dt>Limitations</dt>
        <dd>This shows a correlation, not causation: stress or homework could affect both. The CDC measures how often students check social media, while Kaggle measures hours per day, so the two are not directly comparable.</dd>
      </div>
    </dl>
  </section>
</article>

<style>
.sleep-story {
  --sleep-accent: #73c7d4;
  --sleep-accent-soft: rgba(115, 199, 212, 0.14);
  --sleep-border: rgba(255, 255, 255, 0.13);
  --sleep-surface: rgba(255, 255, 255, 0.045);
  width: min(100%, 1120px);
  margin: 0 auto;
  padding: clamp(1rem, 3vw, 2.5rem) 0 clamp(3rem, 7vw, 6rem);
}

.story-hero {
  max-width: 850px;
  padding: clamp(2.5rem, 7vw, 5.5rem) 0 clamp(2rem, 4vw, 3.5rem);
}

.story-kicker,
.section-label,
.finding-label {
  margin: 0 0 0.75rem;
  color: var(--sleep-accent);
  font-family: var(--sans-serif);
  font-size: 0.76rem;
  font-weight: 700;
  letter-spacing: 0.13em;
  line-height: 1.4;
  text-transform: uppercase;
}

.story-hero h1 {
  max-width: 900px;
  margin: 0;
  font-size: clamp(2.6rem, 7vw, 5.4rem);
  font-weight: 650;
  letter-spacing: -0.045em;
  line-height: 0.98;
}

.story-subtitle {
  margin: 1.4rem 0 0;
  color: var(--sleep-accent);
  font-family: var(--sans-serif);
  font-size: clamp(1.3rem, 3vw, 1.85rem);
  font-weight: 550;
  line-height: 1.3;
}

.story-intro {
  max-width: 760px;
  margin: 1.5rem 0 0;
  color: var(--theme-foreground-muted);
  font-size: clamp(1.04rem, 2vw, 1.18rem);
  line-height: 1.75;
}

.finding-card {
  position: relative;
  max-width: 940px;
  margin: 0 0 clamp(2rem, 5vw, 3.5rem);
  padding: clamp(1.4rem, 4vw, 2.25rem) clamp(1.4rem, 4vw, 2.5rem);
  overflow: hidden;
  border: 1px solid rgba(115, 199, 212, 0.35);
  border-left: 4px solid var(--sleep-accent);
  border-radius: 0.75rem;
  background: linear-gradient(120deg, var(--sleep-accent-soft), rgba(255, 255, 255, 0.025));
  box-shadow: 0 18px 55px rgba(0, 0, 0, 0.18);
}

.finding-card::after {
  position: absolute;
  top: -5rem;
  right: -4rem;
  width: 13rem;
  height: 13rem;
  border-radius: 50%;
  background: rgba(115, 199, 212, 0.08);
  content: "";
}

.finding-card p:last-child {
  position: relative;
  z-index: 1;
  max-width: 850px;
  margin: 0;
  font-size: clamp(1.1rem, 2.3vw, 1.42rem);
  line-height: 1.55;
}

.finding-card strong {
  color: var(--theme-foreground-focus);
  font-weight: 700;
}

.sleep-story > .grid {
  width: 100%;
  max-width: 1000px;
  height: 827px;
  margin: 0 auto clamp(3rem, 7vw, 5.5rem);
  overflow: hidden;
  border: 1px solid var(--sleep-border);
  border-radius: 0.65rem;
  background: #17191d;
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.24);
}

.sleep-story > .grid tableau-viz {
  width: 100%;
  height: 100%;
}

.story-section {
  max-width: 820px;
  margin: 0 0 clamp(3rem, 7vw, 5rem);
}

.story-section h2,
.method-card h2 {
  margin: 0 0 1rem;
  font-size: clamp(1.65rem, 4vw, 2.45rem);
  font-weight: 620;
  letter-spacing: -0.025em;
  line-height: 1.15;
}

.story-section > p:not(.section-label) {
  color: var(--theme-foreground-muted);
  font-size: 1.06rem;
  line-height: 1.75;
}

.transition {
  margin-top: 1.6rem;
  padding-left: 1.25rem;
  border-left: 2px solid var(--sleep-accent);
  color: var(--theme-foreground) !important;
  font-weight: 600;
}

.method-card {
  padding: clamp(1.4rem, 4vw, 2.25rem);
  border: 1px solid var(--sleep-border);
  border-radius: 0.75rem;
  background: var(--sleep-surface);
}

.method-heading {
  max-width: 760px;
}

.method-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0;
  margin: 1.75rem 0 0;
}

.method-grid > div {
  padding: 1.25rem 1.5rem 1.25rem 0;
  border-top: 1px solid var(--sleep-border);
}

.method-grid > div:nth-child(even) {
  padding-right: 0;
  padding-left: 1.5rem;
}

.method-grid dt {
  margin-bottom: 0.4rem;
  color: var(--sleep-accent);
  font-family: var(--sans-serif);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.method-grid dd {
  margin: 0;
  color: var(--theme-foreground-muted);
  font-size: 0.92rem;
  line-height: 1.6;
}

@media (max-width: 700px) {
  .sleep-story {
    padding-right: 0.15rem;
    padding-left: 0.15rem;
  }

  .story-hero {
    padding-top: 2.75rem;
  }

  .sleep-story > .grid {
    height: 727px;
    border-radius: 0.45rem;
  }

  .method-grid {
    grid-template-columns: 1fr;
  }

  .method-grid > div,
  .method-grid > div:nth-child(even) {
    padding: 1.1rem 0;
  }
}
</style>
