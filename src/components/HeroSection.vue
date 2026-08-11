<script setup>
import { profile } from '../data/profile.js'
import profilePhoto from '../assets/profile.jpg'
</script>

<template>
  <section id="profil" class="hero">
    <div class="hero-glow" aria-hidden="true"></div>
    <div class="container hero-grid">
      <div class="hero-photo-wrap">
        <div class="hero-photo card reveal">
          <img :src="profilePhoto" :alt="`${profile.firstName} ${profile.lastName}`" />
        </div>
      </div>

      <div class="hero-content reveal">
        <span class="badge">
          <span class="dot"></span>
          {{ profile.status }} · {{ profile.location }}
        </span>

        <h1 class="hero-title">
          {{ profile.firstName }} <span class="gradient-text">{{ profile.lastName }}</span>
        </h1>

        <p class="hero-role">{{ profile.title }}</p>
        <p class="hero-summary">{{ profile.summary }}</p>

        <ul class="hero-meta">
          <li>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" /><circle cx="12" cy="10" r="3" /></svg>
            <span>{{ profile.address }}</span>
          </li>
          <li>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" /></svg>
            <a :href="`tel:${profile.phone.replace(/\s+/g, '')}`">{{ profile.phone }}</a>
          </li>
          <li>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z" /><polyline points="22,6 12,13 2,6" /></svg>
            <a :href="`mailto:${profile.email}`">{{ profile.email }}</a>
          </li>
        </ul>

        <div class="hero-cta">
          <a href="#contact" class="btn btn-gradient">Me contacter</a>
          <a href="#cv" class="btn btn-ghost">Voir le CV</a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding-top: 64px;
  overflow: hidden;
}

.hero-glow {
  position: absolute;
  inset: -20% -10% auto -10%;
  height: 620px;
  background:
    radial-gradient(500px 300px at 15% 20%, rgba(34, 211, 238, 0.16), transparent 70%),
    radial-gradient(500px 320px at 85% 10%, rgba(139, 92, 246, 0.18), transparent 70%);
  pointer-events: none;
  z-index: 0;
}

.hero-grid {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 56px;
  align-items: center;
}

.hero-photo-wrap {
  display: flex;
  justify-content: center;
}

.hero-photo {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 1.05;
  border-radius: var(--radius-lg);
  background: linear-gradient(155deg, rgba(34, 211, 238, 0.14), rgba(139, 92, 246, 0.12));
  overflow: hidden;
  display: flex;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.hero-photo:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-glow);
}

.hero-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.hero-title {
  font-size: clamp(40px, 6vw, 68px);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1.05;
  color: var(--text);
  margin: 18px 0 6px;
}

.hero-role {
  font-size: clamp(17px, 2vw, 20px);
  font-weight: 600;
  color: var(--text-muted);
  margin-bottom: 16px;
}

.hero-summary {
  max-width: 620px;
  color: var(--text-muted);
  font-size: 16px;
  line-height: 1.65;
  margin-bottom: 26px;
}

.hero-meta {
  list-style: none;
  margin: 0 0 30px;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.hero-meta li {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: var(--text-muted);
}

.hero-meta svg {
  color: var(--accent-cyan);
  flex-shrink: 0;
}

.hero-meta a {
  text-decoration: none;
  color: inherit;
}

.hero-meta a:hover {
  color: var(--text);
}

.hero-cta {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.hero-cta a {
  text-decoration: none;
}

@media (max-width: 860px) {
  .hero-grid {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .hero-photo-wrap {
    max-width: 240px;
    margin: 0 auto;
  }

  .hero-meta {
    justify-content: center;
  }

  .hero-cta {
    justify-content: center;
  }
}
</style>
