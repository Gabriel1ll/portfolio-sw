<template>
  <section id="home" class="hero">
    <div class="container">
      <div class="hero-content">
        <!-- Circular Profile Image -->
        <div class="profile-circle">
          <div class="circle-glow"></div>
          <div class="circle-content">
            <span class="initials">DD</span>
          </div>
        </div>

        <!-- Name and Title -->
        <div class="hero-text">
          <h1>DOUGLAS DEVID</h1>
          <p class="title">Data Sorcerer ✨</p>
          <p class="description">
            Cientista de dados apaixonado, com experiência em aprendizagem de máquina,
            análise de dados, e inteligência artificial. Transformo dados complexos em
            insights significativos que impulsionam decisões estratégicas e inovação.
          </p>

          <!-- CTA Button -->
          <button class="cta-button" @click="scrollToContact">Contato</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const scrollToContact = () => {
  const contactSection = document.getElementById('contact')
  if (contactSection) {
    contactSection.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding-top: 5rem;
  padding-bottom: 5rem;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

.hero-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 2rem;
}

.profile-circle {
  position: relative;
  width: 16rem;
  height: 16rem;
}

@media (min-width: 768px) {
  .profile-circle {
    width: 20rem;
    height: 20rem;
  }
}

.circle-glow {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), #0077cc);
  opacity: 0.2;
  filter: blur(3rem);
}

.circle-content {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 2px solid var(--accent);
  overflow: hidden;
  background: linear-gradient(135deg, #0077cc, #00d4ff);
  display: flex;
  align-items: center;
  justify-content: center;
}

.initials {
  font-size: 4rem;
  font-weight: bold;
  color: rgba(255, 255, 255, 0.3);
}

@media (min-width: 768px) {
  .initials {
    font-size: 5rem;
  }
}

.hero-text {
  max-width: 42rem;
}

.hero-text h1 {
  margin-bottom: 1rem;
  color: var(--foreground);
}

.title {
  font-size: 1.5rem;
  color: var(--accent);
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.description {
  font-size: 1rem;
  color: var(--secondary-foreground);
  line-height: 1.8;
  margin-bottom: 2rem;
}

@media (min-width: 768px) {
  .description {
    font-size: 1.125rem;
  }
}

.cta-button {
  background-color: var(--accent);
  color: var(--accent-foreground);
  padding: 1rem 2rem;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 0.5rem;
  transition: all 0.3s ease;
  transform: scale(1);
}

.cta-button:hover {
  background-color: #0099ff;
  transform: scale(1.05);
}

.cta-button:active {
  transform: scale(0.98);
}
</style>
