<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="contact-content">
        <div class="section-header">
          <h2>ENTRE EM CONTATO</h2>
          <p class="subtitle">Vamos trabalhar juntos</p>
        </div>

        <!-- Contact Form -->
        <form @submit.prevent="handleSubmit" class="contact-form">
          <!-- Name Input -->
          <div class="form-group">
            <label for="name">Nome</label>
            <input
              id="name"
              v-model="formData.name"
              type="text"
              placeholder="example@email.com"
              required
            />
          </div>

          <!-- Email Input -->
          <div class="form-group">
            <label for="email">Email</label>
            <input
              id="email"
              v-model="formData.email"
              type="email"
              placeholder="Full name"
              required
            />
          </div>

          <!-- Service Select -->
          <div class="form-group">
            <label for="service">Service</label>
            <select id="service" v-model="formData.service" required>
              <option value="">Select a service</option>
              <option value="data-analytics">Data Analytics & Visualization</option>
              <option value="predictive">Predictive Analytics</option>
              <option value="nlp">Natural Language Processing</option>
              <option value="chatbot">AI Chatbots</option>
              <option value="ml">Machine Learning</option>
            </select>
          </div>

          <!-- Message Textarea -->
          <div class="form-group">
            <label for="message">Message</label>
            <textarea
              id="message"
              v-model="formData.message"
              placeholder="Your message here..."
              rows="6"
              required
            ></textarea>
          </div>

          <!-- Submit Button -->
          <button type="submit" class="submit-btn">Get in Touch</button>
        </form>

        <!-- Contact Info -->
        <div class="contact-info">
          <h3>Vamos Trabalhar Juntos -</h3>
          <div class="email-link">
            <span class="icon">✉️</span>
            <a href="mailto:douglas.devid@gmail.com">douglas.devid@gmail.com</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const formData = ref({
  name: '',
  email: '',
  service: '',
  message: '',
})

const handleSubmit = () => {
  console.log('Form submitted:', formData.value)
  // Reset form
  formData.value = {
    name: '',
    email: '',
    service: '',
    message: '',
  }
}
</script>

<style scoped>
.contact {
  padding: 5rem 0;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

.contact-content {
  max-width: 48rem;
  margin: 0 auto;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-header h2 {
  margin-bottom: 1rem;
  color: var(--foreground);
}

.subtitle {
  font-size: 0.875rem;
  color: var(--accent);
  font-weight: 600;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--foreground);
  margin-bottom: 0.5rem;
}

.form-group input,
.form-group textarea,
.form-group select {
  padding: 0.75rem 1rem;
  background-color: var(--card);
  border: 1px solid var(--border);
  border-radius: 0.5rem;
  color: var(--foreground);
  transition: all 0.3s ease;
  font-size: 1rem;
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: var(--secondary-foreground);
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(0, 212, 255, 0.1);
}

.form-group textarea {
  resize: none;
  font-family: inherit;
}

.submit-btn {
  width: 100%;
  padding: 0.75rem 2rem;
  background-color: var(--foreground);
  color: var(--background);
  font-size: 1rem;
  font-weight: 600;
  border-radius: 0.5rem;
  transition: all 0.3s ease;
  cursor: pointer;
}

.submit-btn:hover {
  background-color: var(--secondary-foreground);
}

.submit-btn:active {
  transform: scale(0.98);
}

.contact-info {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid var(--border);
}

.contact-info h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: var(--foreground);
}

.email-link {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.icon {
  font-size: 1.25rem;
}

.email-link a {
  color: var(--accent);
  font-weight: 600;
  transition: color 0.3s ease;
}

.email-link a:hover {
  color: #0099ff;
}
</style>
