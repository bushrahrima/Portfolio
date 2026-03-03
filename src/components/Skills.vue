<template>
  <section id="skills" class="section">
    <div class="container skills-wrap">
      <h2 class="section-title">My Capabilities</h2>

      <div class="skills-content">
        <p class="section-lead">
          I am always looking to add more skills and build stronger creative + technical capability
          for real-world products and campaigns.
        </p>

        <div class="skills-grid">
          <div class="chip" v-for="skill in skills" :key="skill">{{ skill }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'SkillsSection',
  data() {
    return {
      skills: [
        'Poster Design',
        'Social Media Design',
        'Brand Identity',
        'Adobe Photoshop',
        'Adobe Illustrator',
        'Canva',
        'Figma',
        'Content Strategy',
        'Creative Direction'
      ]
    }
  }
}
</script>

<style scoped>
.skills-wrap {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 2rem;
  align-items: start;
}

.skills-content {
  max-width: 760px;
}

.skills-grid {
  margin-top: 1.9rem;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.8rem;
}

.chip {
  min-height: 66px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #313947;
  border-radius: 999px;
  padding: 0.75rem 1rem;
  text-align: center;
  font-weight: 600;
  transition: transform 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.chip:hover {
  transform: translateY(-3px);
  border-color: var(--accent);
  color: var(--accent);
}

@media (max-width: 900px) {
  .skills-wrap {
    grid-template-columns: 1fr;
    gap: 1.2rem;
  }

  .skills-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 560px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>
