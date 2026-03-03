<template>
  <header class="nav-wrap">
    <nav class="container nav">
      <a class="logo" href="#home">Bushra</a>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="isOpen.toString()"
        aria-label="Toggle menu"
        @click="isOpen = !isOpen"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <ul class="links" :class="{ open: isOpen }">
        <li v-for="link in links" :key="link.id">
          <a :href="`#${link.id}`" @click="closeMenu">{{ link.label }}</a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script>
export default {
  name: 'NavbarSection',
  data() {
    return {
      isOpen: false,
      links: [
        { id: 'home', label: 'Home' },
        { id: 'about', label: 'About' },
        { id: 'skills', label: 'Skills' },
        { id: 'portfolio', label: 'Work' },
        { id: 'contact', label: 'Contact' }
      ]
    }
  },
  methods: {
    closeMenu() {
      this.isOpen = false
    }
  }
}
</script>

<style scoped>
.nav-wrap {
  position: sticky;
  top: 0;
  z-index: 40;
  backdrop-filter: blur(10px);
  background-color: rgba(6, 9, 15, 0.76);
  border-bottom: 1px solid var(--line);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 78px;
}

.logo {
  font-family: 'Barlow Condensed', sans-serif;
  font-size: 2rem;
  font-weight: 800;
  color: var(--text);
  text-transform: uppercase;
  letter-spacing: 0.03em;
}

.links {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.links a {
  position: relative;
  display: inline-flex;
  padding: 0.72rem 0.95rem;
  font-weight: 500;
  color: var(--muted);
  letter-spacing: 0.02em;
  transition: color 0.25s ease;
}

.links a::after {
  content: '';
  position: absolute;
  left: 1rem;
  right: 1rem;
  bottom: 0.44rem;
  height: 2px;
  border-radius: 99px;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.25s ease;
  background: var(--accent);
}

.links a:hover {
  color: #ffffff;
}

.links a:hover::after {
  transform: scaleX(1);
}

.menu-toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 42px;
  height: 42px;
  border: 0;
  border: 1px solid var(--line);
  border-radius: 11px;
  background: var(--surface);
  box-shadow: var(--shadow);
  cursor: pointer;
}

.menu-toggle span {
  display: block;
  width: 20px;
  height: 2px;
  margin: 0 auto;
  border-radius: 99px;
  background: #f0f3f8;
}

@media (max-width: 900px) {
  .menu-toggle {
    display: inline-flex;
  }

  .links {
    position: absolute;
    top: 77px;
    right: 1.2rem;
    left: 1.2rem;
    flex-direction: column;
    align-items: stretch;
    gap: 0.2rem;
    padding: 0.9rem;
    border: 1px solid var(--line);
    border-radius: var(--radius-md);
    background: #0f151f;
    box-shadow: var(--shadow);
    opacity: 0;
    pointer-events: none;
    transform: translateY(-8px);
    transition: all 0.25s ease;
  }

  .links.open {
    opacity: 1;
    pointer-events: auto;
    transform: translateY(0);
  }

  .links a {
    border-radius: 10px;
    padding: 0.84rem 0.9rem;
  }

  .links a:hover {
    background: rgba(255, 255, 255, 0.03);
  }

  .links a::after {
    display: none;
  }
}
</style>
