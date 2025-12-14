<template>
  <section id="services" class="services">
    <div class="container">
      <div class="section-header">
        <h2>O QUE EU FAÇO</h2>
        <p class="subtitle">Meus Serviços</p>
      </div>

      <div class="services-grid">
        <div v-for="service in services" :key="service.id" class="service-card">
          <div class="card-icon">
            <span>{{ service.icon }}</span>
          </div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    id: 1,
    icon: '📊',
    title: 'Data Analytics & Visualization',
    description:
      'Análises profundas e visualizações intuitivas que revelam padrões ocultos nos seus dados.',
  },
  {
    id: 2,
    icon: '📈',
    title: 'Predictive Analytics and Forecasting',
    description:
      'Modelos preditivos avançados que ajudam a antecipar tendências e tomar decisões informadas.',
  },
  {
    id: 3,
    icon: '💬',
    title: 'Natural Language Processing',
    description:
      'Processamento de texto inteligente para análise de sentimentos, classificação e extração de informações.',
  },
  {
    id: 4,
    icon: '🤖',
    title: 'AI Chatbots',
    description:
      'Chatbots inteligentes que entendem contexto e oferecem respostas precisas e úteis.',
  },
  {
    id: 5,
    icon: '⚡',
    title: 'Machine Learning',
    description:
      'Soluções de aprendizagem de máquina customizadas que se adaptam e melhoram com o tempo.',
  },
]
</script>

<style scoped>
.services {
  padding: 5rem 0;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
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

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

@media (min-width: 1024px) {
  .services-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.service-card {
  background-color: var(--card);
  border: 1px solid var(--border);
  border-radius: 0.5rem;
  padding: 2rem;
  transition: all 0.3s ease;
}

.service-card:hover {
  border-color: var(--accent);
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.2);
}

.card-icon {
  display: inline-flex;
  padding: 1rem;
  background-color: var(--secondary);
  border-radius: 0.5rem;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
  transition: background-color 0.3s ease;
}

.service-card:hover .card-icon {
  background-color: rgba(0, 212, 255, 0.2);
}

.service-card h3 {
  font-size: 1.25rem;
  margin-bottom: 1rem;
  color: var(--foreground);
}

.service-card p {
  font-size: 0.875rem;
  color: var(--secondary-foreground);
  line-height: 1.6;
}
</style>
