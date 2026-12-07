

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Single data source fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded Business Data Fallback
const fallbackData = {
  longitude: 66.9235753,
  latitude: 24.8703693,
  longtitude: 66.9235753,
  title: "Zakir Dental Clinic",
  category: "Dentist",
  categories: ["Dentist"],
  address: "VWCF+4CW Zakir Dental Clinic, Hawks Bay Rd, Mauripur Kemari Town, Karachi, 75620, Pakistan",
  phone: "+92 301 2629609",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Zakir+Dental+Clinic/data=!4m7!3m6!1s0x3eb31466c2cbfad3:0x75bc5c69b0addcfa!8m2!3d24.8703693!4d66.9235753!16s%2Fg%2F11xrv6wcq!19sChIJ0_rLwmYUsz4R-tytsGlcvHU?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    borough: "Mauripur Kemari Town",
    street: "VWCF+4CW, Hawks Bay Rd",
    city: "Karachi",
    postal_code: "75620",
    state: "",
    country: "PK"
  }
}

// Unified reactive business data accessor
const b = computed(() => live.value || fallbackData)

// Helper functions for data safety
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return !result || result.toLowerCase() === 'n/a' ? '' : result
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Computed properties for reliable facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Zakir Dental Clinic')
const categoryName = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || 'Dentist')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const telUri = computed(() => phoneNumber.value ? `tel:${phoneNumber.value.replace(/\s+/g, '')}` : '')

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mauripur Kemari Town')
const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Hawks Bay Rd')
const fullAddress = computed(() => cleanString(b.value?.address) || `${street.value}, ${borough.value}, ${city.value}`)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapsUrl = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink.startsWith('http://') || directLink.startsWith('https://')) {
    return directLink
  }
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps?q=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapIframeSrc = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  return ''
})

// Current Copyright Year
const currentYear = new Date().getFullYear()

// SEO Metadata
const pageTitle = computed(() => `${businessTitle.value} | ${categoryName.value} in ${city.value}`)
const pageDescription = computed(() => 
  `${businessTitle.value} offers dedicated dental care services located on ${street.value}, ${borough.value}, ${city.value}. Contact us for consultations and dental inquiries.`
)

useSeoMeta({
  title: pageTitle.value,
  description: pageDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDescription.value
})

// Mandatory Open Graph Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org LocalBusiness Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value,
      addressLocality: city.value,
      addressRegion: borough.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    telephone: phoneNumber.value || undefined,
    url: mapsUrl.value,
    geo: (lat.value !== null && lng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined
  })
])

// Mobile Menu Navigation State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form Reactive State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = form.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
    isValid = false
  }

  const trimmedEmail = form.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email must be 254 characters or less.'
    isValid = false
  }

  const trimmedMessage = form.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Message content is required.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
    isValid = false
  }

  return isValid
}

