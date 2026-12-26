<script setup lang="ts">
/**
 * Solarguard Foam Systems - Landing Page
 * Professionally crafted for a Roofing Contractor in Fresno, CA.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback logic for business data
const b = computed(() => live.value || null)

// SEO & Metadata
const businessName = computed(() => b.value?.title || 'Solarguard Foam Systems')
const businessCategory = computed(() => b.value?.category || 'Roofing Contractor')
const businessCity = computed(() => b.value?.complete_address?.city || 'Fresno')
const businessPhone = computed(() => b.value?.phone || '')
const businessEmail = computed(() => b.value?.emails?.[0] || '')

useSeoMeta({
  title: `${businessName.value} | Expert ${businessCategory.value} in ${businessCity.value}`,
  description: `Solarguard Foam Systems provides professional spray foam roofing and roofing contractor services in ${businessCity.value}, CA. Available 24/7 for your roofing needs.`,
  ogTitle: `${businessName.value} - Professional Roofing Solutions`,
  ogDescription: `High-quality spray foam roofing and contracting services in ${businessCity.value}. Trust the experts at Solarguard Foam Systems.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Schema.org Structured Data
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
    telephone: businessPhone.value,
    url: b.value?.web_site,
    image: b.value?.thumbnail,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// --- State & Logic ---

const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const currentYear = new Date().getFullYear()

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Form Handling
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (formData.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.name || !formData.email || !formData.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${formData.name} via website`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.message}`
  )
  
  const mailtoUrl = `mailto:${businessEmail.value || 'info@solarguardfoam.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// Helpers
const formatPhoneNumber = (phone: string) => phone.replace(/\D/g, '')
const scrollTo = (id: string) => {
  isMenuOpen.value = false
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}

// Image handling
const heroImage = 'https://images.unsplash.com/photo-1635424710928-0544e8512eae?auto=format&fit=crop&q=80&w=1600'
const serviceImage = 'https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=800'

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push({ url: b.value.thumbnail, alt: 'Business Location', source: 'actual' })
  if (Array.isArray(b.value?.images)) {
    b.value.images.slice(0, 4).forEach(url => imgs.push({ url, alt: 'Solarguard Foam Systems Project', source: 'actual' }))
  }
  // Fallback/Illustrative items to fill gallery
  imgs.push({ url: serviceImage, alt: 'Roofing Services Illustration', source: 'illustrative' })
  imgs.push({ url: 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=800', alt: 'Energy Efficient Insulation', source: 'illustrative' })
  return imgs.slice(0, 6)
})

const reviews = computed(() => {
  const list = [...(Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : [])]
  return list.filter(r => r?.Description || r?.text_original).slice(0, 6)
})

const faqs = [
  {
    q: "What are your operating hours?",
    a: `Solarguard Foam Systems is proud to offer 24/7 roofing services in ${businessCity.value}. We are always available for emergencies and standard contracting needs.`
  },
  {
    q: "Do you specialize in spray foam roofing?",
    a: "Yes, we are foam systems specialists. Spray foam roofing provides superior insulation, leak protection, and energy efficiency for both residential and commercial properties."
  },
  {
    q: "Where is Solarguard Foam Systems located?",
    a: `We are located at ${b.value?.address || 'Fresno, California'}, serving the greater Fresno area and surrounding neighborhoods.`
  },
  {
    q: "How can I get a quote for my roofing project?",
    a: "You can call us directly at (559) 624-1386 or use our contact form to send an enquiry. Since we are open 24 hours, we can respond to your request promptly."
  }
]

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// Colors defined as CSS variables
const brandStyles = {
  '--brand': '#2563eb',
  '--brand-dark': '#1d4ed8',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e40af'
}
</script>

<template>
  <div class="min-h-dvh font-sans text-neutral-900 bg-white" :style="brandStyles">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-(--brand) text-white px-4 py-2 rounded-md z-50">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100 transition-shadow duration-300">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16 md:h-20">
        <!-- Logo -->
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-1.5 rounded-lg">
            <UIcon name="i-lucide-shield-check" class="size-6 text-white" aria-hidden="true" />
          </div>
          <span class="font-bold text-xl tracking-tight text-neutral-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click.prevent="scrollTo(link.href.substring(1))" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton 
            v-if="businessPhone"
            :href="`tel:${formatPhoneNumber(businessPhone)}`"
            variant="solid"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) transition-colors px-6 shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-neutral-600 hover:bg-neutral-50 rounded-md focus:outline-hidden focus:ring-2 focus:ring-(--brand) transition-colors"
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 right-0 bg-white border-b border-neutral-100 shadow-xl overflow-hidden">
          <div class="px-4 py-6 space-y-4 flex flex-col items-center text-center">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click.prevent="scrollTo(link.href.substring(1))" 
              class="text-lg font-medium text-neutral-700 w-full py-2 hover:bg-neutral-50 rounded-lg transition-colors"
            >
              {{ link.label }}
            </a>
            <UButton 
              v-if="businessPhone"
              :href="`tel:${formatPhoneNumber(businessPhone)}`"
              block
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) mt-2"
            >
              <UIcon name="i-lucide-phone" class="mr-2" />
              Call (559) 624-1386
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center bg-neutral-900 overflow-hidden">
        <!-- Background Image -->
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Spray foam roofing expert application" 
            class="w-full h-full object-cover opacity-40"
            fetchpriority="high"
            loading="eager"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-neutral-900 via-neutral-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 text-center md:text-left">
          <div class="max-w-2xl">
            <UBadge 
              variant="subtle" 
              class="mb-6 bg-white/10 text-white border-white/20 backdrop-blur-xs px-3 py-1 text-sm font-semibold rounded-full uppercase tracking-widest"
            >
              {{ businessCategory }} in {{ businessCity }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white mb-6 leading-tight text-balance">
              {{ businessName }}
            </h1>
            <p class="text-xl md:text-2xl text-neutral-300 mb-10 leading-relaxed text-pretty">
              Durable, energy-efficient spray foam roofing solutions for Fresno homes and businesses. Protection that lasts, available 24/7.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton 
                @click="scrollTo('contact')"
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 font-bold shadow-lg shadow-(--brand)/20"
              >
                Request a Quote
              </UButton>
              <UButton 
                v-if="businessPhone"
                :href="`tel:${formatPhoneNumber(businessPhone)}`"
                size="xl" 
                variant="outline"
                class="border-white text-white hover:bg-white hover:text-neutral-900 transition-all px-8 py-4 font-bold"
              >
                <UIcon name="i-lucide-phone" class="mr-2" />
                (559) 624-1386
              </UButton>
            </div>

            <!-- Hero Stats -->
            <div class="mt-12 flex flex-wrap justify-center md:justify-start gap-8 border-t border-white/10 pt-8">
              <div class="flex items-center gap-3">
                <div class="text-yellow-400 flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-white font-medium">5.0 Star Rating</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span class="text-white font-medium">Open 24 Hours</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trusted Section -->
      <section class="py-12 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div v-if="b?.review_rating" class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">5.0</div>
              <div class="text-sm text-neutral-600 font-medium uppercase tracking-wide">Google Rating</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">24/7</div>
              <div class="text-sm text-neutral-600 font-medium uppercase tracking-wide">Emergency Support</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">Fresno</div>
              <div class="text-sm text-neutral-600 font-medium uppercase tracking-wide">Locally Owned</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">Expert</div>
              <div class="text-sm text-neutral-600 font-medium uppercase tracking-wide">Foam Specialists</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  :src="serviceImage" 
                  alt="Quality roofing work by Solarguard Foam Systems" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-white p-8 rounded-2xl shadow-xl hidden lg:block max-w-xs">
                <UIcon name="i-lucide-quote" class="size-8 text-(--brand) mb-4 opacity-20" />
                <p class="text-neutral-700 italic font-medium leading-relaxed">
                  "Great place"
                </p>
                <p class="mt-4 text-sm font-bold text-neutral-900">— Mike King, Verified Customer</p>
              </div>
            </div>
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">About the Company</h2>
              <h3 class="text-3xl md:text-4xl font-bold mb-8 leading-tight">Your Trusted Spray Foam Roofing Experts in Fresno</h3>
              <div class="prose prose-lg text-neutral-600">
                <p class="mb-6 leading-relaxed">
                  Solarguard Foam Systems specializes in high-performance spray foam roofing solutions tailored for the California climate. With our 24/7 availability, we provide consistent, reliable service whenever your roofing needs arise.
                </p>
                <p class="mb-8 leading-relaxed">
                  Our foam systems offer more than just a roof; they provide a seamless, waterproof barrier that significantly reduces energy costs and extends the life of your structure. We are proud to be a locally trusted contractor in Fresno, dedicated to quality and customer satisfaction.
                </p>
              </div>
              <ul class="space-y-4 mb-10">
                <li v-for="feature in ['24/7 Availability', 'Energy Efficient Solutions', 'Seamless Waterproof Protection', 'Wheelchair Accessible Parking Lot']" :key="feature" class="flex items-center gap-3">
                  <div class="bg-(--brand-soft) p-1 rounded-full">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink)" />
                  </div>
                  <span class="font-medium text-neutral-800">{{ feature }}</span>
                </li>
              </ul>
              <UButton 
                @click="scrollTo('contact')" 
                size="lg" 
                class="bg-(--brand) hover:bg-(--brand-dark) px-8"
              >
                Learn More
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Services</h2>
            <h3 class="text-3xl md:text-4xl font-bold mb-6">Comprehensive Roofing Solutions</h3>
            <p class="text-lg text-neutral-600">We offer specialized services to ensure your property is protected and energy-efficient year-round.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow">
              <div class="w-14 h-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-layers" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Spray Foam Roofing</h4>
              <p class="text-neutral-600 leading-relaxed">Seamless application providing thermal insulation and ultimate leak protection for flat and low-slope roofs.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow">
              <div class="w-14 h-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-home" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Contracting Services</h4>
              <p class="text-neutral-600 leading-relaxed">Professional roofing contractor services for residential and commercial properties across Fresno, CA.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow">
              <div class="w-14 h-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-zap" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold mb-4">Energy Audits</h4>
              <p class="text-neutral-600 leading-relaxed">Specialized evaluations to see how our foam systems can drastically lower your monthly cooling and heating costs.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Gallery</h2>
              <h3 class="text-3xl md:text-4xl font-bold">Our Work & Facility</h3>
            </div>
            <div class="hidden md:block">
              <span class="text-sm text-neutral-500 italic">Showing projects and facilities in Fresno</span>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
              class="relative rounded-xl overflow-hidden group aspect-video md:aspect-square"
              :class="idx === 0 ? 'col-span-2 row-span-1 md:row-span-2 md:aspect-auto' : ''"
            >
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div v-if="img.source === 'illustrative'" class="absolute top-4 left-4">
                <span class="bg-black/50 backdrop-blur-md text-white text-[10px] uppercase tracking-wider px-2 py-0.5 rounded-full">Illustrative</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Testimonials</h2>
            <h3 class="text-3xl md:text-4xl font-bold mb-4">Trusted by Fresno Locals</h3>
            <div v-if="b?.review_rating" class="flex items-center justify-center gap-4 mt-6">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-lg font-bold text-neutral-900">{{ b.review_rating }}.0 Rating</span>
              <span class="text-neutral-500">({{ b.review_count }} Reviews)</span>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 justify-center">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-neutral-100"
                />
                <div>
                  <div class="font-bold text-neutral-900">{{ review.Name }}</div>
                  <div class="text-sm text-neutral-500">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : review.When }}</div>
                </div>
              </div>
              <div class="flex text-yellow-400 mb-4">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-neutral-700 leading-relaxed italic">
                "{{ review.text_original || review.Description || review.text_translated }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12">
            <p class="text-neutral-500 italic">No reviews available yet. Be our first 5-star customer!</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section class="py-24 bg-white border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Availability</h2>
              <h3 class="text-3xl md:text-4xl font-bold mb-8">We are Open 24/7</h3>
              <p class="text-lg text-neutral-600 mb-8 leading-relaxed">
                Roofing issues don't follow a 9-to-5 schedule. That's why Solarguard Foam Systems is available 24 hours a day, 7 days a week to provide expert assistance when you need it most.
              </p>
              <div class="inline-flex items-center gap-3 bg-green-50 text-green-700 px-6 py-3 rounded-full font-bold">
                <span class="relative flex h-3 w-3">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-green-400 opacity-75"></span>
                  <span class="relative inline-flex rounded-full h-3 w-3 bg-green-500"></span>
                </span>
                Open Now — Available 24 Hours
              </div>
            </div>
            <div class="bg-neutral-900 rounded-3xl p-8 md:p-12 text-white shadow-2xl">
              <div class="flex items-center gap-4 mb-10">
                <UIcon name="i-lucide-calendar" class="size-8 text-(--brand)" />
                <h4 class="text-xl font-bold">Service Hours</h4>
              </div>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                  class="flex justify-between items-center py-3 border-b border-white/10"
                  :class="today === day ? 'text-(--brand) font-bold' : ''"
                >
                  <span class="text-lg">{{ day }}</span>
                  <span class="font-medium">{{ hours?.[0] || 'Open 24 hours' }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-12">
            <div class="order-2 md:order-1">
              <div class="bg-white rounded-2xl p-8 shadow-sm h-full flex flex-col">
                <h3 class="text-2xl font-bold mb-8">Find Us in Fresno</h3>
                <div class="space-y-6 flex-grow">
                  <div class="flex items-start gap-4">
                    <div class="bg-(--brand-soft) p-3 rounded-xl mt-1">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-neutral-500 uppercase tracking-wider mb-1">Address</div>
                      <address class="not-italic text-lg text-neutral-900 font-medium leading-relaxed">
                        {{ b?.complete_address?.street }}<br />
                        {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}
                      </address>
                    </div>
                  </div>
                  <div v-if="businessPhone" class="flex items-start gap-4">
                    <div class="bg-(--brand-soft) p-3 rounded-xl mt-1">
                      <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-neutral-500 uppercase tracking-wider mb-1">Phone</div>
                      <a :href="`tel:${formatPhoneNumber(businessPhone)}`" class="text-lg text-neutral-900 font-medium hover:text-(--brand) transition-colors">
                        {{ businessPhone }}
                      </a>
                    </div>
                  </div>
                </div>
                <div class="mt-10 pt-10 border-t border-neutral-100 grid grid-cols-2 gap-4">
                  <UButton 
                    :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '2033 E Vermont Ave, Fresno, CA 93720')}`" 
                    target="_blank"
                    size="lg"
                    class="bg-(--brand) hover:bg-(--brand-dark) justify-center"
                  >
                    Get Directions
                  </UButton>
                  <UButton 
                    :href="b?.link || '#'" 
                    target="_blank"
                    variant="outline"
                    size="lg"
                    class="border-neutral-200 text-neutral-700 hover:bg-neutral-50 justify-center"
                  >
                    View on Maps
                  </UButton>
                </div>
              </div>
            </div>
            <div class="order-1 md:order-2 h-96 md:h-auto min-h-[400px]">
              <div class="w-full h-full rounded-2xl overflow-hidden shadow-sm border border-neutral-200 grayscale-[0.2] contrast-[1.1]">
                <iframe 
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  width="100%" 
                  height="100%" 
                  style="border:0" 
                  loading="lazy" 
                  allowfullscreen 
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b?.address || 'Solarguard Foam Systems, Fresno, CA')}&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
                ></iframe>
                <div v-else class="w-full h-full bg-neutral-200 flex flex-col items-center justify-center text-neutral-500 p-8 text-center">
                  <UIcon name="i-lucide-map" class="size-12 mb-4 opacity-50" />
                  <p>Map view unavailable. Please use the address provided.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">FAQ</h2>
            <h3 class="text-3xl md:text-4xl font-bold">Frequently Asked Questions</h3>
          </div>
          <UAccordion 
            :items="faqs.map(f => ({ label: f.q, content: f.a }))" 
            :ui="{ wrapper: 'divide-y divide-neutral-200', item: { padding: 'pb-6 pt-4' } }"
          >
            <template #default="{ item, open }">
              <button class="flex items-center justify-between w-full py-4 text-left font-bold text-lg text-neutral-900 group">
                <span>{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-(--brand) group-hover:scale-110 transition-transform" />
              </button>
            </template>
            <template #item="{ item }">
              <p class="text-neutral-600 leading-relaxed text-lg">
                {{ item.content }}
              </p>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-900 scroll-mt-24 text-white overflow-hidden relative">
        <!-- Abstract Decoration -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/2 w-96 h-96 bg-(--brand) rounded-full blur-[120px] opacity-20 pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-4xl md:text-5xl font-bold mb-8 leading-tight">Ready to Protect Your Roof?</h3>
              <p class="text-xl text-neutral-400 mb-12 leading-relaxed">
                Whether you have an emergency leak or want to upgrade to a seamless foam system, our team is standing by 24/7.
              </p>

              <div class="space-y-8">
                <div class="flex items-center gap-6 group">
                  <div class="size-14 bg-white/5 rounded-2xl flex items-center justify-center group-hover:bg-(--brand) transition-colors">
                    <UIcon name="i-lucide-phone" class="size-7 text-(--brand) group-hover:text-white" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-neutral-500 uppercase tracking-widest mb-1">Call Us 24/7</div>
                    <a :href="`tel:${formatPhoneNumber(businessPhone)}`" class="text-2xl font-bold hover:text-(--brand) transition-colors">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
                <div class="flex items-center gap-6 group">
                  <div class="size-14 bg-white/5 rounded-2xl flex items-center justify-center group-hover:bg-(--brand) transition-colors">
                    <UIcon name="i-lucide-mail" class="size-7 text-(--brand) group-hover:text-white" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-neutral-500 uppercase tracking-widest mb-1">Email Us</div>
                    <a :href="`mailto:${businessEmail || 'info@solarguardfoam.com'}`" class="text-2xl font-bold hover:text-(--brand) transition-colors">
                      {{ businessEmail || 'info@solarguardfoam.com' }}
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 md:p-12 text-neutral-900 shadow-2xl">
              <div v-if="formStatus === 'success'" class="text-center py-12">
                <div class="size-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10 text-green-600" />
                </div>
                <h4 class="text-2xl font-bold mb-4">Request Prepared</h4>
                <p class="text-neutral-600 mb-8 leading-relaxed">
                  Your email application should have opened. If it did not, please contact us directly at <span class="font-bold">{{ businessEmail || businessPhone }}</span>.
                </p>
                <UButton size="lg" @click="formStatus = 'idle'" class="bg-neutral-900 text-white hover:bg-neutral-800">
                  Send Another Message
                </UButton>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="formData.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="John Doe"
                      class="w-full bg-neutral-50 border border-neutral-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="formData.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full bg-neutral-50 border border-neutral-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                    />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="formData.phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full bg-neutral-50 border border-neutral-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                  />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="formData.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about your roofing project..."
                    class="w-full bg-neutral-50 border border-neutral-200 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none"
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <input type="text" v-model="formData.website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-[11px] text-neutral-400 mt-4 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-50 py-16 border-t border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-(--brand) p-1.5 rounded-lg">
                <UIcon name="i-lucide-shield-check" class="size-6 text-white" aria-hidden="true" />
              </div>
              <span class="font-bold text-xl text-neutral-900">{{ businessName }}</span>
            </div>
            <p class="text-neutral-500 max-w-sm leading-relaxed">
              Professional roofing contractor specializing in high-performance spray foam systems in Fresno, California. Available 24/7 for all your roofing needs.
            </p>
          </div>
          <div>
            <h5 class="font-bold text-neutral-900 uppercase tracking-widest text-sm mb-6">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" @click.prevent="scrollTo(link.href.substring(1))" class="text-neutral-500 hover:text-(--brand) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h5 class="font-bold text-neutral-900 uppercase tracking-widest text-sm mb-6">Connect</h5>
            <ul class="space-y-4">
              <li v-if="businessPhone">
                <a :href="`tel:${formatPhoneNumber(businessPhone)}`" class="flex items-center gap-2 text-neutral-500 hover:text-(--brand)">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  {{ businessPhone }}
                </a>
              </li>
              <li>
                <div class="flex items-start gap-2 text-neutral-500">
                  <UIcon name="i-lucide-map-pin" class="size-4 mt-1 shrink-0" />
                  <span>{{ b?.address }}</span>
                </div>
              </li>
              <li v-if="b?.link">
                <a :href="b.link" target="_blank" class="flex items-center gap-2 text-neutral-500 hover:text-(--brand)">
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  View on Google Maps
                </a>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-neutral-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-neutral-400 text-sm">
            © {{ currentYear }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6">
            <span class="text-neutral-400 text-xs uppercase tracking-widest">Fresno, California</span>
            <span class="text-neutral-400 text-xs uppercase tracking-widest">Open 24/7</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-neutral-100 shadow-2xl px-4 py-3 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton 
          v-if="businessPhone"
          :href="`tel:${formatPhoneNumber(businessPhone)}`"
          size="lg"
          class="bg-(--brand) hover:bg-(--brand-dark) justify-center font-bold"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Now
        </UButton>
        <UButton 
          :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '2033 E Vermont Ave, Fresno, CA 93720')}`"
          target="_blank"
          variant="outline"
          size="lg"
          class="border-neutral-200 text-neutral-700 hover:bg-neutral-50 justify-center font-bold"
        >
          <UIcon name="i-lucide-navigation" class="mr-2" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth scroll with offset for sticky header */
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Ensure brand color utilities work correctly with standard Tailwind 4 syntax */
.bg-brand { background-color: var(--brand); }
.text-brand { color: var(--brand); }
.bg-brand-soft { background-color: var(--brand-soft); }
.text-brand-ink { color: var(--brand-ink); }
</style>
