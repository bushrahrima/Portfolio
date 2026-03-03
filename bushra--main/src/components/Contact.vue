<template>
  <section id="contact" class="section">
    <div class="container contact-wrap">
      <div class="contact-copy">
        <h2 class="section-title">Let's Connect</h2>
        <p class="section-lead">
          Say hello at
          <a href="mailto:bushrarema@email.com">bushrarema@email.com</a>
        </p>
        <p class="section-lead">For more info, here's my resume.</p>

        <div class="socials">
          <a class="circle-link" href="#" aria-label="LinkedIn">in</a>
          <a class="circle-link" href="#" aria-label="GitHub">gh</a>
          <a class="circle-link" href="#" aria-label="X">x</a>
          <a class="circle-link" href="#" aria-label="Instagram">ig</a>
        </div>
      </div>

      <form class="contact-form" @submit.prevent="handleSubmit">
        <label for="name">Name</label>
        <input id="name" v-model="form.name" type="text" placeholder="Your name" required />

        <label for="email">Email</label>
        <input id="email" v-model="form.email" type="email" placeholder="your@email.com" required />

        <label for="subject">Subject</label>
        <input id="subject" v-model="form.subject" type="text" placeholder="Subject" required />

        <label for="message">Message</label>
        <textarea
          id="message"
          v-model="form.message"
          rows="5"
          placeholder="Write your message"
          required
        ></textarea>

        <button type="submit">Send Message</button>
        <p v-if="submitted" class="status">Thanks. Your message has been prepared successfully.</p>
      </form>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ContactSection',
  data() {
    return {
      submitted: false,
      form: {
        name: '',
        email: '',
        subject: '',
        message: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      this.submitted = true
      this.form = {
        name: '',
        email: '',
        subject: '',
        message: ''
      }
    }
  }
}
</script>

<style scoped>
.contact-wrap {
  display: grid;
  grid-template-columns: 0.92fr 1.08fr;
  gap: 2rem;
  align-items: start;
}

.contact-copy a {
  color: var(--accent);
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 4px;
}

.socials {
  margin-top: 1.3rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.66rem;
}

.contact-form {
  padding: 1.5rem;
  border: 1px solid var(--line);
  border-radius: var(--radius-md);
  background: rgba(255, 255, 255, 0.01);
  box-shadow: var(--shadow);
}

label {
  display: block;
  font-size: 0.95rem;
  font-weight: 500;
  margin-bottom: 0.45rem;
}

input,
textarea {
  width: 100%;
  margin-bottom: 1rem;
  border: 1px solid var(--line);
  border-radius: 11px;
  padding: 0.82rem 0.9rem;
  font-family: inherit;
  font-size: 1rem;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.03);
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

input:focus,
textarea:focus {
  outline: none;
  border-color: #5a687c;
  box-shadow: 0 0 0 3px rgba(90, 104, 124, 0.28);
}

button {
  border: 0;
  border-radius: 10px;
  padding: 0.82rem 1.35rem;
  font-weight: 700;
  color: #0b0f13;
  text-transform: uppercase;
  letter-spacing: 0.02em;
  background: var(--accent);
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 26px rgba(212, 237, 114, 0.24);
}

.status {
  margin-top: 0.9rem;
  color: var(--accent);
  font-weight: 600;
}

@media (max-width: 900px) {
  .contact-wrap {
    grid-template-columns: 1fr;
  }
}
</style>
