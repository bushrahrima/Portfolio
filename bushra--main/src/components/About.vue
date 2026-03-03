<template>
  <section id="about" class="section">
    <div class="container about">
      <h2 class="section-title">About Me</h2>

      <div class="content">
        <p class="headline">
          I am a creative designer with software engineering insight and a strong focus on modern
          visual storytelling.
        </p>
        <p class="section-lead">
          I work on poster design, software engineer style problem solving, and social media design
          to create visuals that are both aesthetic and purposeful. I enjoy turning complex ideas
          into simple and engaging design systems.
        </p>

        <div class="actions">
          <a class="pill-btn solid" href="#contact">My Resume</a>
          <a class="circle-link" href="#" aria-label="LinkedIn">in</a>
          <a class="circle-link" href="#" aria-label="GitHub">gh</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutSection'
}
</script>

<style scoped>
.about {
  display: grid;
  grid-template-columns: var(--label-col) minmax(0, 1fr);
  gap: 1.8rem;
  align-items: start;
}

.content {
  min-width: 0;
  max-width: 760px;
}

.headline {
  margin: 0;
  font-size: 2.95rem;
  line-height: 1.18;
  color: #ffffff;
}

.section-lead {
  margin-top: 1.2rem;
  line-height: 1.75;
}

.actions {
  margin-top: 1.8rem;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
}

@media (max-width: 1100px) {
  .about {
    grid-template-columns: 1fr;
    gap: 1.2rem;
  }

  .headline {
    font-size: 2.3rem;
  }
}

@media (max-width: 768px) {
  .headline {
    font-size: 1.9rem;
  }
}
</style>
