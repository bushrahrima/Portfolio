<template>
  <div id="app">
    <NavbarSection />
    <main>
      <HeroSection />
      <AboutSection />
      <SkillsSection />
      <PortfolioSection />
      <ContactSection />
    </main>
  </div>
</template>

<script>
import NavbarSection from './components/Navbar.vue'
import HeroSection from './components/Hero.vue'
import AboutSection from './components/About.vue'
import SkillsSection from './components/Skills.vue'
import PortfolioSection from './components/Portfolio.vue'
import ContactSection from './components/Contact.vue'

export default {
  name: 'App',
  components: {
    NavbarSection,
    HeroSection,
    AboutSection,
    SkillsSection,
    PortfolioSection,
    ContactSection
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700;800&family=Outfit:wght@400;500;600;700&display=swap');

:root {
  --bg: #06090f;
  --surface: #0e141c;
  --surface-soft: #141b24;
  --text: #f7f8fb;
  --muted: #b5beca;
  --accent: #d4ed72;
  --accent-soft: #c2dc64;
  --line: #242d38;
  --shadow: 0 24px 48px rgba(0, 0, 0, 0.35);
  --radius-lg: 26px;
  --radius-md: 18px;
  --max: 1160px;
  --label-col: 260px;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: 'Outfit', sans-serif;
  color: var(--text);
  background:
    radial-gradient(circle at 78% 12%, rgba(63, 92, 140, 0.2), transparent 28%),
    radial-gradient(circle at 8% 8%, rgba(62, 83, 41, 0.16), transparent 25%),
    var(--bg);
  line-height: 1.6;
  overflow-x: hidden;
}

a {
  color: inherit;
  text-decoration: none;
}

#app {
  min-height: 100vh;
  isolation: isolate;
  overflow-x: clip;
}

.container {
  width: min(var(--max), calc(100% - 2.5rem));
  margin: 0 auto;
}

.section {
  padding: 6rem 0;
  border-top: 1px solid var(--line);
}

.section.no-divider {
  border-top: 0;
  padding-top: 5.2rem;
}

.section-title {
  margin: 0;
  font-family: 'Barlow Condensed', sans-serif;
  font-size: 4rem;
  text-transform: uppercase;
  letter-spacing: 0.02em;
  line-height: 0.98;
}

.section-lead {
  margin: 0.8rem 0 0;
  max-width: 700px;
  color: var(--muted);
  font-size: 1.05rem;
}

.pill-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.65rem;
  min-height: 54px;
  border-radius: 999px;
  border: 1px solid transparent;
  padding: 0.8rem 1.45rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.01em;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
}

.pill-btn:hover {
  transform: translateY(-2px);
}

.pill-btn.solid {
  color: #0b0f13;
  background: var(--accent);
}

.pill-btn.solid:hover {
  background: var(--accent-soft);
  box-shadow: 0 14px 24px rgba(212, 237, 114, 0.2);
}

.pill-btn.outline {
  color: var(--text);
  border-color: var(--line);
  background: rgba(255, 255, 255, 0.02);
}

.pill-btn.outline:hover {
  border-color: #3b4655;
  background: rgba(255, 255, 255, 0.04);
}

.circle-link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: 1px solid var(--line);
  background: rgba(255, 255, 255, 0.03);
  color: var(--accent);
  font-weight: 700;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.circle-link:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
}

@media (max-width: 1200px) {
  .section-title {
    font-size: 3.25rem;
  }
}

@media (max-width: 768px) {
  .container {
    width: min(var(--max), calc(100% - 1.4rem));
  }

  .section {
    padding: 4.5rem 0;
  }

  .section.no-divider {
    padding-top: 4rem;
  }

  .section-title {
    font-size: 2.4rem;
  }

  .section-lead {
    font-size: 1rem;
  }
}
</style>
