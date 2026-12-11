<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Data Fetching ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (result.toLowerCase() === 'n/a' || !result) ? '' : result
}

const businessName = computed(() => cleanString(b.value?.title) || 'Zakir Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  return [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ')
})

// --- SEO & Metadata ---
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | ${businessCategory.value} in Karachi`
})

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in Karachi`,
  description: `Professional dental care services at ${businessName.value}. Visit us in Karachi for your oral health needs.`,
  ogTitle: `${businessName.value} | Dentist in Karachi`,
  ogDescription: `Visit ${businessName.value} for professional dental care. Located at ${businessAddress.value || 'Karachi'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- Form State ---
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  // Note: Recipient email is unavailable in JSON, showing manual alternative
  window.location.href = `mailto:?subject=${subject}&body=${body}`
  status.value = 'success'
}

const isMobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #e0f2fe; --brand-ink: #155e75;">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <span class="text-xl font-bold text-(--brand-ink)">{{ businessName }}</span>
        
        <div class="hidden md:flex gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
        </div>

        <UButton :to="`tel:${businessPhone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32">
        <div class="max-w-3xl">
          <h1 class="text-5xl lg:text-6xl font-extrabold tracking-tight mb-6 text-slate-900">
            Expert Dental Care in <span class="text-(--brand)">Karachi</span>
          </h1>
          <p class="text-xl text-slate-600 mb-10 text-pretty">
            Providing professional dental services for your oral health and smile. Book your appointment today.
          </p>
          <div class="flex flex-wrap gap-4">
            <UButton size="xl" to="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Request Appointment</UButton>
            <UButton size="xl" variant="outline" :to="`tel:${businessPhone}`">Call {{ businessPhone }}</UButton>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div>
              <h2 class="text-3xl font-bold mb-6">Quality Dental Healthcare</h2>
              <p class="text-lg text-slate-700 leading-relaxed">
                {{ businessName }} is dedicated to providing high-quality dental care to the community of Karachi. 
                We prioritize patient comfort and long-term oral health through personalized treatment plans.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <h3 class="font-semibold mb-4 text-(--brand-ink)">Clinic Details</h3>
              <ul class="space-y-4">
                <li class="flex gap-3">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                  <span>{{ businessAddress }}</span>
                </li>
                <li class="flex gap-3">
                  <UIcon name="i-lucide-phone" class="text-(--brand)" />
                  <span>{{ businessPhone }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold mb-12 text-center">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h3 class="text-xl font-semibold mb-4">Get in Touch</h3>
            <p class="text-slate-600 mb-6">
              Have questions or need to schedule an appointment? Fill out the form and we'll help you get started.
            </p>
          </div>
          <form @submit.prevent="handleSubmit" class="space-y-4 bg-white p-6 border rounded-lg">
            <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required maxlength="100" class="w-full border rounded p-2" autocomplete="name" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full border rounded p-2" autocomplete="email" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required maxlength="2000" rows="4" class="w-full border rounded p-2"></textarea>
            </div>
            <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" :disabled="status === 'sending'" class="w-full justify-center bg-(--brand)">
              {{ status === 'sending' ? 'Opening App...' : 'Send Email' }}
            </UButton>
            <p v-if="status === 'success'" class="text-sm text-green-600">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t bg-slate-50 text-center text-slate-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 pb-[env(safe-area-inset-bottom)] bg-white border-t flex gap-4">
      <UButton :to="`tel:${businessPhone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton to="#contact" variant="outline" class="flex-1 justify-center">Message</UButton>
    </div>
  </div>
</template>

<style>
/* Basic reset/global */
html { scroll-behavior: smooth; }
body { margin: 0; font-family: sans-serif; }
</style>
