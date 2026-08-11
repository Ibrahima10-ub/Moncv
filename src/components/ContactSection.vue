<script setup>
import { reactive, ref } from 'vue'
import { profile } from '../data/profile.js'

const form = reactive({ name: '', email: '', message: '' })
const errors = reactive({ name: '', email: '', message: '' })
const status = ref('idle') // idle | success

function validate() {
  errors.name = form.name.trim() ? '' : 'Veuillez indiquer votre nom.'
  errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? '' : 'Adresse email invalide.'
  errors.message = form.message.trim().length >= 10 ? '' : 'Message trop court (10 caractères min).'
  return !errors.name && !errors.email && !errors.message
}

function handleSubmit() {
  status.value = 'idle'
  if (!validate()) return

  const subject = encodeURIComponent(`Contact portfolio — ${form.name}`)
  const body = encodeURIComponent(`${form.message}\n\n— ${form.name} (${form.email})`)
  window.location.href = `mailto:${profile.email}?subject=${subject}&body=${body}`

  status.value = 'success'
  form.name = ''
  form.email = ''
  form.message = ''
}
</script>

<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="card contact-card reveal">
        <div class="contact-header">
          <span class="eyebrow">Contact</span>
          <h2 class="section-heading">Travaillons ensemble</h2>
          <p class="contact-sub">
            Pour toute demande, utilisez le formulaire ci-dessous ou écrivez à
            <a :href="`mailto:${profile.email}`" class="gradient-text contact-email">{{ profile.email }}</a>
          </p>
        </div>

        <form class="contact-form" novalidate @submit.prevent="handleSubmit">
          <div class="field">
            <label for="name">Nom</label>
            <input id="name" v-model="form.name" type="text" placeholder="Votre nom" :class="{ invalid: errors.name }" />
            <span v-if="errors.name" class="error">{{ errors.name }}</span>
          </div>

          <div class="field">
            <label for="email">Email</label>
            <input id="email" v-model="form.email" type="email" placeholder="votre@email.com" :class="{ invalid: errors.email }" />
            <span v-if="errors.email" class="error">{{ errors.email }}</span>
          </div>

          <div class="field">
            <label for="message">Message</label>
            <textarea id="message" v-model="form.message" rows="5" placeholder="Votre message..." :class="{ invalid: errors.message }"></textarea>
            <span v-if="errors.message" class="error">{{ errors.message }}</span>
          </div>

          <button type="submit" class="btn btn-gradient submit-btn">
            Envoyer le message
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13" /><polygon points="22 2 15 22 11 13 2 9 22 2" /></svg>
          </button>

          <p v-if="status === 'success'" class="success-msg">
            Votre client mail va s'ouvrir pour envoyer le message. Merci de m'avoir contacté !
          </p>
        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-card {
  padding: 48px clamp(24px, 5vw, 64px);
  max-width: 720px;
  margin: 0 auto;
}

.contact-header {
  text-align: center;
  margin-bottom: 36px;
}

.contact-sub {
  margin-top: 12px;
  color: var(--text-muted);
  font-size: 15px;
}

.contact-email {
  text-decoration: none;
  font-weight: 600;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.field label {
  font-size: 13.5px;
  font-weight: 600;
  color: var(--text);
}

input,
textarea {
  font-family: inherit;
  font-size: 14.5px;
  color: var(--text);
  background: var(--input-bg);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 12px 14px;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
  resize: vertical;
}

input::placeholder,
textarea::placeholder {
  color: var(--text-dim);
}

input:focus,
textarea:focus {
  border-color: var(--accent-violet);
  box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.18);
}

input.invalid,
textarea.invalid {
  border-color: #f87171;
}

.error {
  font-size: 12.5px;
  color: #f87171;
}

.submit-btn {
  margin-top: 6px;
  padding: 13px 20px;
  font-size: 15px;
  align-self: flex-start;
}

.success-msg {
  font-size: 13.5px;
  color: var(--success);
  text-align: center;
}

@media (max-width: 560px) {
  .submit-btn {
    align-self: stretch;
  }
}
</style>
