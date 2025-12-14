<template>
  <section id="projects" class="projects">
    <div class="container">
      <div class="section-header">
        <h2>PROJETOS</h2>
        <p class="subtitle">Meu Portfólio</p>
      </div>

      <!-- Filter Buttons -->
      <div class="filters">
        <button
          v-for="category in categories"
          :key="category"
          :class="['filter-btn', { active: selectedCategory === category }]"
          @click="selectedCategory = category"
        >
          {{ category }}
        </button>
      </div>

      <!-- Projects Grid -->
      <div class="projects-grid">
        <div v-for="project in filteredProjects" :key="project.id" class="project-card">
          <div class="project-image">
            <img :src="project.image" :alt="project.title" />
            <div class="overlay">
              <span class="icon">🔗</span>
            </div>
          </div>
          <div class="project-info">
            <h3>{{ project.title }}</h3>
            <p class="tags">{{ project.tags.join(' • ') }}</p>
            <div class="project-footer">
              <span class="category">{{ project.category }}</span>
              <div class="dot"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const selectedCategory = ref('All')

const categories = [
  'All',
  'Machine Learning',
  'NLP',
  'Power BI',
  'AI/LLMs',
  'Spatial Data Science',
]

const allProjects = [
  {
    id: 1,
    title: 'Project name/description',
    category: 'Machine Learning',
    tags: ['Workshop.com'],
    image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=500&h=300&fit=crop',
  },
  {
    id: 2,
    title: 'Project name/description',
    category: 'Web Design',
    tags: ['Web Design Usability Testing'],
    image: 'https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=500&h=300&fit=crop',
  },
  {
    id: 3,
    title: 'Educational Platform',
    category: 'Web Design',
    tags: ['Web Design Usability Testing'],
    image: 'https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=500&h=300&fit=crop',
  },
  {
    id: 4,
    title: 'Educational Platform',
    category: 'Web Design',
    tags: ['Web Design Usability Testing'],
    image: 'https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=500&h=300&fit=crop',
  },
  {
    id: 5,
    title: 'Educational Platform',
    category: 'Web Design',
    tags: ['Web Design Usability Testing'],
    image: 'https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=500&h=300&fit=crop',
  },
]

const filteredProjects = computed(() => {
  if (selectedCategory.value === 'All') {
    return allProjects
  }
  return allProjects.filter((p) => p.category === selectedCategory.value)
})
</script>

<style scoped>
.projects {
  padding: 5rem 0;
  background-color: rgba(26, 31, 58, 0.3);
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

.filters {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.75rem;
  margin-bottom: 3rem;
}

.filter-btn {
  padding: 0.5rem 1.5rem;
  border-radius: 9999px;
  font-weight: 600;
  transition: all 0.3s ease;
  background-color: var(--secondary);
  color: var(--foreground);
  border: 1px solid transparent;
}

.filter-btn.active {
  background-color: var(--accent);
  color: var(--accent-foreground);
}

.filter-btn:hover:not(.active) {
  border-color: var(--accent);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

@media (min-width: 1024px) {
  .projects-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.project-card {
  background-color: var(--background);
  border: 1px solid var(--border);
  border-radius: 0.5rem;
  overflow: hidden;
  transition: all 0.3s ease;
}

.project-card:hover {
  border-color: var(--accent);
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.2);
}

.project-image {
  position: relative;
  height: 12rem;
  overflow: hidden;
  background-color: var(--secondary);
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.project-card:hover .project-image img {
  transform: scale(1.1);
}

.overlay {
  position: absolute;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-card:hover .overlay {
  opacity: 1;
}

.overlay .icon {
  font-size: 2rem;
}

.project-info {
  padding: 1.5rem;
}

.project-info h3 {
  font-size: 1.125rem;
  margin-bottom: 0.5rem;
  color: var(--foreground);
}

.tags {
  font-size: 0.75rem;
  color: var(--secondary-foreground);
  margin-bottom: 1rem;
}

.project-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.category {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent);
}

.dot {
  width: 0.75rem;
  height: 0.75rem;
  border-radius: 50%;
  background-color: var(--accent);
}
</style>
