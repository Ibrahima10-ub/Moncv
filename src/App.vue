<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import CvSection from './components/CvSection.vue'
import ContactSection from './components/ContactSection.vue'
import AppFooter from './components/AppFooter.vue'
import { profile } from './data/profile.js'

const pdfContent = ref(null)
const isExporting = ref(false)

let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.15, rootMargin: '0px 0px -60px 0px' }
  )

  document.querySelectorAll('.reveal').forEach((el) => observer.observe(el))
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
})

async function exportPdf() {
  if (isExporting.value || !pdfContent.value) return
  isExporting.value = true
  try {
    pdfContent.value.querySelectorAll('.reveal').forEach((el) => el.classList.add('is-visible'))
    const { default: html2pdf } = await import('html2pdf.js')
    const fileName = `CV_${profile.firstName}_${profile.lastName}`.replace(/\s+/g, '_') + '.pdf'
    await html2pdf()
      .set({
        margin: 10,
        filename: fileName,
        image: { type: 'jpeg', quality: 0.98 },
        html2canvas: { scale: 2, useCORS: true, backgroundColor: null },
        jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' },
        pagebreak: { mode: ['avoid-all', 'css', 'legacy'] },
      })
      .from(pdfContent.value)
      .save()
  } finally {
    isExporting.value = false
  }
}
</script>

<template>
  <AppHeader @export-pdf="exportPdf" />
  <main ref="pdfContent">
    <HeroSection />
    <CvSection />
  </main>
  <ContactSection />
  <AppFooter />
</template>
