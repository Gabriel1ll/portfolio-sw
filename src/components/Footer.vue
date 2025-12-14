<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <!-- Copyright -->
        <div class="copyright">
          © {{ currentYear }} All rights reserved.
        </div>

        <!-- Social Links -->
        <div class="social-links">
          <a
            v-for="link in socialLinks"
            :key="link.label"
            :href="link.href"
            :aria-label="link.label"
            class="social-link"
          >
            {{ link.icon }}
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue'

const currentYear = ref(new Date().getFullYear())

const socialLinks = [
  {
    icon: '🔗',
    href: '#',
    label: 'LinkedIn',
  },
  {
    icon: '𝕏',
    href: '#',
    label: 'Twitter',
  },
  {
    icon: 'f',
    href: '#',
    label: 'Facebook',
  },
  {
    icon: '📷',
    href: '#',
    label: 'Instagram',
  },
]
</script>

<style scoped>
.footer {
  background-color: var(--card);
  border-top: 1px solid var(--border);
  padding: 2rem 0;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
  width: 100%;
}

.footer-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .footer-content {
    flex-direction: row;
  }
}

.copyright {
  font-size: 0.875rem;
  color: var(--secondary-foreground);
}

.social-links {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.social-link {
  padding: 0.5rem;
  border-radius: 0.5rem;
  background-color: var(--secondary);
  color: var(--foreground);
  font-size: 1.25rem;
  transition: all 0.3s ease;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
}

.social-link:hover {
  background-color: rgba(0, 212, 255, 0.2);
  color: var(--accent);
}
</style>
