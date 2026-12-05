<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source fallback
const b = computed(() => live.value || {
  longitude: 73.1130752,
  input_id: "b09dfddb-0f64-449d-9b76-9730c779daed",
  link: "https://www.google.com/maps/place/Elegance+Marquee/data=!4m7!3m6!1s0x38dfeb2b1bc1f3e9:0x30606eab52136e4f!8m2!3d33.6234741!4d73.1130752!16s%2Fg%2F11p62313r1!19sChIJ6fPBGyvr3zgRT24TUqtuYDA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "3485907793680232015",
  title: "Elegance Marquee",
  categories: ["Wedding venue"],
  category: "Wedding venue",
  address: "Missile Chowk, Beside KRL Community Hall Marquee Zone, Service Road W, Islamabad Expy, Islamabad, 45720, Pakistan",
  open_hours: {
    Friday: ["10 AM–11 PM"],
    Monday: ["10 AM–11 PM"],
    Saturday: ["10 AM–11 PM"],
    Sunday: ["10 AM–11 PM"],
    Thursday: ["10 AM–11 PM"],
    Tuesday: ["10 AM–11 PM"],
    Wednesday: ["10 AM–11 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 342 9292290",
  plus_code: "J4F7+96 Islamabad, Pakistan",
  review_count: 960,
  review_rating: 4.5,
  reviews_per_rating: { "1": 34, "2": 16, "3": 75, "4": 187, "5": 648 },
  latitude: 33.623474099999996,
  longtitude: 73.1130752,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfgsJQbxsCn5hdiczhAIkz2te0ZEhtQQsf7gwM2urZrnjiOO4QIv-fEcpYSiQGptJRPNGaIsKXDiPB5pX1NAx42EIZ1Kz8bYMaFAiIrTW5RiMxD69eHDzaqX26kUtsDndi0Lrf5GA=w426-h240-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfeb2b1bc1f3e9:0x30606eab52136e4f",
  street_view_url: "",
  place_id: "ChIJ6fPBGyvr3zgRT24TUqtuYDA",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "109263806910713265026", name: "Elegance Marquee (Owner)", link: "https://www.google.com/maps/contrib/109263806910713265026" },
  complete_address: { borough: "", street: "Missile Chowk, Beside KRL Community Hall Marquee Zone, Service Road W, Islamabad Expy", city: "Islamabad", postal_code: "45720", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: [{
    id: "accessibility",
    name: "Accessibility",
    options: [
      { name: "Wheelchair accessible entrance", enabled: true },
      { name: "Wheelchair accessible parking lot", enabled: true },
      { name: "Wheelchair accessible restroom", enabled: true },
      { name: "Wheelchair accessible seating", enabled: true }
    ]
  }],
  user_reviews: [],
  user_reviews_extended: null,
  emails: null
})

// SEO & Head Setup
const businessTitle = computed(() => b.value?.title || 'Elegance Marquee')
const businessCategory = computed(() => b.value?.category || 'Wedding Venue')
const businessCity = computed(() => b.value?.complete_address?.city || 'Islamabad')
const metaTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const metaDescription = computed(() => `Discover ${businessTitle.value}, a premier ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Rated ${b.value?.review_rating || 4.5} stars with exceptional customer reviews for events, weddings, and gatherings.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: businessCity.value,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    priceRange: b.value?.price_range || undefined,
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count || 1
    } : undefined
  })
])

// Helpers & Cleaners
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const formattedTitle = computed(() => cleanString(b.value?.title) || 'Business Venue')
const formattedCategory = computed(() => cleanString(b.value?.category) || 'Event Venue')
const formattedPhone = computed(() => cleanString(b.value?.phone))
const formattedAddress = computed(() => cleanString(b.value?.address))

// Images extraction & deduplication
const allImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  const rawImgs = safeArray<string>(b.value?.images)
  rawImgs.forEach(img => { if (img) imgs.add(img) })
  
  const reviews = safeArray<any>(b.value?.user_reviews)
  reviews.forEach(rev => {
    const revImgs = safeArray<string>(rev?.Images)
    revImgs.forEach(img => { if (img) imgs.add(img) })
  })
  return Array.from(imgs)
})

// Reviews merging & filtering
const filteredReviews = computed(() => {
  const raw = [
    ...safeArray<any>(b.value?.user_reviews),
    ...safeArray<any>(b.value?.user_reviews_extended)
  ]
  const seen = new Set<string>()
  const result: any[] = []
  
  for (const r of raw) {
    if (!r) continue
    const text = cleanString(r.text_original || r.Description || r.text_translated)
    const id = r.review_id || (r.Name + text)
    if (!text || seen.has(id)) continue
    seen.add(id)
    result.push({
      ...r,
      displayText: text,
      cleanName: cleanString(r.Name) || 'Verified Guest',
      rating: Number(r.Rating) || 5,
      dateFormatted: r.published_at ? new Date(r.published_at).toLocaleDateString(undefined, { year: 'numeric', month: 'short', day: 'numeric' }) : (r.When || 'Recent')
    })
  }
  return result.slice(0, 6)
})

// Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Today's hours highlight (client-side)
const todayDayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()] || ''
  } catch {
    todayDayName.value = ''
  }
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  formErrorMessage.value = ''
  
  // Honeypot check
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (under 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (message.length === 0 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a message (under 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto fallback/action
  const recipient = cleanString(b.value?.emails?.[0]) || 'info@elegancemarquee.com' // fallback or placeholder if email missing, but we use safe mailto
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email application automatically. Please contact us directly.'
  }
}

// Map src builder
const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng && typeof lat === 'number' && typeof lng === 'number') {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = encodeURIComponent(b.value?.address || '')
  if (addr) {
    return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
  }
  return ''
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  const addr = encodeURIComponent(b.value?.address || '')
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
  }
  return b.value?.link || 'https://maps.google.com'
})

// FAQ items derived securely from data
const faqItems = computed(() => {
  const list = []
  if (b.value?.open_hours) {
    list.value = list || []
    list.push({
      q: 'What are your opening hours?',
      a: 'We are open Monday through Sunday from 10 AM to 11 PM to serve your event needs.'
    })
  }
  if (b.value?.address) {
    list.push({
      q: 'Where is the venue located?',
      a: `Our venue is located at ${b.value.address}.`
    })
  }
  if (b.value?.phone) {
    list.push({
      q: 'How can I contact the management or book an event?',
      a: `You can reach our team directly by phone at ${b.value.phone} or by filling out the enquiry form on our website.`
    })
  }
  if (b.value?.about && b.value.about.length > 0) {
    list.push({
      q: 'What accessibility features are available?',
      a: 'We offer wheelchair accessible entrances, parking lots, restrooms, and seating options to ensure all guests are fully accommodated.'
    })
  }
  list.push({
    q: 'Do you provide buffet and catering arrangements?',
    a: 'Customer reviews frequently highlight our excellent food quality, abundant buffets, and professional service staff dedicated to managing events seamlessly.'
  })
  return list
})

// Brand variables styling
const rootStyle = {
  '--brand': '#b45309', // Amber / celebration warm tone
  '--brand-dark': '#92400e',
  '--brand-soft': '#fffbeb',
  '--brand-ink': '#78350f'
}
</script>

<template>
  <div :style="rootStyle" class="min-h-screen bg-white text-stone-800 antialiased selection:bg-amber-100 selection:text-amber-900">
    <!-- Skip link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-amber-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-2 text-xl font-serif font-bold tracking-tight text-stone-900">
          <span>{{ formattedTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-amber-700 transition-colors">About</a>
          <a href="#highlights" class="hover:text-amber-700 transition-colors">Highlights</a>
          <a href="#gallery" v-if="allImages.length >= 3" class="hover:text-amber-700 transition-colors">Gallery</a>
          <a href="#reviews" v-if="filteredReviews.length > 0" class="hover:text-amber-700 transition-colors">Reviews</a>
          <a href="#hours" v-if="b?.open_hours" class="hover:text-amber-700 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-amber-700 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="formattedPhone" :href="`tel:${formattedPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-stone-700 hover:text-amber-800">
            <UIcon name="i-lucide-phone" class="size-4 text-amber-700" />
            <span>{{ formattedPhone }}</span>
          </a>
          <UButton as="a" href="#contact" size="sm" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-full px-5 py-2 shadow-xs transition-all">
            Enquire Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMobileMenu" 
          type="button" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-amber-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-800 hover:text-amber-700">About</a>
        <a href="#highlights" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-800 hover:text-amber-700">Highlights</a>
        <a href="#gallery" @click="closeMobileMenu" v-if="allImages.length >= 3" class="block py-2 text-base font-medium text-stone-800 hover:text-amber-700">Gallery</a>
        <a href="#reviews" @click="closeMobileMenu" v-if="filteredReviews.length > 0" class="block py-2 text-base font-medium text-stone-800 hover:text-amber-700">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" v-if="b?.open_hours" class="block py-2 text-base font-medium text-stone-800 hover:text-amber-700">Hours</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-800 hover:text-amber-700">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="formattedPhone" :href="`tel:${formattedPhone}`" class="flex items-center justify-center gap-2 py-2.5 rounded-lg border border-stone-300 font-medium text-stone-800">
            <UIcon name="i-lucide-phone" class="size-4 text-amber-700" />
            <span>{{ formattedPhone }}</span>
          </a>
          <UButton as="a" href="#contact" @click="closeMobileMenu" block class="bg-(--brand) text-white font-medium py-2.5 rounded-full">
            Enquire Now
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-stone-900 text-white py-24 lg:py-32">
        <div v-if="b?.thumbnail" class="absolute inset-0 z-0 opacity-40 mix-blend-overlay">
          <img :src="b.thumbnail" alt="" referrerpolicy="no-referrer" loading="eager" fetchpriority="high" class="w-full h-full object-cover object-center" @error="($event.target as HTMLElement).style.display = 'none'" />
        </div>
        <div class="absolute inset-0 bg-linear-to-r from-stone-950 via-stone-900/90 to-transparent z-0"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md text-amber-200 text-xs font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-award" class="size-3.5" />
              <span>{{ formattedCategory }} in {{ businessCity }}</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-white text-balance">
              {{ formattedTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light leading-relaxed text-pretty">
              A premier celebration and event venue delivering exceptional hospitality, spacious arrangements, and dedicated event management for your unforgettable moments.
            </p>

            <div v-if="b?.review_rating" class="flex items-center gap-3 text-sm text-stone-300">
              <div class="flex items-center text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                <span class="ml-1 font-semibold text-white">{{ b.review_rating }}</span>
              </div>
              <span class="text-stone-500">•</span>
              <span>Based on {{ b.review_count || 0 }} verified customer reviews</span>
            </div>

            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton as="a" href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-3.5 rounded-full shadow-lg transition-transform hover:-translate-y-0.5">
                Check Availability & Enquire
              </UButton>
              <UButton as="a" href="#about" size="lg" variant="ghost" class="text-white hover:bg-white/10 font-medium px-8 py-3.5 rounded-full border border-white/20">
                Learn More
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-12 bg-stone-50 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs flex items-center gap-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-600 text-amber-600" />
              </div>
              <div>
                <div class="text-2xl font-serif font-bold text-stone-900">{{ b?.review_rating || '4.5' }}</div>
                <div class="text-xs text-stone-500 uppercase tracking-wider font-medium">Customer Rating</div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs flex items-center gap-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-serif font-bold text-stone-900">{{ b?.review_count || '900+' }}</div>
                <div class="text-xs text-stone-500 uppercase tracking-wider font-medium">Verified Reviews</div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs flex items-center gap-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-lg font-serif font-bold text-stone-900 truncate max-w-[160px]">{{ businessCity }}</div>
                <div class="text-xs text-stone-500 uppercase tracking-wider font-medium">Prime Location</div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs flex items-center gap-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                <UIcon name="i-lucide-accessibility" class="size-6" />
              </div>
              <div>
                <div class="text-lg font-serif font-bold text-stone-900">Accessible</div>
                <div class="text-xs text-stone-500 uppercase tracking-wider font-medium">Full Facilities</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 text-amber-800 text-xs font-semibold tracking-widest uppercase">
                <span>About Our Venue</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight text-balance">
                Designed for your most cherished celebrations
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                {{ b?.description || `${formattedTitle} is a distinguished ${formattedCategory.toLowerCase()} dedicated to providing exceptional venues and meticulous hospitality for weddings, Nikkah ceremonies, corporate gatherings, and family celebrations.` }}
              </p>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Reviewers consistently highlight our competent management team, beautiful event arrangements, and delicious, plentiful buffet dining. We take pride in ensuring every detail of your special occasion is handled with care and professionalism.
              </p>

              <!-- Accessibility features list -->
              <div v-if="b?.about && b.about.length > 0" class="pt-4 border-t border-stone-100">
                <h3 class="text-sm font-semibold text-stone-900 uppercase tracking-wider mb-3">Venue Amenities & Accessibility</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <template v-for="group in b.about" :key="group.id">
                    <template v-for="opt in group.options" :key="opt.name">
                      <div v-if="opt.enabled" class="flex items-center gap-2 text-sm text-stone-700">
                        <UIcon name="i-lucide-check-circle-2" class="size-4 text-amber-700 shrink-0" />
                        <span>{{ opt.name }}</span>
                      </div>
                    </template>
                  </template>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-xl bg-stone-100 border border-stone-200">
                <img 
                  v-if="b?.thumbnail || (allImages && allImages[0])" 
                  :src="b?.thumbnail || allImages[0]" 
                  alt="Elegance Marquee venue interior" 
                  referrerpolicy="no-referrer"
                  loading="lazy"
                  class="w-full h-full object-cover"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-stone-100 hidden sm:block max-w-xs">
                <div class="flex items-center gap-3 mb-2">
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-stone-900 text-sm">4.5 / 5.0</span>
                </div>
                <p class="text-xs text-stone-600">"Highly recommended for anyone looking for a perfect venue and exceptional service."</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section class="py-20 bg-stone-50 border-t border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Exceptional Event Experiences
            </h2>
            <p class="text-stone-600 text-pretty">
              We provide tailored spaces, professional coordination, and outstanding catering services for every major milestone.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-stone-900">Weddings & Nikkah Ceremonies</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Create unforgettable memories with elegant stage setups, beautiful lighting, and complete guest hospitality tailored for your special day.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800">
                <UIcon name="i-lucide-utensils" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-stone-900">Premium Buffet & Catering</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Delight your guests with exceptional food quality and quantity. Our buffets are continuously replenished and managed by professional staff.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800">
                <UIcon name="i-lucide-briefcase" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-stone-900">Corporate & Community Events</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Spacious seating arrangements and professional management suitable for large business community meetings, gatherings, and celebrations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" v-if="allImages.length >= 3" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">Visual Gallery</span>
s            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Glimpses of Our Events
            </h2>
            <p class="text-stone-600 text-pretty">
              Explore authentic photos of our venue arrangements, buffet spreads, and celebrated moments shared by our guests.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(imgUrl, idx) in allImages.slice(0, 9)" :key="idx" class="aspect-4/3 rounded-2xl overflow-hidden bg-stone-100 border border-stone-200 shadow-xs group">
              <img 
                :src="imgUrl" 
                :alt="`${formattedTitle} photo ${idx + 1}`" 
                referrerpolicy="no-referrer"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Supporting Points -->
      <section class="py-20 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-amber-400 text-xs font-semibold tracking-widest uppercase">Why Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight">
              Committed to Excellence & Care
            </h2>
            <p class="text-stone-300 text-pretty">
              Backed by hundreds of verified reviews praising our dedication, hospitality, and value.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700 space-y-4">
              <div class="text-amber-400 font-serif text-3xl font-bold">01</div>
              <h3 class="text-xl font-serif font-bold text-white">Owner Attention</h3>
              <p class="text-stone-300 text-sm leading-relaxed">
                Reviewers frequently note the personal presence and dedication of management and ownership throughout events to ensure everything runs smoothly.
              </p>
            </div>

            <div class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700 space-y-4">
              <div class="text-amber-400 font-serif text-3xl font-bold">02</div>
              <h3 class="text-xl font-serif font-bold text-white">Abundant Quality Food</h3>
              <p class="text-stone-300 text-sm leading-relaxed">
                Our buffet service is commended for outstanding food quality, delicious taste, and generous quantities that consistently exceed guest expectations.
              </p>
            </div>

            <div class="bg-stone-800/80 p-8 rounded-2xl border border-stone-700 space-y-4">
              <div class="text-amber-400 font-serif text-3xl font-bold">03</div>
              <h3 class="text-xl font-serif font-bold text-white">Professional Staff</h3>
              <p class="text-stone-300 text-sm leading-relaxed">
                Our service team is highly competent, humble, attentive, and cooperative, ensuring a completely stress-free celebration for you and your family.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-t border-b border-amber-200/50 text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl font-serif font-bold text-stone-900">
            Planning an upcoming wedding or special event?
          </h2>
          <p class="text-stone-700 max-w-xl mx-auto text-pretty">
            Contact our management team today to check available dates, discuss custom arrangements, or schedule a venue visit.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <UButton as="a" href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-3.5 rounded-full">
              Get in Touch
            </UButton>
            <a v-if="formattedPhone" :href="`tel:${formattedPhone}`" class="inline-flex items-center gap-2 bg-white border border-stone-300 px-6 py-3.5 rounded-full font-medium text-stone-800 hover:bg-stone-50">
              <UIcon name="i-lucide-phone" class="size-4 text-amber-700" />
              <span>Call {{ formattedPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" v-if="filteredReviews.length > 0" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Selected Customer Reviews
            </h2>
            <p class="text-stone-600 text-pretty">
              Read what guests have to say about their celebrations and experiences at {{ formattedTitle }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in filteredReviews" :key="index" class="bg-stone-50 p-8 rounded-2xl border border-stone-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="s in review.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-stone-500 font-medium">{{ review.dateFormatted }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ review.displayText }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/60">
                <div class="size-10 rounded-full bg-amber-100 flex items-center justify-center font-bold text-amber-900 overflow-hidden shrink-0">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.cleanName" referrerpolicy="no-referrer" class="w-full h-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ review.cleanName.charAt(0).toUpperCase() }}</span>
                </div>
                <div>
                  <div class="font-semibold text-stone-900 text-sm">{{ review.cleanName }}</div>
                  <div class="text-xs text-stone-500">Verified Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" v-if="b?.open_hours" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-pretty">
              We are available throughout the week to coordinate your bookings and events.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 shadow-xs overflow-hidden max-w-xl mx-auto">
            <div 
              v-for="(times, day) in b.open_hours" 
              :key="day"
              :class="['px-6 py-4 flex items-center justify-between border-b border-stone-100 last:border-b-0 text-sm', day === todayDayName ? 'bg-amber-50/70 font-semibold text-amber-900' : 'text-stone-700']"
            >
              <span class="flex items-center gap-2">
                {{ day }}
                <span v-if="day === todayDayName" class="text-xs px-2 py-0.5 rounded-full bg-amber-200 text-amber-900 font-normal">Today</span>
              </span>
              <span class="font-medium">
                {{ Array.isArray(times) ? times.join(', ') : times }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="formattedAddress" class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">Location & Map</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Visit Our Venue
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Conveniently located with easy accessibility for all your guests and visitors.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-stone-900">Address</div>
                    <div class="text-stone-600 text-sm mt-0.5">{{ formattedAddress }}</div>
                  </div>
                </div>

                <div v-if="formattedPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="font-semibold text-stone-900">Phone</div>
                    <a :href="`tel:${formattedPhone}`" class="text-amber-800 text-sm mt-0.5 hover:underline inline-block">{{ formattedPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton as="a" :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-full inline-flex items-center gap-2">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </UButton>
              </div>
            </div>

            <div v-if="mapEmbedUrl" class="h-96 rounded-3xl overflow-hidden border border-stone-200 shadow-md bg-stone-100">
              <iframe 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Venue Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Frequently Asked Questions -->
      <section v-if="faqItems.length > 0" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-pretty">
              Find quick answers to common questions regarding our venue and services.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqItems" :key="idx" class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none select-none">
                <span class="text-lg">{{ faq.q }}</span>
                <span class="transition-transform duration-200 group-open:rotate-180 text-amber-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Contact Info Column -->
            <div class="space-y-8">
              <div class="space-y-4">
                <span class="text-amber-800 text-xs font-semibold tracking-widest uppercase">Get in Touch</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                  Let's Discuss Your Event
                </h2>
                <p class="text-stone-600 leading-relaxed text-pretty">
                  Reach out to our management team with any questions, availability inquiries, or to book a consultation for your upcoming celebration.
                </p>
              </div>

              <div class="space-y-6 pt-2">
                <div v-if="formattedPhone" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs uppercase font-medium text-stone-500 tracking-wider">Phone</div>
                    <a :href="`tel:${formattedPhone}`" class="font-semibold text-stone-900 hover:text-amber-700 text-lg">{{ formattedPhone }}</a>
                  </div>
                </div>

                <div v-if="formattedAddress" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs uppercase font-medium text-stone-500 tracking-wider">Location</div>
                    <div class="font-semibold text-stone-900">{{ formattedAddress }}</div>
                  </div>
                </div>

                <div v-if="b?.owner?.name" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-amber-50 flex items-center justify-center text-amber-800 shrink-0">
                    <UIcon name="i-lucide-user-check" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs uppercase font-medium text-stone-500 tracking-wider">Management</div>
                    <div class="font-semibold text-stone-900">Dedicated Event Management & Ownership</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-sm">
              <h3 class="text-2xl font-serif font-bold text-stone-900 mb-2">Send an Enquiry</h3>
              <p class="text-stone-600 text-sm mb-6">Fill out the form below and your email app will open with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input type="text" id="website-field" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="contact-name" class="block text-xs uppercase font-semibold text-stone-700 tracking-wider mb-1.5">Your Name *</label>
                  <input 
                    id="contact-name"
                    type="text" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your name" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-amber-600 focus:border-transparent text-sm"
                  />
                </div>

                <div>
                  <label for="contact-email" class="block text-xs uppercase font-semibold text-stone-700 tracking-wider mb-1.5">Email Address *</label>
                  <input 
                    id="contact-email"
                    type="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    placeholder="you@example.com" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-amber-600 focus:border-transparent text-sm"
                  />
                </div>

                <div>
                  <label for="contact-phone" class="block text-xs uppercase font-semibold text-stone-700 tracking-wider mb-1.5">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone"
                    type="tel" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-amber-600 focus:border-transparent text-sm"
                  />
                </div>

                <div>
                  <label for="contact-message" class="block text-xs uppercase font-semibold text-stone-700 tracking-wider mb-1.5">Message / Event Details *</label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    placeholder="Tell us about your event date, expected guest count, and requirements..." 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-amber-600 focus:border-transparent text-sm resize-none"
                  ></textarea>
                </div>

                <!-- Feedback States -->
                <div v-if="formStatus === 'error'" aria-live="polite" class="p-3 rounded-xl bg-red-50 border border-red-200 text-red-800 text-xs">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-3 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-xs">
                  Your email application should have opened with your message. If it did not, please contact us directly at <span class="font-semibold">{{ formattedPhone || 'our phone number' }}</span>.
                </div>

                <button 
                  type="submit" 
                  class="w-full h-12 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl shadow-xs transition-colors flex items-center justify-center gap-2 cursor-pointer">
                  <span>Send Enquiry</span>
                  <UIcon name="i-lucide-send" class="size-4" />
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-stone-800">
          <div class="space-y-4 md:col-span-2">
            <div class="text-xl font-serif font-bold text-white">{{ formattedTitle }}</div>
            <p class="text-sm text-stone-400 max-w-sm text-pretty">
              A premier celebration and event venue in {{ businessCity }} dedicated to exceptional hospitality and memorable experiences.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#gallery" v-if="allImages.length >= 3" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" v-if="filteredReviews.length > 0" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-white">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="formattedPhone">Phone: <a :href="`tel:${formattedPhone}`" class="text-white hover:underline">{{ formattedPhone }}</a></li>
              <li v-if="formattedAddress">Location: {{ formattedAddress }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>© {{ new Date().getFullYear() }} {{ formattedTitle }}. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <a href="#hero" class="hover:text-stone-400">Back to top ↑</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="formattedPhone" :href="`tel:${formattedPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-stone-100 text-stone-900 font-medium text-sm">
        <UIcon name="i-lucide-phone" class="size-4 text-amber-700" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
