<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value)

// Helper for cleaning strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

// SEO & Meta
const businessName = computed(() => clean(b.value?.title) || 'Solarguard Foam Systems')
const category = computed(() => clean(b.value?.category) || 'Roofing contractor')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Fresno')
const phone = computed(() => clean(b.value?.phone))
const address = computed(() => clean(b.value?.address))

useSeoMeta({
  title: `${businessName.value} | Professional ${category.value} in ${city.value}`,
  description: `Solarguard Foam Systems provides expert roofing solutions in ${city.value}. Open 24/7 for all your foam roofing and contractor needs. Call ${phone.value} today.`,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: `Specialized foam roofing systems and contractor services in ${city.value}. Available 24 hours a day.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// Structured Data
const coords = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return (typeof lat === 'number' && typeof lng === 'number') ? { lat, lng } : null
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: coords.value ? {
      latitude: coords.value.lat,
      longitude: coords.value.lng
    } : undefined,
    telephone: phone.value,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// State & UI
const isMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Images Logic
const images = computed(() => {
  const list = []
  if (b.value?.thumbnail) list.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach(img => { if (img && typeof img === 'string') list.push(img) })
  }
  // Dedup
  return [...new Set(list)].slice(0, 9)
})

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}

// Navigation Anchors
const navItems = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// Contact Form Logic (Only if email exists)
const hasEmail = computed(() => Array.isArray(b.value?.emails) && b.value.emails.length > 0)
const businessEmail = computed(() => hasEmail.value ? b.value?.emails?.[0] : '')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 selection:text-blue-900 font-sans"
    style="--brand: #0f4c81; --brand-dark: #0a3a63; --brand-soft: #f0f7ff; --brand-ink: #0f4c81;">
    
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in navItems" :key="item.href" :href="item.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item.label }}
          </a>
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4 shadow-xl">
          <a v-for="item in navItems" :key="item.href" :href="item.href" @click="isMenuOpen = false" class="text-lg font-medium text-slate-800 py-2 border-b border-slate-50">
            {{ item.label }}
          </a>
          <a v-if="phone" :href="`tel:${phone}`" class="w-full py-4 rounded-xl bg-(--brand) text-white font-bold text-center mt-2">
            Call {{ phone }}
          </a>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-7">
              <UBadge v-if="category" color="primary" variant="soft" size="lg" class="mb-6 rounded-full px-4 py-1">
                {{ category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-8">
                {{ businessName }}
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 mb-10 max-w-2xl text-pretty leading-relaxed">
                Fresno's trusted roofing specialists providing premium foam roofing systems. We deliver durable, energy-efficient solutions for residential and commercial properties, available 24 hours a day to serve our community.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl active:scale-[0.98]">
                  <UIcon name="i-lucide-phone" class="size-5 mr-3" />
                  Request Service
                </a>
                <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 rounded-xl border-2 border-slate-200 text-slate-700 font-bold text-lg hover:bg-slate-50 transition-all">
                  Contact Us
                </a>
              </div>

              <div v-if="b?.review_count" class="mt-10 flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star'" class="size-5" />
                </div>
                <span class="text-sm font-semibold text-slate-600">
                  {{ b.review_rating }} Rating based on {{ b.review_count }} Reviews
                </span>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 lg:col-span-5 relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-slate-100">
                <img 
                  v-if="images[0]"
                  :src="images[0]" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  decoding="async"
                  @error="handleImageError"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-12 text-center bg-linear-to-br from-blue-50 to-white">
                  <UIcon name="i-lucide-shield-check" class="size-20 text-(--brand-ink) opacity-20 mb-6" />
                  <span class="text-lg font-medium text-slate-400">Quality Roofing Services</span>
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block border border-slate-50">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-green-50 flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6 text-green-600" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Availability</p>
                    <p class="text-lg font-bold text-slate-900">Open 24/7</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink) mb-1">24/7</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Availability</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink) mb-1">{{ b?.review_rating || '5.0' }}</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink) mb-1">Fresno</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Local Service</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink) mb-1">Pro</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wide">Roofing Experts</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">About the Business</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-8 leading-tight">
                Specialized Roofing Solutions Since 2018
              </h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we specialize in advanced foam roofing systems designed to provide superior protection and thermal insulation for your property. Our commitment to excellence and community service is reflected in our 24/7 availability, ensuring that your roofing needs are met at any hour.
                </p>
                <p>
                  As a leading roofing contractor in {{ city }}, we pride ourselves on delivering high-quality workmanship and using durable materials that stand the test of time and weather.
                </p>
              </div>
              <ul class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <li v-if="b?.about?.[0]?.options?.[0]?.enabled" class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-500 shrink-0" />
                  Wheelchair Accessible Parking
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-500 shrink-0" />
                  Commercial & Residential
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-500 shrink-0" />
                  Emergency Services
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-500 shrink-0" />
                  Certified Professionals
                </li>
              </ul>
            </div>
            <div class="bg-slate-100 rounded-3xl p-2 shadow-inner">
              <div class="bg-white rounded-2xl p-8 sm:p-12 shadow-xs border border-slate-200">
                <h4 class="text-2xl font-bold text-slate-900 mb-6">Service Excellence</h4>
                <div class="space-y-8">
                  <div class="flex gap-6">
                    <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-sun" class="size-7 text-(--brand-ink)" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Energy Efficient</p>
                      <p class="text-slate-600">Our foam systems significantly reduce energy costs by providing superior thermal insulation.</p>
                    </div>
                  </div>
                  <div class="flex gap-6">
                    <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-droplets" class="size-7 text-(--brand-ink)" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Seamless Waterproofing</p>
                      <p class="text-slate-600">Eliminate leaks with our seamless application technology that protects every corner.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-950 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-20">
            <h2 class="text-base font-bold text-blue-400 tracking-widest uppercase mb-4">Our Expertise</h2>
            <h3 class="text-4xl sm:text-5xl font-extrabold mb-6">Roofing Services</h3>
            <p class="text-xl text-slate-400 max-w-2xl mx-auto">Providing specialized foam roofing and contractor services for all types of structures in Fresno and surrounding areas.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white/5 border border-white/10 rounded-3xl p-10 hover:bg-white/10 transition-colors">
              <div class="size-16 rounded-2xl bg-blue-600/20 flex items-center justify-center mb-8">
                <UIcon name="i-lucide-layers" class="size-8 text-blue-400" />
              </div>
              <h4 class="text-2xl font-bold mb-4">Foam Systems</h4>
              <p class="text-slate-400 leading-relaxed">State-of-the-art spray polyurethane foam (SPF) roofing systems that offer unmatched insulation and longevity.</p>
            </div>
            <div class="bg-white/5 border border-white/10 rounded-3xl p-10 hover:bg-white/10 transition-colors">
              <div class="size-16 rounded-2xl bg-blue-600/20 flex items-center justify-center mb-8">
                <UIcon name="i-lucide-hard-hat" class="size-8 text-blue-400" />
              </div>
              <h4 class="text-2xl font-bold mb-4">New Installations</h4>
              <p class="text-slate-400 leading-relaxed">Expert installation of new roofing systems for residential builds and large-scale commercial facilities.</p>
            </div>
            <div class="bg-white/5 border border-white/10 rounded-3xl p-10 hover:bg-white/10 transition-colors">
              <div class="size-16 rounded-2xl bg-blue-600/20 flex items-center justify-center mb-8">
                <UIcon name="i-lucide-wrench" class="size-8 text-blue-400" />
              </div>
              <h4 class="text-2xl font-bold mb-4">Maintenance & Repair</h4>
              <p class="text-slate-400 leading-relaxed">24/7 emergency repair services and preventative maintenance to keep your roof in peak condition.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="images.length >= 3" class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Visual Portfolio</h2>
              <h3 class="text-4xl font-extrabold text-slate-900">Featured Work</h3>
            </div>
          </div>
          
          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-8">
            <div v-for="(img, i) in images" :key="img" :class="[
              'group relative rounded-2xl overflow-hidden bg-slate-100 aspect-square',
              i === 0 ? 'col-span-2 row-span-2 aspect-square lg:aspect-auto' : ''
            ]">
              <img 
                :src="img" 
                :alt="`Work sample ${i + 1}`" 
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/50 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white font-medium">Solarguard Quality</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Testimonials</h2>
            <h3 class="text-4xl font-extrabold text-slate-900 mb-6">What Our Clients Say</h3>
            <div class="flex items-center justify-center gap-2">
              <span class="text-4xl font-bold text-slate-900">{{ b?.review_rating || '5.0' }}</span>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <span class="text-slate-500 font-medium ml-2">from our valued customers</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-5xl mx-auto">
            <div v-for="rev in b?.user_reviews" :key="rev.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 relative">
              <UIcon name="i-lucide-quote" class="size-10 text-slate-100 absolute top-8 right-8" />
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name || 'Verified Client' }}</p>
                  <p class="text-xs text-slate-400">{{ rev.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
              </div>
              <p class="text-slate-600 italic leading-relaxed">"{{ rev.Description || rev.text_original || 'Great place.' }}"</p>
              <div v-if="rev.source" class="mt-6 pt-6 border-t border-slate-50 flex items-center justify-between">
                <span class="text-xs font-bold text-slate-300 uppercase tracking-widest">Source: {{ rev.source }}</span>
              </div>
            </div>
            
            <!-- Contextual Review Message -->
            <div class="bg-(--brand) p-8 rounded-3xl shadow-lg flex flex-col justify-center text-white">
              <p class="text-2xl font-bold mb-6">Join our growing list of satisfied clients.</p>
              <p class="text-white/80 mb-8 leading-relaxed">We take pride in every project we handle, ensuring the highest standards of safety and quality for your home or business.</p>
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-white font-bold group">
                Leave a review
                <UIcon name="i-lucide-arrow-right" class="size-5 ml-2 group-hover:translate-x-1 transition-transform" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div class="bg-white rounded-3xl p-8 sm:p-12 border border-slate-100 shadow-sm">
              <div class="flex items-center gap-4 mb-10">
                <div class="size-12 rounded-2xl bg-blue-50 flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h3 class="text-2xl font-extrabold text-slate-900 tracking-tight">Opening Hours</h3>
              </div>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                  class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                  :class="{ 'bg-blue-50/50 -mx-4 px-4 rounded-xl font-bold text-(--brand-ink)': today === day }">
                  <span class="text-slate-700">{{ day }}</span>
                  <span class="text-slate-900">{{ hours?.[0] || 'Closed' }}</span>
                </div>
              </div>
              <div class="mt-10 p-6 bg-slate-50 rounded-2xl flex items-start gap-4">
                <UIcon name="i-lucide-info" class="size-5 text-blue-500 mt-1 shrink-0" />
                <p class="text-sm text-slate-600 leading-relaxed">
                  We are available 24 hours a day, 7 days a week for roofing emergencies and scheduled maintenance across Fresno.
                </p>
              </div>
            </div>

            <!-- Location Map -->
            <div id="location" class="scroll-mt-24">
              <div class="flex items-center gap-4 mb-10">
                <div class="size-12 rounded-2xl bg-blue-50 flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <h3 class="text-2xl font-extrabold text-slate-900 tracking-tight">Our Location</h3>
              </div>
              <div class="rounded-3xl overflow-hidden shadow-sm border border-slate-100 h-96 relative bg-slate-50">
                <iframe
                  v-if="address"
                  :src="`https://www.google.com/maps?q=${encodeURIComponent(address)}&output=embed`"
                  class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-400">
                  Address Information Unavailable
                </div>
              </div>
              <div class="mt-8 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-6">
                <div>
                  <p class="text-slate-900 font-bold text-lg">{{ address || city }}</p>
                  <p class="text-slate-500">Fresno, CA 93720</p>
                </div>
                <a v-if="address" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" rel="noopener noreferrer" class="inline-flex items-center px-6 py-3 rounded-xl border border-slate-200 text-slate-700 font-bold hover:bg-slate-50 transition-all shadow-xs">
                  <UIcon name="i-lucide-navigation" class="size-5 mr-2" />
                  Get Directions
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form & Info -->
      <section id="contact" class="py-24 bg-slate-950 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-16 items-start">
            <div class="lg:col-span-5">
              <h2 class="text-4xl font-extrabold mb-8">Get in Touch</h2>
              <p class="text-xl text-slate-400 mb-12">Have questions about our foam systems or need an emergency repair? Reach out to our Fresno-based team today.</p>
              
              <div class="space-y-10">
                <div v-if="phone" class="flex gap-6">
                  <div class="size-14 rounded-2xl bg-white/5 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-white/40 uppercase tracking-widest mb-1">Call Us</p>
                    <a :href="`tel:${phone}`" class="text-2xl font-bold text-white hover:text-blue-400 transition-colors">{{ phone }}</a>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="size-14 rounded-2xl bg-white/5 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-white/40 uppercase tracking-widest mb-1">Service Area</p>
                    <p class="text-xl font-bold text-white">{{ city }} and Surrounding Communities</p>
                  </div>
                </div>
                <div v-if="b?.plus_code" class="flex gap-6">
                  <div class="size-14 rounded-2xl bg-white/5 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-hash" class="size-6 text-blue-400" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-white/40 uppercase tracking-widest mb-1">Plus Code</p>
                    <p class="text-xl font-bold text-white">{{ b.plus_code }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-12 text-slate-900 shadow-2xl">
                <template v-if="hasEmail">
                  <form @submit.prevent="submitForm" class="space-y-6">
                    <div class="grid sm:grid-cols-2 gap-6">
                      <div class="space-y-2">
                        <label for="name" class="text-sm font-bold text-slate-500 ml-1">Full Name</label>
                        <input v-model="form.name" type="text" id="name" required maxlength="100" class="w-full px-5 py-4 bg-slate-50 border border-slate-100 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 transition-all" />
                      </div>
                      <div class="space-y-2">
                        <label for="email" class="text-sm font-bold text-slate-500 ml-1">Email Address</label>
                        <input v-model="form.email" type="email" id="email" required maxlength="254" class="w-full px-5 py-4 bg-slate-50 border border-slate-100 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 transition-all" />
                      </div>
                    </div>
                    <div class="space-y-2">
                      <label for="tel" class="text-sm font-bold text-slate-500 ml-1">Phone Number (Optional)</label>
                      <input v-model="form.phone" type="tel" id="tel" maxlength="30" class="w-full px-5 py-4 bg-slate-50 border border-slate-100 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 transition-all" />
                    </div>
                    <div class="space-y-2">
                      <label for="message" class="text-sm font-bold text-slate-500 ml-1">Message</label>
                      <textarea v-model="form.message" id="message" required rows="5" maxlength="2000" class="w-full px-5 py-4 bg-slate-50 border border-slate-100 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 transition-all resize-none"></textarea>
                    </div>
                    
                    <!-- Honeypot -->
                    <div class="hidden" aria-hidden="true">
                      <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                    </div>

                    <button type="submit" class="w-full py-5 bg-(--brand) text-white font-bold rounded-xl text-lg hover:bg-(--brand-dark) transition-all shadow-lg active:scale-[0.99] disabled:opacity-50 disabled:pointer-events-none">
                      {{ formStatus === 'sending' ? 'Opening Email app...' : 'Prepare Email' }}
                    </button>
                    <p class="text-center text-sm text-slate-400">
                      This form opens your email app with your message ready to send.
                    </p>
                  </form>
                  <div v-if="formStatus === 'success'" class="mt-6 p-4 bg-green-50 text-green-700 rounded-xl flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                    <p>Your email app should have opened. If not, contact us directly at {{ businessEmail }}.</p>
                  </div>
                </template>
                <div v-else class="text-center py-12">
                  <div class="size-20 rounded-full bg-blue-50 flex items-center justify-center mx-auto mb-8">
                    <UIcon name="i-lucide-phone" class="size-10 text-(--brand-ink)" />
                  </div>
                  <h4 class="text-2xl font-bold mb-4 text-slate-900">Direct Contact Recommended</h4>
                  <p class="text-slate-600 mb-8 max-w-sm mx-auto">The best way to reach us is by phone. Our team is available 24/7 to assist you with your roofing needs.</p>
                  <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-10 py-5 bg-(--brand) text-white font-bold rounded-xl text-xl shadow-lg hover:bg-(--brand-dark) transition-all">
                    Call {{ phone }}
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group p-6 bg-slate-50 rounded-2xl transition-all open:ring-1 open:ring-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900 select-none">
                What are your service hours?
                <UIcon name="i-lucide-plus" class="size-6 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We are open 24 hours a day, 7 days a week. We understand that roofing issues can happen at any time, and we're always ready to help.
              </p>
            </details>
            <details class="group p-6 bg-slate-50 rounded-2xl transition-all open:ring-1 open:ring-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900 select-none">
                Do you offer services in Fresno?
                <UIcon name="i-lucide-plus" class="size-6 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, we are located at {{ address || 'in Fresno' }} and serve the entire {{ city }} community and surrounding areas.
              </p>
            </details>
            <details class="group p-6 bg-slate-50 rounded-2xl transition-all open:ring-1 open:ring-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900 select-none">
                What is a foam roofing system?
                <UIcon name="i-lucide-plus" class="size-6 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Foam roofing (SPF) is a high-performance material that is sprayed onto the roof surface as a liquid, where it expands into a solid, seamless, and waterproof layer that provides exceptional insulation.
              </p>
            </details>
            <details class="group p-6 bg-slate-50 rounded-2xl transition-all open:ring-1 open:ring-slate-100">
              <summary class="list-none flex items-center justify-between cursor-pointer font-bold text-lg text-slate-900 select-none">
                Is your facility accessible?
                <UIcon name="i-lucide-plus" class="size-6 text-slate-400 group-open:rotate-45 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, we offer wheelchair accessible parking for our clients.
              </p>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 py-20 border-t border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <p class="text-2xl font-extrabold text-(--brand-ink) mb-6">{{ businessName }}</p>
            <p class="text-slate-500 max-w-sm leading-relaxed">
              Fresno's premier roofing contractor specializing in high-efficiency foam systems. Committed to quality, reliability, and 24/7 service since 2018.
            </p>
          </div>
          <div>
            <p class="font-bold text-slate-900 mb-6">Quick Links</p>
            <ul class="space-y-4">
              <li v-for="item in navItems" :key="item.href">
                <a :href="item.href" class="text-slate-500 hover:text-(--brand-ink) transition-colors">{{ item.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <p class="font-bold text-slate-900 mb-6">Contact</p>
            <ul class="space-y-4">
              <li v-if="phone" class="flex items-center gap-3 text-slate-500">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ phone }}
              </li>
              <li v-if="address" class="flex items-start gap-3 text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-1 shrink-0" />
                {{ address }}
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-10 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-slate-400 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div v-if="b?.link" class="flex gap-8">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-slate-600">Find us on Google</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white/90 backdrop-blur-xl border border-white/20 p-2 rounded-2xl shadow-2xl flex gap-2">
        <a v-if="phone" :href="`tel:${phone}`" class="flex-1 h-14 rounded-xl bg-(--brand) text-white flex items-center justify-center gap-3 font-bold shadow-lg shadow-blue-900/20">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a v-if="address" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" rel="noopener noreferrer" class="flex-1 h-14 rounded-xl bg-slate-900 text-white flex items-center justify-center gap-3 font-bold">
          <UIcon name="i-lucide-navigation" class="size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0f4c81;
  --brand-dark: #0a3a63;
  --brand-soft: #f0f7ff;
  --brand-ink: #0f4c81;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scroll bar */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #e2e8f0;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: #cbd5e1;
}

/* Animation utilities */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.8s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  .animate-fade-in {
    animation: none;
    opacity: 1;
    transform: none;
  }
}
</style>