function handleSubmit() {
  // Honeypot anti-spam check
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your enquiry. We will review your request.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before sending.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'contact@zakirdentalclinic.local' // Fallback mailto recipient
  const subject = `Enquiry from ${form.value.name.trim()} via Website`
  
  let bodyContent = `Name: ${form.value.name.trim()}\n`
  bodyContent += `Email: ${form.value.email.trim()}\n`
  if (form.value.phone.trim()) {
    bodyContent += `Phone: ${form.value.phone.trim()}\n`
  }
  bodyContent += `\nMessage:\n${form.value.message.trim()}`

  const mailtoUrl = `mailto:${recipientEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyContent)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client has been opened. If your email app did not open automatically, please reach us directly by phone or at ${phoneNumber.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to launch default email app. Please call us directly.'
  }
}
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-sky-100 selection:text-sky-900"
    style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;"
  >
    <!-- Skip to main content link for accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-semibold focus:shadow-md focus:rounded-md focus:outline-2 focus:outline-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand Logo / Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand-soft) border border-sky-200/60 flex items-center justify-center text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200">
            <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand-dark) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs font-medium text-slate-500 flex items-center gap-1">
              <UIcon name="i-lucide-map-pin" class="size-3 text-(--brand)" aria-hidden="true" />
              {{ borough }}, {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a 
            href="#about" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md"
          >
            About Clinic
          </a>
          <a 
            href="#services" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md"
          >
            Dental Services
          </a>
          <a 
            href="#location" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md"
          >
            Location & Map
          </a>
          <a 
            href="#contact" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors py-2 focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md"
          >
            Contact
          </a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            v-if="phoneNumber"
            :href="telUri"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all shadow-xs focus:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call Clinic</span>
          </a>
          <a 
            href="#contact"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-(--brand-ink) bg-(--brand-soft) hover:bg-sky-100 transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand)"
          >
            <span>Send Message</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden size-11 flex items-center justify-center rounded-xl border border-slate-200 text-slate-700 hover:bg-slate-100 focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>

      </div>

      <!-- Mobile Navigation Drawer -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMobileMenuOpen" 
          id="mobile-menu" 
          class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 shadow-lg"
        >
          <nav class="flex flex-col gap-3">
            <a 
              href="#about" 
              class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-dark)"
              @click="closeMobileMenu"
            >
              About Clinic
            </a>
            <a 
              href="#services" 
              class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-dark)"
              @click="closeMobileMenu"
            >
              Dental Services
            </a>
            <a 
              href="#location" 
              class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-dark)"
              @click="closeMobileMenu"
            >
              Location & Map
            </a>
            <a 
              href="#contact" 
              class="px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-dark)"
              @click="closeMobileMenu"
            >
              Contact
            </a>

            <div class="mt-2 pt-3 border-t border-slate-100 flex flex-col gap-2">
              <a 
                v-if="phoneNumber"
                :href="telUri"
                class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)"
                @click="closeMobileMenu"
              >
                <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                <span>Call {{ phoneNumber }}</span>
              </a>
              <a 
                href="#contact"
                class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-base font-semibold text-(--brand-ink) bg-(--brand-soft)"
                @click="closeMobileMenu"
              >
                <span>Inquire Online</span>
              </a>
            </div>
          </nav>
        </div>
      </Transition>
    </header>

    <!-- Main Content Area -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-sky-50/80 via-white to-slate-50 pt-12 pb-20 lg:pt-20 lg:pb-28 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl">
            
            <!-- Category Badge -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-sky-200/80 shadow-xs mb-6 text-xs font-semibold text-(--brand-ink)">
              <UIcon name="i-lucide-sparkles" class="size-3.5 text-(--brand)" aria-hidden="true" />
              <span>Dental Care Services in {{ city }}</span>
            </div>

            <!-- Main Heading H1 -->
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-[1.15]">
              {{ businessTitle }}
            </h1>

            <!-- Supporting Statement -->
            <p class="mt-6 text-lg sm:text-xl text-slate-600 text-pretty leading-relaxed">
              Professional oral health consultations and dental care services serving patients in {{ borough }} and surrounding {{ city }} areas.
            </p>

            <!-- Key Fact Pills -->
            <div class="mt-8 flex flex-wrap items-center gap-3 text-sm font-medium text-slate-700">
              <div class="flex items-center gap-2 px-3.5 py-2 rounded-lg bg-white border border-slate-200/80 shadow-2xs">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" aria-hidden="true" />
                <span>{{ street }}, {{ borough }}</span>
              </div>
              <div class="flex items-center gap-2 px-3.5 py-2 rounded-lg bg-white border border-slate-200/80 shadow-2xs">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" aria-hidden="true" />
                <span>Quality Clinical Standards</span>
              </div>
            </div>

            <!-- Hero Action CTAs -->
            <div class="mt-10 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
              <a 
                v-if="phoneNumber"
                :href="telUri"
                class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.99] transition-all shadow-md focus:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                <span>Call {{ phoneNumber }}</span>
              </a>
              <a 
                href="#contact"
                class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl text-base font-bold text-(--brand-ink) bg-(--brand-soft) hover:bg-sky-100 border border-sky-200/60 transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-(--brand)"
              >
                <span>Send Direct Enquiry</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
              </a>
            </div>

          </div>
        </div>

        <!-- Decorative background shapes -->
        <div class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-1/3 size-[500px] rounded-full bg-sky-100/50 blur-3xl -z-0 pointer-events-none motion-reduce:hidden" aria-hidden="true"></div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 text-center sm:text-left">
            
            <div class="flex items-center justify-center sm:justify-start gap-4 p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Practice Area</div>
                <div class="text-base font-bold text-slate-900">{{ categoryName }} Practice</div>
              </div>
            </div>

            <div class="flex items-center justify-center sm:justify-start gap-4 p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Location</div>
                <div class="text-base font-bold text-slate-900">{{ borough }}, {{ city }}</div>
              </div>
            </div>

            <div class="flex items-center justify-center sm:justify-start gap-4 p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Direct Contact</div>
                <div class="text-base font-bold text-slate-900">{{ phoneNumber || 'Phone Available' }}</div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Text Content -->
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-4">
                About {{ businessTitle }}
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Patient-focused dental care in Mauripur Kemari Town
              </h2>
              <p class="mt-6 text-base sm:text-lg text-slate-600 leading-relaxed">
                Zakir Dental Clinic serves the local community in {{ city }} with dedicated oral health consultations and general dental treatments. Located along Hawks Bay Road, we provide accessible clinical services for individuals and families.
              </p>
              
              <div class="mt-8 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Hygiene First</h3>
                    <p class="text-xs text-slate-600 mt-1">Focusing on standard clinical cleanliness and patient safety.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle2" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Local Accessibility</h3>
                    <p class="text-xs text-slate-600 mt-1">Conveniently situated on Hawks Bay Road for nearby residents.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Informational Panel -->
            <div class="lg:col-span-5 bg-linear-to-br from-slate-900 to-slate-800 text-white rounded-2xl p-8 shadow-xl relative overflow-hidden">
              <div class="relative z-10">
                <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-sky-400 mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-7" />
                </div>
                <h3 class="text-xl font-bold">Inquiries & Consultations</h3>
                <p class="mt-3 text-sm text-slate-300 leading-relaxed">
                  Have questions regarding dental checkups, appointments, or clinic location details? Reach out to us directly by phone or submit an inquiry.
                </p>
                <div class="mt-6 pt-6 border-t border-slate-700/80 flex flex-col gap-3">
                  <div class="flex items-center gap-3 text-sm text-slate-200">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-sky-400 shrink-0" />
                    <span>{{ fullAddress }}</span>
                  </div>
                  <div v-if="phoneNumber" class="flex items-center gap-3 text-sm text-slate-200">
                    <UIcon name="i-lucide-phone" class="size-4 text-sky-400 shrink-0" />
                    <span>{{ phoneNumber }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-3">
              Oral Health Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Dental Care Offerings
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Providing core dental checkups, consultations, and preventative guidance tailored to your health needs.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Consultations</h3>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Comprehensive mouth and tooth examination to assess oral health conditions and advise on proper care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dentistry</h3>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Routine preventive care, tooth scaling, cleaning guidance, and primary treatment for common oral discomforts.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow md:col-span-2 lg:col-span-1">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Patient Guidance</h3>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed">
                Personalized advice on home oral hygiene, cavity prevention, and maintaining strong teeth and healthy gums.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-linear-to-r from-(--brand-ink) to-sky-900 text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-8">
          <div>
            <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">
              Need a dental consultation in Karachi?
            </h2>
            <p class="mt-2 text-sky-100 text-sm sm:text-base">
              Call {{ businessTitle }} directly or leave a message for clinic directions and information.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-4 shrink-0">
            <a 
              v-if="phoneNumber"
              :href="telUri"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl text-sm font-bold text-slate-900 bg-white hover:bg-sky-50 transition-colors shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>Call Now</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl text-sm font-bold text-white bg-white/10 hover:bg-white/20 border border-white/20 transition-colors"
            >
              <span>Contact Form</span>
            </a>
          </div>
        </div>
      </section>

      <!-- LOCATION & CONTACT SECTION -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-3">
              Visit & Contact
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Clinic Location & Map
            </h2>
            <p class="mt-4 text-base text-slate-600">
              Find us on Hawks Bay Road in Mauripur Kemari Town, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Map & Address Column -->
            <div class="lg:col-span-6 flex flex-col gap-6">
              
              <!-- Map Embed -->
              <div class="bg-slate-100 rounded-2xl border border-slate-200 overflow-hidden shadow-2xs h-80 relative">
                <iframe
                  v-if="mapIframeSrc"
                  :src="mapIframeSrc"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location of Zakir Dental Clinic"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500">
                  <UIcon name="i-lucide-map-pin" class="size-10 text-(--brand) mb-2" />
                  <p class="text-sm font-medium">{{ fullAddress }}</p>
                </div>
              </div>

              <!-- Address Details Card -->
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 flex flex-col gap-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 mt-0.5">{{ fullAddress }}</p>
                  </div>
                </div>

                <div v-if="phoneNumber" class="flex items-start gap-3 pt-3 border-t border-slate-200/60">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Telephone</h3>
                    <a :href="telUri" class="text-sm font-semibold text-(--brand-dark) hover:underline mt-0.5 inline-block">
                      {{ phoneNumber }}
                    </a>
                  </div>
                </div>

                <div class="pt-3 border-t border-slate-200/60">
                  <a 
                    :href="mapsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) hover:underline"
                  >
                    <span>Open in Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-3.5" />
                  </a>
                </div>
              </div>

            </div>

            <!-- Contact Form Column -->
            <div id="contact" class="lg:col-span-6 scroll-mt-24">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
                
                <h3 class="text-2xl font-bold text-slate-900">Send an Enquiry</h3>
                <p class="mt-2 text-sm text-slate-600">
                  Fill out the details below to open your email application with a prepared message.
                </p>

                <!-- Feedback Message -->
                <div 
                  v-if="formFeedbackMessage" 
                  class="mt-6 p-4 rounded-xl text-sm flex items-start gap-3"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-amber-50 text-amber-800 border border-amber-200'"
                  aria-live="polite"
                >
                  <UIcon 
                    :name="formStatus === 'success' ? 'i-lucide-check-circle2' : 'i-lucide-alert-circle'" 
                    class="size-5 shrink-0 mt-0.5" 
                  />
                  <span>{{ formFeedbackMessage }}</span>
                </div>

                <form @submit.prevent="handleSubmit" class="mt-6 space-y-4" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website">Website</label>
                    <input 
                      type="text" 
                      id="website" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-700">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="form-name" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="mt-1.5 block w-full rounded-xl border border-slate-300 px-4 py-3 text-sm text-slate-900 shadow-2xs focus:border-(--brand) focus:outline-none focus:ring-2 focus:ring-(--brand)/20"
                      placeholder="Your name"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email -->
                  <div>
                    <label for="form-email" class="block text-sm font-semibold text-slate-700">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="form-email" 
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="mt-1.5 block w-full rounded-xl border border-slate-300 px-4 py-3 text-sm text-slate-900 shadow-2xs focus:border-(--brand) focus:outline-none focus:ring-2 focus:ring-(--brand)/20"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone -->
                  <div>
                    <label for="form-phone" class="block text-sm font-semibold text-slate-700">
                      Phone Number <span class="text-xs font-normal text-slate-500">(Optional)</span>
                    </label>
                    <input 
                      type="tel" 
                      id="form-phone" 
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="mt-1.5 block w-full rounded-xl border border-slate-300 px-4 py-3 text-sm text-slate-900 shadow-2xs focus:border-(--brand) focus:outline-none focus:ring-2 focus:ring-(--brand)/20"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="form-message" class="block text-sm font-semibold text-slate-700">
                      Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="form-message" 
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      class="mt-1.5 block w-full rounded-xl border border-slate-300 px-4 py-3 text-sm text-slate-900 shadow-2xs focus:border-(--brand) focus:outline-none focus:ring-2 focus:ring-(--brand)/20 resize-y"
                      placeholder="Please describe your dental inquiry..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Honest Notice -->
                  <p class="text-xs text-slate-500 leading-normal pt-1">
                    This form opens your email app with your message ready to send.
                  </p>

                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] px-6 py-3.5 rounded-xl text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.99] disabled:opacity-50 transition-all shadow-xs focus:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Email Message' }}</span>
                  </button>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-12 border-b border-slate-800">
          
          <!-- Column 1: Business Identity -->
          <div>
            <span class="text-lg font-bold text-white tracking-tight">{{ businessTitle }}</span>
            <p class="mt-2 text-xs text-slate-400 leading-relaxed max-w-sm">
              Providing patient care and dental consultation services in Mauripur Kemari Town, Karachi, Pakistan.
            </p>
          </div>

          <!-- Column 2: Navigation Links -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-3">Quick Anchors</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Directions</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-3">Clinic Location</h4>
            <p class="text-xs text-slate-400 leading-relaxed">
              {{ fullAddress }}
            </p>
            <p v-if="phoneNumber" class="mt-2 text-xs text-slate-300 font-semibold">
              Tel: {{ phoneNumber }}
            </p>
          </div>

        </div>

        <!-- Bottom Copyright -->
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>&copy; {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <a 
            :href="mapsUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="hover:text-white transition-colors flex items-center gap-1"
          >
            <span>Google Maps Listing</span>
            <UIcon name="i-lucide-external-link" class="size-3" />
          </a>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div 
      v-if="phoneNumber || mapsUrl"
      class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3"
    >
      <a 
        v-if="phoneNumber"
        :href="telUri"
        class="flex-1 min-h-[44px] flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold text-white bg-(--brand) active:scale-[0.98] shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
        <span>Call Now</span>
      </a>

      <a 
        :href="mapsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 min-h-[44px] flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold text-(--brand-ink) bg-(--brand-soft) border border-sky-200/60 active:scale-[0.98]"
      >
        <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
