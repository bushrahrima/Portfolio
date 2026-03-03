<template>
  <section id="portfolio" class="section">
    <div class="container">
      <h2 class="section-title">Featured Projects</h2>
      <p class="section-lead">
        Here are selected projects that highlight both software and AI-focused development work.
      </p>

      <div class="featured-list">
        <article class="feature-card" v-for="project in projects" :key="project.title">
          <div class="feature-image">
            <div class="image-slot" v-if="!project.image">
              <p>Project image placeholder</p>
              <span>Add image path in `Portfolio.vue`</span>
            </div>
            <img v-else :src="project.image" :alt="project.title" />
          </div>

          <div class="feature-content">
            <p class="tag">{{ project.type }}</p>
            <h3>{{ project.title }}</h3>
            <p class="desc">{{ project.description }}</p>

            <div class="project-info">
              <div class="row">
                <span>Year</span>
                <span>{{ project.year }}</span>
              </div>
              <div class="row">
                <span>Role</span>
                <span>{{ project.role }}</span>
              </div>
            </div>

            <div class="project-links">
              <a :href="project.liveDemo" target="_blank" rel="noopener">Live Demo</a>
              <a :href="project.github" target="_blank" rel="noopener">See On GitHub</a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script>
import routineFinderImage from '@/assets/1.png'
import abusiveLanguageImage from '@/assets/2.png'

export default {
  name: 'PortfolioSection',
  data() {
    return {
      projects: [
        {
          title: 'Routine Finder',
          type: 'OOP Project',
          description:
            'A routine management solution focused on organizing class and study schedules with clear object-oriented architecture.',
          year: '2025',
          role: 'OOP Developer',
          liveDemo: '#',
          github: '#',
          image: routineFinderImage
        },
        {
          title: 'Abusive and Inappropriate Language Detection System',
          type: 'AI Project',
          description:
            'An AI-based text analysis system that identifies abusive or inappropriate language and helps improve safer online communication.',
          year: '2026',
          role: 'AI/ML Developer',
          liveDemo: '#',
          github: '#',
          image: abusiveLanguageImage
        }
      ]
    }
  }
}
</script>

<style scoped>
.featured-list {
  margin-top: 2rem;
  display: grid;
  gap: 1.2rem;
}

.feature-card {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 1.3rem;
  border: 1px solid var(--line);
  border-radius: var(--radius-md);
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.02), rgba(255, 255, 255, 0.01));
  padding: 1rem;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.feature-card:hover {
  transform: translateY(-3px);
  border-color: #364154;
}

.feature-image {
  width: 100%;
  aspect-ratio: 3 / 2;
  border-radius: 14px;
  overflow: hidden;
  background: #161d27;
}

.image-slot {
  width: 100%;
  height: 100%;
  border: 1px dashed rgba(212, 237, 114, 0.5);
  border-radius: 14px;
  display: grid;
  align-content: center;
  justify-items: center;
  text-align: center;
  gap: 0.35rem;
  background:
    linear-gradient(140deg, rgba(42, 56, 79, 0.6), rgba(24, 35, 50, 0.8)),
    #151d27;
}

.image-slot p {
  margin: 0;
  font-weight: 600;
  font-size: 1.05rem;
}

.image-slot span {
  color: var(--muted);
  font-size: 0.9rem;
}

.feature-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  background: #111722;
}

.feature-content {
  padding: 0.35rem 0.2rem;
}

.tag {
  margin: 0;
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.75rem;
  font-weight: 700;
}

.feature-content h3 {
  margin: 0.42rem 0 0;
  font-size: clamp(1.45rem, 2.8vw, 2.2rem);
  line-height: 1.2;
}

.desc {
  margin: 0.95rem 0 0;
  color: var(--muted);
  line-height: 1.7;
}

.project-info {
  margin-top: 1rem;
  border-top: 1px solid var(--line);
}

.row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.8rem 0;
  border-bottom: 1px solid var(--line);
}

.row span:first-child {
  color: var(--muted);
}

.project-links {
  margin-top: 1rem;
  display: flex;
  flex-wrap: wrap;
  gap: 1.2rem;
}

.project-links a {
  font-weight: 700;
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.02em;
  border-bottom: 1px solid currentColor;
  transition: color 0.2s ease;
}

.project-links a:hover {
  color: var(--accent-soft);
}

@media (max-width: 992px) {
  .feature-card {
    grid-template-columns: 1fr;
  }
}
</style>

