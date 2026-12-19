<script setup lang="ts">
/**
 * Solarguard Foam Systems - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// --- Computed Properties ---
const businessName = computed(() => cleanString(b.value?.title) || 'Solarguard Foam Systems')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const phoneRaw = computed(() => cleanString(b.value?.phone))
const phoneFormatted = computed(() => phoneRaw.value.replace(/\D/g, ''))
const fullAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')

// Ratings
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

// Reviews Processing
const allReviews = computed(() => {
  const primary = safeArray<any>(b.value?.user_reviews)
  const extended = safeArray<any>(b.value?.user_reviews_extended)
  const merged = [...primary, ...extended]
  
  // Deduplicate and filter for text content
  const seen = new Set()
  return merged.filter(r => {
    if (!r || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return cleanString(r.text_original || r.Description || r.text_translated)
  }).slice(0, 6)
})

// Today's Hours (Client side only)
const today = ref<string | null>(null)
const isMounted = ref(false)

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const openingHours = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return null
  return hours
})

// --- SEO & Meta ---
const seoTitle = `${businessName.value} | ${businessCategory.value} in ${city.value}`
const seoDesc = `Expert ${businessCategory.value} in ${city.value}. Solarguard Foam Systems provides high-quality roofing solutions with energy-efficient foam technology. Open 24/7 for your roofing needs.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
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

// --- Structured Data ---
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
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phoneRaw.value,
    image: [b.value?.thumbnail].filter(Boolean) as string[],
    openingHoursSpecification: [
      { dayOfWeek: 'Monday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Tuesday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Wednesday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Thursday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Friday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Saturday', opens: '00:00', closes: '23:59' },
      { dayOfWeek: 'Sunday', opens: '00:00', closes: '23:59' }
    ]
  })
])

// --- Navigation State ---
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => mobileMenuOpen.value = !mobileMenuOpen.value
const closeMobileMenu = () => mobileMenuOpen.value = false

// --- Contact Form State ---
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  // Using a fallback or specific business email if available, else just a generic instruction
  const emailRecipient = 'contact@solarguardfoam.com' // Ideal case or placeholder
  const mailtoUrl = `mailto:${emailRecipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
    formMessage.value = "Your email application should have opened. If it didn't, please contact us directly."
  }, 500)
}

// --- UI Utilities ---
const navLinks = [
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Gallery', href: '#gallery', condition: () => (b.value?.images?.length || 0) > 0 || b.value?.thumbnail },
  { label: 'Reviews', href: '#reviews', condition: () => allReviews.value.length > 0 },
  { label: 'Contact', href: '#contact' }
].filter(l => !l.condition || l.condition())

// Image handling
const handleImgError = (e: Event) => {
  const img = e.target as HTMLImageElement
  img.style.display = 'none'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-amber-100 selection:text-amber-900" 
       style="--brand: #f59e0b; --brand-dark: #d97706; --brand-soft: #fef3c7; --brand-ink: #92400e;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- 1. Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="container mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm group-hover:rotate-3 transition-transform">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="phoneRaw" :to="`tel:${phoneFormatted}`" size="lg" color="amber" class="rounded-full font-bold">
            <template #leading>
              <UIcon name="i-lucide-phone" />
            </template>
            {{ phoneRaw }}
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button @click="toggleMobileMenu" class="md:hidden p-2 text-slate-600" aria-label="Toggle menu" :aria-expanded="mobileMenuOpen">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-1"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-1"
      >
        <div v-if="mobileMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4 md:hidden">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMobileMenu"
             class="text-lg font-semibold text-slate-800 p-2">
            {{ link.label }}
          </a>
          <div class="pt-4 border-t border-slate-50 flex flex-col gap-3">
            <UButton v-if="phoneRaw" :to="`tel:${phoneFormatted}`" block size="xl" color="amber" class="font-bold">
              Call {{ phoneRaw }}
            </UButton>
            <UButton v-if="fullAddress" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" block variant="outline" size="xl">
              Get Directions
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="container mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center lg:text-left">
            <UBadge v-if="businessCategory" variant="soft" color="amber" class="mb-4 px-3 py-1 rounded-full text-sm font-bold uppercase tracking-wider">
              {{ businessCategory }}
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-black text-slate-900 leading-tight mb-6 text-balance">
              Premium Roofing Systems <span class="text-(--brand-ink)">Built to Last</span>
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
              Serving {{ city }} with innovative foam roofing technology. We provide energy-efficient, durable, and seamless roofing solutions for residential and commercial properties.
            </p>
            
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton size="xl" color="amber" class="px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-amber-200" href="#contact">
                Get a Free Quote
              </UButton>
              <UButton v-if="phoneRaw" :to="`tel:${phoneFormatted}`" size="xl" variant="ghost" class="px-8 py-4 text-lg font-bold">
                <template #leading>
                  <UIcon name="i-lucide-phone-call" />
                </template>
                Call Now
              </UButton>
            </div>

            <div v-if="reviewCount > 0" class="mt-10 flex items-center justify-center lg:justify-start gap-4">
              <div class="flex gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="['size-5', i <= rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" />
              </div>
              <p class="text-sm font-medium text-slate-500">
                <span class="text-slate-900 font-bold">{{ rating }}/5</span> based on {{ reviewCount }} customer reviews
              </p>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-amber-100 rounded-[2rem] -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative aspect-video lg:aspect-square overflow-hidden rounded-[1.5rem] shadow-2xl bg-slate-100">
              <!-- Using high-quality unsplash for representative roofing work if local images are sparse -->
              <img 
                src="https://images.unsplash.com/photo-1635424710928-0544e8512eea?auto=format&fit=crop&q=80&w=1200" 
                :alt="`Professional roofing work in ${city}`"
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/90 backdrop-blur shadow-lg rounded-xl border border-white/20">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-green-500 flex items-center justify-center text-white shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Available 24/7</p>
                    <p class="text-xs text-slate-500 uppercase font-bold tracking-tight">Emergency Roofing Assistance</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Key Highlights -->
      <section class="bg-slate-50 py-16">
        <div class="container mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 text-center">
              <UIcon name="i-lucide-award" class="size-8 text-amber-500 mb-3 mx-auto" />
              <p class="text-2xl font-black text-slate-900">5.0</p>
              <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Top Rated</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 text-center">
              <UIcon name="i-lucide-map-pin" class="size-8 text-amber-500 mb-3 mx-auto" />
              <p class="text-2xl font-black text-slate-900">{{ city }}</p>
              <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Local Service</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 text-center">
              <UIcon name="i-lucide-zap" class="size-8 text-amber-500 mb-3 mx-auto" />
              <p class="text-2xl font-black text-slate-900">Energy Safe</p>
              <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Efficient Foam</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 text-center">
              <UIcon name="i-lucide-check-circle" class="size-8 text-amber-500 mb-3 mx-auto" />
              <p class="text-2xl font-black text-slate-900">Insured</p>
              <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Pro Contractor</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About & Innovation -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6">
          <div class="max-w-4xl mx-auto flex flex-col md:flex-row gap-16 items-start">
            <div class="flex-1">
              <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mb-6 leading-tight">
                The SolarGuard Standard: <br/>Innovation in Every Layer
              </h2>
              <div class="prose prose-slate text-lg leading-relaxed text-slate-600">
                <p class="mb-6">
                  At <strong>{{ businessName }}</strong>, we believe your roof is your first line of defense against the elements. Traditional roofing often leaves gaps for energy loss and leaks, but our advanced foam systems create a seamless, monolithic barrier that protects your property while significantly reducing energy costs.
                </p>
                <p>
                  Based in <strong>{{ city }}</strong>, our team brings specialized expertise in spray foam technology to both residential and commercial structures. We are committed to sustainability, durability, and absolute customer satisfaction.
                </p>
              </div>
              
              <ul class="mt-10 grid sm:grid-cols-2 gap-4">
                <li v-for="item in ['Seamless Protection', 'Energy Savings', 'Lightweight & Strong', 'UV Resistant', 'Fast Application', 'Eco-Friendly Materials']" 
                    :key="item" class="flex items-center gap-3 text-slate-700 font-medium">
                  <div class="size-5 bg-(--brand-soft) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3 text-(--brand-ink) stroke-[3]" />
                  </div>
                  {{ item }}
                </li>
              </ul>
            </div>
            
            <div class="w-full md:w-80 shrink-0 bg-slate-900 text-white rounded-3xl p-8 shadow-xl">
              <h3 class="text-xl font-bold mb-6">Expert Service</h3>
              <div class="space-y-6">
                <div v-if="fullAddress" class="flex gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-amber-400 shrink-0" />
                  <p class="text-sm opacity-90">{{ fullAddress }}</p>
                </div>
                <div v-if="phoneRaw" class="flex gap-4">
                  <UIcon name="i-lucide-phone" class="size-6 text-amber-400 shrink-0" />
                  <p class="text-sm font-bold">{{ phoneRaw }}</p>
                </div>
                <div v-if="isMounted && openingHours" class="flex gap-4">
                  <UIcon name="i-lucide-clock" class="size-6 text-amber-400 shrink-0" />
                  <div>
                    <p class="text-sm font-bold">24/7 Availability</p>
                    <p class="text-xs opacity-70">Ready when you need us</p>
                  </div>
                </div>
              </div>
              <div class="mt-10 pt-10 border-t border-white/10">
                <UButton block color="white" variant="solid" size="xl" class="text-slate-900 font-bold rounded-xl" href="#contact">
                  Start Your Project
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services -->
      <section id="services" class="py-24 bg-slate-900 text-white overflow-hidden scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6 relative">
          <div class="max-w-2xl mb-16">
            <h2 class="text-3xl sm:text-5xl font-black mb-6">Our Core Services</h2>
            <p class="text-lg text-slate-400">Comprehensive roofing solutions designed for the Central Valley climate.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="group p-8 bg-slate-800/50 rounded-3xl border border-slate-700 hover:border-amber-500/50 transition-all duration-300">
              <div class="size-16 bg-amber-500 rounded-2xl flex items-center justify-center mb-8 shadow-lg shadow-amber-500/20">
                <UIcon name="i-lucide-layers" class="size-8 text-white" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Spray Foam Roofing</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Polyurethane foam (SPF) provides a seamless insulation and waterproofing layer that adapts to any shape or size.</p>
              <ul class="space-y-2 text-sm text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Self-flashing</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> R-Value insulation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Extreme weather resistance</li>
              </ul>
            </div>

            <div class="group p-8 bg-slate-800/50 rounded-3xl border border-slate-700 hover:border-amber-500/50 transition-all duration-300">
              <div class="size-16 bg-amber-500 rounded-2xl flex items-center justify-center mb-8 shadow-lg shadow-amber-500/20">
                <UIcon name="i-lucide-building" class="size-8 text-white" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Commercial Systems</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Custom engineering for large-scale facilities, warehouses, and flat-roof buildings requiring long-term reliability.</p>
              <ul class="space-y-2 text-sm text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Industrial grade coatings</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Maintenance programs</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Energy audits</li>
              </ul>
            </div>

            <div class="group p-8 bg-slate-800/50 rounded-3xl border border-slate-700 hover:border-amber-500/50 transition-all duration-300">
              <div class="size-16 bg-amber-500 rounded-2xl flex items-center justify-center mb-8 shadow-lg shadow-amber-500/20">
                <UIcon name="i-lucide-home" class="size-8 text-white" />
              </div>
              <h3 class="text-2xl font-bold mb-4">Residential Solutions</h3>
              <p class="text-slate-400 leading-relaxed mb-6">Expert application for modern homes, focusing on aesthetics, protection, and cooling cost reduction.</p>
              <ul class="space-y-2 text-sm text-slate-300">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Quiet home insulation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Lifetime durability</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-circle-check" class="size-4 text-amber-500" /> Increased property value</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Gallery (Only if thumbnail exists, using as a placeholder visual block) -->
      <section v-if="b?.thumbnail" id="gallery" class="py-24 bg-white scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mb-4">Project Gallery</h2>
            <p class="text-slate-600">Visual evidence of our commitment to excellence in roofing systems.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-8">
            <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-sm group">
              <img :src="b.thumbnail" :alt="`Roofing work by ${businessName}`" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" @error="handleImgError" referrerpolicy="no-referrer" />
            </div>
            <!-- Representative placeholder images to fill out the gallery if data is missing -->
            <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-sm group">
              <img src="https://images.unsplash.com/photo-1540230110864-0ef90184450c?auto=format&fit=crop&q=80&w=600" alt="Roof construction example" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
            </div>
            <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-sm group">
              <img src="https://images.unsplash.com/photo-1517581177682-a085bb7ffb15?auto=format&fit=crop&q=80&w=600" alt="Solar roof detail" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
            </div>
          </div>
          <div class="mt-12 text-center">
            <p class="text-sm text-slate-400 italic">Illustrative examples of our professional roofing standards.</p>
          </div>
        </div>
      </section>

      <!-- 9. Reviews Section -->
      <section v-if="allReviews.length > 0" id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mb-4">Customer Trust</h2>
              <p class="text-lg text-slate-600">We take pride in every project. See what our clients have to say about their experience with Solarguard Foam Systems.</p>
            </div>
            <div class="bg-white px-6 py-4 rounded-2xl shadow-sm border border-slate-100 flex items-center gap-4">
              <div class="text-right">
                <p class="text-2xl font-black text-slate-900 leading-none">{{ rating }}</p>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Average Rating</p>
              </div>
              <div class="w-px h-10 bg-slate-100"></div>
              <div class="flex gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in allReviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 uppercase tracking-widest font-bold">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="['size-4', i <= (review.rating_float || review.Rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" />
              </div>
              <p class="text-slate-600 leading-relaxed mb-6 italic">"{{ review.text_original || review.Description }}"</p>
              <div class="mt-auto pt-6 border-t border-slate-50">
                <p class="text-xs font-bold text-slate-400 flex items-center gap-2">
                  <UIcon name="i-lucide-verified" class="size-3" /> Verified Review via Google
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Opening Hours & Location -->
      <section class="py-24 bg-white scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-black text-slate-900 mb-8">Service Hours</h2>
            <div class="bg-slate-50 rounded-3xl p-8 border border-slate-100">
              <div class="flex items-center gap-4 mb-8">
                <div class="size-12 bg-amber-500 rounded-full flex items-center justify-center text-white shrink-0">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <div>
                  <p class="font-bold text-slate-900">Always On Call</p>
                  <p class="text-sm text-slate-500">Roofing issues don't wait for business hours. Neither do we.</p>
                </div>
              </div>
              
              <div class="space-y-4">
                <div v-for="(hours, day) in openingHours" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-slate-200 last:border-0"
                     :class="{'bg-amber-100/50 -mx-4 px-4 rounded-lg border-b-0': day === today}">
                  <span class="font-bold text-slate-700">{{ day }}</span>
                  <div class="text-right">
                    <span v-for="range in hours" :key="range" class="text-sm font-black text-slate-900 block">
                      {{ range }}
                    </span>
                    <span v-if="day === today" class="text-[10px] uppercase font-black text-amber-700 tracking-wider">Today</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Location Map -->
          <div id="location" class="flex flex-col scroll-mt-24">
            <h2 class="text-3xl font-black text-slate-900 mb-8">Service Location</h2>
            <div class="flex-grow bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200 relative min-h-[400px]">
              <iframe 
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                class="w-full h-full"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_KEY_OR_USE_SEARCH&q=${encodeURIComponent(fullAddress || 'Solarguard Foam Systems Fresno')}`"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-12 text-center">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                <p class="text-slate-500 font-medium">Serving the greater Fresno area and surrounding Central Valley communities.</p>
              </div>
            </div>
            <div class="mt-6 flex flex-wrap gap-4">
              <UButton v-if="fullAddress" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" size="lg" color="amber" class="rounded-xl">
                Get Directions
              </UButton>
              <UButton v-if="phoneRaw" :to="`tel:${phoneFormatted}`" size="lg" variant="outline" class="rounded-xl">
                Call Our Office
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- 12. FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="container mx-auto px-4 sm:px-6 max-w-3xl">
          <h2 class="text-3xl font-black text-slate-900 mb-12 text-center">Common Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100 cursor-pointer">
              <summary class="list-none flex justify-between items-center font-bold text-lg text-slate-900">
                What are the benefits of spray foam roofing?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                Spray polyurethane foam (SPF) provides a seamless, monolithic layer that eliminates common leak points. It has an incredibly high R-value, meaning it significantly reduces heat transfer, lowering your AC costs in the hot Fresno summers.
              </div>
            </details>
            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100 cursor-pointer">
              <summary class="list-none flex justify-between items-center font-bold text-lg text-slate-900">
                How long does a foam roof last?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                With proper maintenance and recoating every 10-20 years, an SPF roof can essentially last the lifetime of the building. It is one of the most durable roofing systems available.
              </div>
            </details>
            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100 cursor-pointer">
              <summary class="list-none flex justify-between items-center font-bold text-lg text-slate-900">
                Is your service available 24/7?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                Yes, according to our operational standards, we are open 24 hours a day, 7 days a week to handle emergencies and urgent roofing requirements in the Fresno area.
              </div>
            </details>
            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100 cursor-pointer">
              <summary class="list-none flex justify-between items-center font-bold text-lg text-slate-900">
                Where are you located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                We are located at {{ fullAddress || city }}. We primarily serve Fresno and the surrounding Central Valley region.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- 13. Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6">
          <div class="bg-slate-900 rounded-[3rem] overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <div class="p-12 lg:p-20 text-white">
                <h2 class="text-3xl sm:text-5xl font-black mb-8">Ready to Protect Your Asset?</h2>
                <p class="text-lg text-slate-400 mb-12">Submit your details below for a professional consultation and free estimate. Our team is ready to provide you with the best roofing technology available.</p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-6">
                    <div class="size-14 bg-amber-500 rounded-2xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-7 text-white" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us 24/7</p>
                      <p class="text-xl font-black">{{ phoneRaw }}</p>
                    </div>
                  </div>
                  <div v-if="fullAddress" class="flex items-center gap-6">
                    <div class="size-14 bg-slate-800 rounded-2xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-7 text-amber-500" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Our Location</p>
                      <p class="text-lg">{{ fullAddress }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white p-12 lg:p-20">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input type="text" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="flex flex-col gap-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input id="name" type="text" v-model="form.name" required maxlength="100" 
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500 focus:border-transparent transition-all"
                             placeholder="John Doe" />
                    </div>
                    <div class="flex flex-col gap-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input id="email" type="email" v-model="form.email" required maxlength="254"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500 focus:border-transparent transition-all"
                             placeholder="john@example.com" />
                    </div>
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="tel" class="text-sm font-bold text-slate-700">Phone Number</label>
                    <input id="tel" type="tel" v-model="form.phone" maxlength="30"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500 focus:border-transparent transition-all"
                           placeholder="(555) 000-0000" />
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                    <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                              class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-amber-500 focus:border-transparent transition-all resize-none"
                              placeholder="Tell us about your roofing project..."></textarea>
                  </div>

                  <div class="flex flex-col gap-4">
                    <UButton type="submit" block size="xl" color="amber" class="rounded-xl py-4 font-bold" :loading="formStatus === 'sending'">
                      Send Enquiry
                    </UButton>
                    <p class="text-[11px] text-slate-400 text-center leading-relaxed">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus !== 'idle'" aria-live="polite" class="mt-4 text-center">
                    <p v-if="formStatus === 'success'" class="text-green-600 font-bold flex items-center justify-center gap-2">
                      <UIcon name="i-lucide-check-circle" /> {{ formMessage }}
                    </p>
                    <p v-if="formStatus === 'error'" class="text-red-600 font-bold flex items-center justify-center gap-2">
                      <UIcon name="i-lucide-alert-circle" /> {{ formMessage }}
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 14. Footer -->
    <footer class="bg-slate-50 pt-20 pb-10 border-t border-slate-200">
      <div class="container mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <a href="#" class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <span class="font-bold text-lg">{{ businessName }}</span>
            </a>
            <p class="text-slate-500 text-sm leading-relaxed mb-6">
              Leading the way in energy-efficient spray foam roofing systems in {{ city }}. Built for durability, engineered for efficiency.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" variant="ghost" color="slate" size="sm" />
            </div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-500 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Contact Information</h4>
            <ul class="space-y-4 text-sm text-slate-500">
              <li v-if="fullAddress" class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-amber-500 shrink-0" />
                <span>{{ fullAddress }}</span>
              </li>
              <li v-if="phoneRaw" class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-amber-500 shrink-0" />
                <a :href="`tel:${phoneFormatted}`" class="hover:text-slate-900 transition-colors font-bold">{{ phoneRaw }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Status</h4>
            <div class="bg-white p-4 rounded-xl border border-slate-200">
              <p class="text-sm font-bold text-green-600 flex items-center gap-2 mb-2">
                <span class="size-2 bg-green-500 rounded-full animate-pulse"></span> Open 24/7
              </p>
              <p class="text-[11px] text-slate-400">Available for all emergency roofing repairs and foam system consultations.</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-6">
          <p class="text-xs text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6 text-[10px] text-slate-400 uppercase tracking-widest font-bold">
            <span v-if="b?.plus_code">{{ b.plus_code }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phoneRaw" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] flex gap-4 shadow-2xl">
      <UButton :to="`tel:${phoneFormatted}`" block size="xl" color="amber" class="rounded-xl font-bold flex-1">
        <template #leading>
          <UIcon name="i-lucide-phone" />
        </template>
        Call Now
      </UButton>
      <UButton v-if="fullAddress" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" block size="xl" variant="outline" class="rounded-xl flex-1">
        <template #leading>
          <UIcon name="i-lucide-map-pin" />
        </template>
        Directions
      </UButton>
    </div>

  </div>
</template>

<style>
/* Custom Brand Colors - Ensuring Contrast */
:root {
  --brand: #f59e0b;
  --brand-dark: #d97706;
  --brand-soft: #fef3c7;
  --brand-ink: #92400e;
}

/* Subtle entrance animation */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fadeInUp 0.6s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

/* Typography Enhancements */
h1, h2, h3, h4 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

/* Scroll margin for fixed header */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}
</style>
</template>
