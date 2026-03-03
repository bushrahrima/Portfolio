<template>
  <section id="home" class="section no-divider hero">
    <div class="container hero-grid">
      <div class="hero-copy">
        <h1>Hi, I Am <br />Bushra Hossain Rema</h1>
        <h2>Creative Graphic Designer</h2>
        <p class="lead">
          I craft poster, branding, and social media visuals that balance creativity with clear
          communication and modern digital style.
        </p>

        <div class="actions">
          <a class="pill-btn solid" href="#contact">Contact Me</a>
          <a class="circle-link" href="#" aria-label="LinkedIn">in</a>
          <a class="circle-link" href="#" aria-label="GitHub">gh</a>
        </div>
      </div>

      <div class="hero-visual">
        <div class="passport-card">
          <img v-if="profileImage" class="passport-image" :src="profileImage" alt="Bushra profile photo" />
          <div v-else class="photo-placeholder">
            <p>Profile Photo</p>
            <span>Passport Size</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import bushraProfile from '@/assets/Bushra.jpeg'

export default {
  name: 'HeroSection',
  data() {
    return {
      profileImage: bushraProfile
    }
  }
}
</script>

<style scoped>
.hero {
  padding-top: 2.2rem;
  padding-bottom: 4.6rem;
}

.hero-grid {
  width: 100%;
  max-width: 1040px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: clamp(1.2rem, 3.2vw, 2.8rem);
  align-items: center;
}

.hero-copy {
  min-width: 0;
  max-width: 740px;
}

h1 {
  margin: 0;
  font-family: 'Barlow Condensed', sans-serif;
  font-size: 5rem;
  text-transform: uppercase;
  line-height: 0.9;
  letter-spacing: 0.015em;
  overflow-wrap: anywhere;
}

h2 {
  margin: 1.15rem 0 0.8rem;
  font-size: 1.35rem;
  color: var(--accent);
  font-weight: 600;
  letter-spacing: 0.01em;
}

.lead {
  margin: 0;
  max-width: 560px;
  color: var(--muted);
  font-size: 1.08rem;
  line-height: 1.75;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.72rem;
  margin-top: 2.15rem;
}

.hero-visual {
  min-width: 0;
}

.passport-card {
  width: clamp(185px, 22vw, 285px);
  aspect-ratio: 7 / 9;
  border-radius: 14px;
  border: 1px solid rgba(212, 237, 114, 0.36);
  overflow: hidden;
  background: rgba(6, 12, 20, 0.45);
  display: grid;
  place-items: center;
}

.passport-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.photo-placeholder {
  width: 100%;
  height: 100%;
  display: grid;
  place-items: center;
  align-content: center;
  text-align: center;
  gap: 0.15rem;
  background:
    radial-gradient(circle at 50% 16%, rgba(212, 237, 114, 0.16), transparent 40%),
    rgba(4, 8, 14, 0.2);
}

.photo-placeholder p {
  margin: 0;
  font-size: 1rem;
  font-weight: 600;
}

.photo-placeholder span {
  color: var(--muted);
  font-size: 0.83rem;
}

@media (max-width: 1360px) {
  h1 {
    font-size: 4.4rem;
  }
}

@media (max-width: 1200px) {
  .hero-grid {
    max-width: 980px;
    gap: 1.2rem;
  }

  h1 {
    font-size: 3.8rem;
  }
}

@media (max-width: 1100px) {
  .hero-grid {
    grid-template-columns: 1fr;
    gap: 1.4rem;
  }

  .hero-copy {
    max-width: 100%;
  }

  h1 {
    font-size: 3.3rem;
  }

  .hero-grid {
    max-width: 100%;
  }

  .passport-card {
    width: clamp(170px, 34vw, 250px);
  }
}

@media (max-width: 768px) {
  .hero {
    padding-top: 1.4rem;
    padding-bottom: 3.8rem;
  }

  h1 {
    font-size: 2.9rem;
  }

  h2 {
    font-size: 1.15rem;
  }

  .lead {
    font-size: 1rem;
  }

  .passport-card {
    width: clamp(155px, 46vw, 215px);
  }
}

@media (max-width: 560px) {
  h1 {
    font-size: 2.45rem;
  }

  .passport-card {
    width: min(205px, 58vw);
  }
}
</style>

