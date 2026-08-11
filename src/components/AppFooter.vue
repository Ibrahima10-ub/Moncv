<script setup>
import { profile } from '../data/profile.js'

const year = new Date().getFullYear()
</script>

<template>
  <footer class="app-footer">
    <div class="container footer-inner">
      <p>© {{ year }} {{ profile.firstName }} {{ profile.lastName }}. Tous droits réservés.</p>
      <div class="footer-links">
        <a :href="`mailto:${profile.email}`">{{ profile.email }}</a>
        <span class="sep">·</span>
        <a :href="`tel:${profile.phone.replace(/\s+/g, '')}`">{{ profile.phone }}</a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.app-footer {
  border-top: 1px solid var(--border);
  padding: 28px 0;
}

.footer-inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  font-size: 13px;
  color: var(--text-dim);
}

.footer-links a {
  text-decoration: none;
  color: var(--text-dim);
}

.footer-links a:hover {
  color: var(--text);
}

.sep {
  margin: 0 8px;
}
</style>
