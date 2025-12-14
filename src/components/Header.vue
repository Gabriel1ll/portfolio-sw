<template>
  <header class="header">
    <div class="container">
      <!-- Logo -->
      <div class="logo">
        <h1>Georgy</h1>
      </div>

      <!-- Navigation - Desktop -->
      <nav class="nav-desktop">
        <a
          v-for="item in navItems"
          :key="item.id"
          :href="`#${item.id}`"
          class="nav-link"
        >
          {{ item.label }}
        </a>
      </nav>

      <!-- Right Section -->
      <div class="header-right">
        <button class="theme-toggle" @click="toggleTheme" aria-label="Toggle theme">
          <span v-if="isDark" class="icon">☀️</span>
          <span v-else class="icon">🌙</span>
        </button>

        <!-- Mobile Menu Button -->
        <button class="mobile-menu-btn" @click="isMenuOpen = !isMenuOpen">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <nav v-if="isMenuOpen" class="nav-mobile">
      <a
        v-for="item in navItems"
        :key="item.id"
        :href="`#${item.id}`"
        class="nav-link-mobile"
        @click="isMenuOpen = false"
      >
        {{ item.label }}
      </a>
    </nav>
  </header>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const isMenuOpen = ref(false)
const isDark = ref(true)

const navItems = [
  { label: 'Home', id: 'home' },
  { label: 'About', id: 'about' },
  { label: 'Projects', id: 'projects' },
  { label: 'Services', id: 'services' },
  { label: 'Resume', id: 'resume' },
  { label: 'Contact Me', id: 'contact' },
]

const toggleTheme = () => {
  isDark.value = !isDark.value
  if (isDark.value) {
    document.body.classList.remove('light-theme')
  } else {
    document.body.classList.add('light-theme')
  }
}

onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'light') {
    isDark.value = false
    document.body.classList.add('light-theme')
  }
})
</script>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 50;
  background-color: rgba(10, 14, 39, 0.95);
  backdrop-filter: blur(4px);
  border-bottom: 1px solid var(--border);
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 1rem 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo h1 {
  font-size: 1.5rem;
  color: var(--foreground);
  margin: 0;
}

.nav-desktop {
  display: none;
  gap: 2rem;
  align-items: center;
}

@media (min-width: 768px) {
  .nav-desktop {
    display: flex;
  }
}

.nav-link {
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--foreground);
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: var(--accent);
}

.header-right {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.theme-toggle {
  padding: 0.5rem;
  border-radius: 0.5rem;
  background-color: var(--card);
  color: var(--accent);
  font-size: 1.25rem;
  transition: all 0.3s ease;
  cursor: pointer;
}

.theme-toggle:hover {
  background-color: var(--secondary);
}

.icon {
  display: inline-block;
}

.mobile-menu-btn {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  padding: 0.5rem;
  background-color: var(--card);
  border-radius: 0.5rem;
  cursor: pointer;
}

@media (min-width: 768px) {
  .mobile-menu-btn {
    display: none;
  }
}

.mobile-menu-btn span {
  width: 1.25rem;
  height: 0.15rem;
  background-color: var(--foreground);
  border-radius: 0.1rem;
  transition: all 0.3s ease;
}

.nav-mobile {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  background-color: var(--card);
  border-top: 1px solid var(--border);
  padding: 1rem 2rem;
}

.nav-link-mobile {
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--foreground);
  transition: color 0.3s ease;
}

.nav-link-mobile:hover {
  color: var(--accent);
}
</style>
