<script setup>
import { skills, languages, experience, education, certifications, softSkills } from '../data/profile.js'
</script>

<template>
  <section id="cv" class="cv">
    <div class="container">
      <div class="cv-header">
        <span class="eyebrow">Parcours</span>
        <h2 class="section-heading">Curriculum Vitae</h2>
      </div>

      <div class="cv-columns">
        <div class="cv-col">
          <div class="card cv-card reveal">
            <h3 class="cv-card-title">
              <span class="icon-badge">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3" /><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" /></svg>
              </span>
              Compétences techniques
            </h3>

            <ul class="skill-list">
              <li v-for="skill in skills" :key="skill.name" class="skill-item">
                <div class="skill-row">
                  <span class="skill-name">{{ skill.name }}</span>
                  <span class="skill-level">{{ skill.level }}%</span>
                </div>
                <div class="skill-bar">
                  <span class="skill-bar-fill" :style="{ width: skill.level + '%' }"></span>
                </div>
              </li>
            </ul>

            <div class="cv-subblock">
              <h4>Langues</h4>
              <p class="languages-line">
                <template v-for="(lang, i) in languages" :key="lang.name">
                  <span>{{ lang.name }} ({{ lang.level }})</span>
                  <span v-if="i < languages.length - 1" class="dash"> — </span>
                </template>
              </p>
            </div>
          </div>

          <div class="card cv-card reveal">
            <h3 class="cv-card-title">
              <span class="icon-badge">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z" /><path d="M6 12v5c0 1.66 3 3 6 3s6-1.34 6-3v-5" /></svg>
              </span>
              Éducation
            </h3>

            <ul class="timeline">
              <li v-for="item in education" :key="item.school" class="timeline-item">
                <span class="timeline-dot"></span>
                <div class="timeline-content">
                  <span class="timeline-period">{{ item.period }}</span>
                  <p class="timeline-title">{{ item.school }}</p>
                </div>
              </li>
            </ul>

            <div class="cv-subblock">
              <h4>Certifications</h4>
              <ul class="cert-list">
                <li v-for="cert in certifications" :key="cert.name">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="6" /><path d="M15.5 13.5 17 22l-5-3-5 3 1.5-8.5" /></svg>
                  <span>{{ cert.name }} ({{ cert.year }})</span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <div class="cv-col">
          <div class="card cv-card reveal">
            <h3 class="cv-card-title">
              <span class="icon-badge">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2" /><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16" /></svg>
              </span>
              Expérience
            </h3>

            <ul class="timeline">
              <li v-for="job in experience" :key="job.title" class="timeline-item">
                <span class="timeline-dot"></span>
                <div class="timeline-content">
                  <p class="timeline-title">{{ job.title }}</p>
                  <span class="timeline-period">{{ job.period }}</span>
                  <ul class="timeline-points">
                    <li v-for="point in job.points" :key="point">{{ point }}</li>
                  </ul>
                </div>
              </li>
            </ul>
          </div>

          <div class="card cv-card reveal">
            <h3 class="cv-card-title">
              <span class="icon-badge">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2" /><circle cx="9" cy="7" r="4" /><path d="M23 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75" /></svg>
              </span>
              Compétences comportementales
            </h3>

            <ul class="soft-list">
              <li v-for="item in softSkills" :key="item">
                <span class="soft-dot"></span>
                {{ item }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cv-header {
  text-align: center;
  margin-bottom: 44px;
}

.cv-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  align-items: start;
}

.cv-col {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.cv-card {
  padding: 28px 30px;
}

.cv-card-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 17px;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 22px;
}

.icon-badge {
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  border-radius: 9px;
  background: linear-gradient(155deg, rgba(34, 211, 238, 0.16), rgba(139, 92, 246, 0.16));
  color: var(--accent-cyan);
  flex-shrink: 0;
}

.skill-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.skill-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 7px;
  gap: 12px;
}

.skill-name {
  font-size: 14px;
  color: var(--text-muted);
}

.skill-level {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-dim);
  flex-shrink: 0;
}

.skill-bar {
  height: 6px;
  border-radius: 999px;
  background: var(--surface-hover);
  overflow: hidden;
}

.skill-bar-fill {
  display: block;
  height: 100%;
  border-radius: 999px;
  background: var(--accent-gradient);
  transform-origin: left;
  animation: grow-bar 1s ease forwards;
}

@keyframes grow-bar {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}

.cv-subblock {
  margin-top: 24px;
  padding-top: 20px;
  border-top: 1px solid var(--border);
}

.cv-subblock h4 {
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--text-dim);
  margin-bottom: 10px;
}

.languages-line {
  font-size: 14px;
  color: var(--text-muted);
}

.dash {
  color: var(--text-dim);
}

.cert-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.cert-list li {
  display: flex;
  align-items: center;
  gap: 9px;
  font-size: 14px;
  color: var(--text-muted);
}

.cert-list svg {
  color: var(--accent-violet);
  flex-shrink: 0;
}

.timeline {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.timeline-item {
  position: relative;
  padding-left: 22px;
}

.timeline-item::before {
  content: '';
  position: absolute;
  left: 4px;
  top: 6px;
  bottom: -24px;
  width: 1px;
  background: var(--border);
}

.timeline-item:last-child::before {
  display: none;
}

.timeline-dot {
  position: absolute;
  left: 0;
  top: 5px;
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--accent-gradient);
}

.timeline-period {
  display: inline-block;
  font-size: 12.5px;
  font-weight: 600;
  color: var(--accent-cyan);
  margin-bottom: 4px;
}

.timeline-title {
  font-size: 15px;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 2px;
}

.timeline-points {
  margin: 10px 0 0;
  padding-left: 18px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.timeline-points li {
  font-size: 13.5px;
  color: var(--text-muted);
  line-height: 1.55;
}

.soft-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.soft-list li {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 14.5px;
  color: var(--text-muted);
  line-height: 1.5;
}

.soft-dot {
  flex-shrink: 0;
  margin-top: 6px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--accent-gradient);
}

@media (max-width: 860px) {
  .cv-columns {
    grid-template-columns: 1fr;
  }
}
</style>
