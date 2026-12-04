<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Business Data (Single Source of Truth)
const business = {
  title: 'Elegance Marquee',
  category: 'Wedding venue',
  categories: ['Wedding venue'],
  description: '',
  status: '',
  price_range: '',
  phone: '+92 342 9292290',
  web_site: '',
  address: 'Missile Chowk, Beside KRL Community Hall Marquee Zone, Service Road W, Islamabad Expy, Islamabad, 45720, Pakistan',
  complete_address: {
    street: 'Missile Chowk, Beside KRL Community Hall Marquee Zone, Service Road W, Islamabad Expy',
    city: 'Islamabad',
    postal_code: '45720',
    state: '',
    country: 'PK',
    borough: ''
  },
  latitude: 33.623474099999996,
  longtitude: 73.1130752,
  timezone: 'Asia/Karachi',
  place_id: 'ChIJ6fPBGyvr3zgRT24TUqtuYDA',
  link: 'https://www.google.com/maps/place/Elegance+Marquee/data=!4m7!3m6!1s0x38dfeb2b1bc1f3e9:0x30606eab52136e4f!8m2!3d33.6234741!4d73.1130752!16s%2Fg%2F11p62313r1!19sChIJ6fPBGyvr3zgRT24TUqtuYDA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  reviews_link: '',
  review_count: 960,
  review_rating: 4.5,
  reviews_per_rating: {
    '1': 34,
    '2': 16,
    '3': 75,
    '4': 187,
    '5': 648
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfgsJQbxsCn5hdiczhAIkz2te0ZEhtQQsf7gwM2urZrnjiOO4QIv-fEcpYSiQGptJRPNGaIsKXDiPB5pX1NAx42EIZ1Kz8bYMaFAiIrTW5RiMxD69eHDzaqX26kUtsDndi0Lrf5GA=w426-h240-k-no',
  images: [],
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true },
        { name: 'Wheelchair accessible seating', enabled: true }
      ]
    }
  ],
  open_hours: {
    Monday: ['10 AM–11 PM'],
    Tuesday: ['10 AM–11 PM'],
    Wednesday: ['10 AM–11 PM'],
    Thursday: ['10 AM–11 PM'],
    Friday: ['10 AM–11 PM'],
    Saturday: ['10 AM–11 PM'],
    Sunday: ['10 AM–11 PM']
  },
  user_reviews: [
    {
      Name: 'malik muhammad arslan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUtDJkCRt-Fdd3SG0-X9xOQ3qyGS6bXzTevbLd4wJ0RCTcKd4gT=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'My experience at elegance marquee was extremely great. The food quality is too good. Alhamdulillah every buffet was always full and Owner Shehryar was present in the marquee for the whole 3 hours. The staff was extremely competent and great.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLe1QiVJ1HECt1c8tCcfjq1C6Cp2js2FeC0tqb8756oKXpP23X9qq391FRePFb23PjUnY7dPyfGYcHYwGBL_PiLPqugsNU4TvK-N9uj4eJfSymVznkDz0Ml7w-vzm4gVI7RN8SvWivzGLsdl=k-no'
      ],
      When: '2 months ago',
      published_at: '2026-09-20T13:02:09.989006Z',
      language: 'en',
      text_original: 'My experience at elegance marquee was extremely great. The food quality is too good. Alhamdulillah every buffet was always full and Owner Shehryar was present in the marquee for the whole 3 hours. The staff was extremely competent and great.'
    },
    {
      Name: 'Hijab Bilal',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLj-VCGqvaemgf4LWoCoAx6-RBF_ocKQPRgSk0756uRsMqrGw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'We recently had our Nikkah at Elegance Marquee, and honestly, it was such a beautiful experience! 🤍✨\n\nA special thank you to Ghulzaib for making everything so smooth and memorable for us. From the very beginning, he was extremely cooperative, humble, and professional. He personally made sure that every little detail was taken care of and treated us with so much respect and warmth. 🥹❤️\n\nThe whole team was amazing, the arrangements were beautiful, the food was great, and everything was managed so perfectly. We truly appreciate the effort, cooperation, and hospitality we received throughout the event.\n\nThank you so much, Ghulzaib and the entire Elegance Marquee team, for making our Nikkah day even more special and memorable\n\nspecial thank you to the entire Elegance Marquee team for being so cooperative, professional, and attentive throughout. They made sure every little detail was taken care of and treated us with so much warmth and respect. Their support made our special day completely stress-free and even more memorable.\n\nWe are genuinely grateful to Elegance Marquee for making our Nikah day so beautiful and unforgettable. Highly recommended for anyone looking for a perfect venue and exceptional service! 🤍✨',
      Images: null,
      When: '3 months ago',
      published_at: '2026-09-01T09:54:24.089872Z',
      language: 'en',
      text_original: 'We recently had our Nikkah at Elegance Marquee, and honestly, it was such a beautiful experience! 🤍✨\n\nA special thank you to Ghulzaib for making everything so smooth and memorable for us. From the very beginning, he was extremely cooperative, humble, and professional. He personally made sure that every little detail was taken care of and treated us with so much respect and warmth. 🥹❤️\n\nThe whole team was amazing, the arrangements were beautiful, the food was great, and everything was managed so perfectly. We truly appreciate the effort, cooperation, and hospitality we received throughout the event.\n\nThank you so much, Ghulzaib and the entire Elegance Marquee team, for making our Nikkah day even more special and memorable\n\nspecial thank you to the entire Elegance Marquee team for being so cooperative, professional, and attentive throughout. They made sure every little detail was taken care of and treated us with so much warmth and respect. Their support made our special day completely stress-free and even more memorable.\n\nWe are genuinely grateful to Elegance Marquee for making our Nikah day so beautiful and unforgettable. Highly recommended for anyone looking for a perfect venue and exceptional service! 🤍✨'
    },
    {
      Name: 'Sardar Atiq Rasheed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLIcuWlfyQA5AaJyAjD0Bq_FNihJFPwSqxuZAuG3up_Haw7Xw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "Today was my Barat festival in Elegance Marque. Everything was fantastic. Mmaager Rashid, and Honor Sherryar are very cooperative. It's was an outstanding event. All staff was too good. 💯 % recommended.",
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfWrMaFRhuUQqBkGwUUKSEUpTAjUfFGITONi9oNywzavHttnjzJTzZ_lp-qz4KUh7p9m9xiyJhLue80v7rKIBB3zm5D7TvsUaYy6n1WfTRBdqQZcaxW3AubF_9wb-ci3AmUgCa5BFksYP7A=k-no'
      ],
      When: '5 days ago',
      published_at: '2026-11-28T18:03:55.762712Z',
      language: 'en',
      text_original: "Today was my Barat festival in Elegance Marque. Everything was fantastic. Mmaager Rashid, and Honor Sherryar are very cooperative. It's was an outstanding event. All staff was too good. 💯 % recommended."
    },
    {
      Name: 'Nadeem Kayani',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXBXcKGG5rYaj30Yq4Dd13_TiGDY8oD2M3_aXlgAeMGvGayA38=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'We held our marriage functions on 6th, 7th, and 8th July, and everything was outstanding. The marquee was beautiful, the food was delicious, and both the quality and quantity of the food exceeded our expectations. There was more than enough for all our guests.\n\nThe service staff was highly professional, and the management was extremely cooperative throughout the event. Their rates were very reasonable considering the excellent service they provided.\n\nA special thanks to Mr. Shahryar, the owner of the property, who stayed with us until the end of every event to ensure everything went smoothly. His personal attention and dedication made a real difference.\n\nI sincerely appreciate the entire Mercury management and team for making our family event memorable. I highly recommend this venue to anyone looking for a beautiful place with excellent food, professional service, and great value for money.\n\nThank you to the entire team and management!',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLedOzUehou45h_QU0XOmQiIy31yKiU5WlXtr-PgwcBX-0tAf_S-NeROUa5TkWeRPtEu0zPi8LuH6kcnWbw3YZKTz1n7fJd2bF4RHK_8-v6-3JbBUU3s6PZtMrznTxIr2--iQA7vAXLE3ODv=k-no'
      ],
      When: 'Edited 3 months ago',
      published_at: '2026-07-09T17:46:29.81283Z',
      language: 'en',
      text_original: 'We held our marriage functions on 6th, 7th, and 8th July, and everything was outstanding. The marquee was beautiful, the food was delicious, and both the quality and quantity of the food exceeded our expectations. There was more than enough for all our guests.\n\nThe service staff was highly professional, and the management was extremely cooperative throughout the event. Their rates were very reasonable considering the excellent service they provided.\n\nA special thanks to Mr. Shahryar, the owner of the property, who stayed with us until the end of every event to ensure everything went smoothly. His personal attention and dedication made a real difference.\n\nI sincerely appreciate the entire Mercury management and team for making our family event memorable. I highly recommend this venue to anyone looking for a beautiful place with excellent food, professional service, and great value for money.\n\nThank you to the entire team and management!'
    },
    {
      Name: 'Value World International',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUi4BNmBJD35VXR_X4RD0b4C1h4p5sYgGGbVc_yEQPw75062BN-=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'I have had the opportunity to visit this marquee twice. The first time was around three years ago for a family wedding, and I had a very good experience, particularly with the quality of the food and the overall services.\n\nThe parking area is quite spacious, although additional space would make parking even more convenient, especially during larger events.\n\nI visited the marquee again last week for a business community meeting and once again had a positive experience. The food and services were good, and the seating arrangements were managed very aesthetically and efficiently.\n\nThe approach to the marquee is also quite convenient and accessible.\n\nOverall, it is a well-managed venue with good food, services, seating arrangements, and easy accessibility.',
      Images: null,
      When: '3 months ago',
      published_at: '2026-08-25T02:55:38.009417Z',
      language: 'en',
      text_original: 'I have had the opportunity to visit this marquee twice. The first time was around three years ago for a family wedding, and I had a very good experience, particularly with the quality of the food and the overall services.\n\nThe parking area is quite spacious, although additional space would make parking even more convenient, especially during larger events.\n\nI visited the marquee again last week for a business community meeting and once again had a positive experience. The food and services were good, and the seating arrangements were managed very aesthetically and efficiently.\n\nThe approach to the marquee is also quite convenient and accessible.\n\nOverall, it is a well-managed venue with good food, services, seating arrangements, and easy accessibility.'
    }
  ]
}

// Brand Style (Emerald Theme for Wedding Marquee)
const brandStyle = {
  '--brand': '#065f46',
  '--brand-dark': '#044e39',
  '--brand-soft': '#ecfdf5',
  '--brand-ink': '#065f46'
}

// Derived Address & Contacts
const fullAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.city,
    business.complete_address.postal_code,
    business.complete_address.country === 'PK' ? 'Pakistan' : business.complete_address.country
  ].filter(Boolean)
  return parts.join(', ') || business.address.replace(/\|/g, '').trim()
})

const cleanPhoneTel = computed(() => {
  if (!business.phone) return ''
  return 'tel:' + business.phone.replace(/[^\d+]/g, '')
})

const googleMapsDirectionsUrl = computed(() => {
  const lat = business.latitude
  const lng = business.longtitude
  if (lat && lng) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedSrc = computed(() => {
  if (business.latitude && business.longtitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longtitude}&output=embed`
  }
  return ''
})

// Images & Gallery Setup
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  brokenImages.value[url] = true
}

const heroImageUrl = computed(() => {
  if (!business.thumbnail) return ''
  // Upgrade size parameter for high-res hero display
  return business.thumbnail.replace(/=w\d+-h\d+-k-no/, '=w1200-k-no')
})

const galleryImages = computed(() => {
  const list: { url: string; caption: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({
      url: business.thumbnail.replace(/=w\d+-h\d+-k-no/, '=w800-k-no'),
      caption: 'Elegance Marquee Venue View',
      alt: `${business.title} – ${business.category}`
    })
  }
  business.user_reviews.forEach((rev) => {
    if (rev.Images && rev.Images.length > 0) {
      rev.Images.forEach((imgUrl) => {
        list.push({
          url: imgUrl.replace(/=k-no$/, '=w800-k-no'),
          caption: `Photo shared by ${rev.Name} on Google`,
          alt: `Photo shared by ${rev.Name} in a Google review`
        })
      })
    }
  })
  // Deduplicate
  const seen = new Set<string>()
  return list.filter((item) => {
    if (!item.url || seen.has(item.url)) return false
    seen.add(item.url)
    return true
  })
})

// Enabled Attributes
const enabledAttributes = computed(() => {
  const options: string[] = []
  business.about.forEach((group) => {
    group.options.forEach((opt) => {
      if (opt.enabled) options.push(opt.name)
    })
  })
  return options
})

// Rating Distribution Data
const ratingDistribution = computed(() => {
  const counts = business.reviews_per_rating
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map((star) => {
    const starKey = String(star) as keyof typeof counts
    const count = counts[starKey] || 0
    const percent = Math.round((count / total) * 100)
    return { star, count, percent }
  })
})

// Review Expansion
const expandedReviews = ref<Record<number, boolean>>({})
function toggleReviewExpand(idx: number) {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

function formatReviewDate(publishedAt: string) {
  if (!publishedAt) return ''
  const date = new Date(publishedAt)
  if (isNaN(date.getTime())) return ''
  return date.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}

// Hydration-Safe Day Highlight
const todayDayName = ref<string | null>(null)

// Mobile Menu State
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
  try {
    if (business.timezone) {
      todayDayName.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone
      }).format(new Date())
    }
  } catch {
    todayDayName.value = null
  }
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// SEO & Meta setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  description: `Book ${business.title}, Islamabad's premiere wedding & event marquee on Service Road W. Rated ${business.review_rating}/5 with over ${business.review_count} guest reviews for Nikkah, Barat & Banquets.`,
  ogTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  ogDescription: `Book ${business.title}, Islamabad's premiere wedding & event marquee on Service Road W. Rated ${business.review_rating}/5 with over ${business.review_count} guest reviews for Nikkah, Barat & Banquets.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category} in ${business.complete_address.city}`,
  twitterDescription: `Book ${business.title}, Islamabad's premiere wedding & event marquee on Service Road W. Rated ${business.review_rating}/5 with over ${business.review_count} guest reviews for Nikkah, Barat & Banquets.`
})

// Unconditional Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'EventVenue',
    name: business.title,
    telephone: business.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: business.latitude,
      longitude: business.longtitude
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 font-sans text-slate-800 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:text-(--brand-ink) focus:shadow-md focus:ring-2 focus:ring-(--brand) focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 border-b border-slate-200/80 bg-white/95 backdrop-blur-xs">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3.5 sm:px-6 lg:px-8">
        <a href="#hero" class="flex items-center gap-2 text-xl font-bold tracking-tight text-slate-900 focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
          <UIcon name="i-lucide-sparkles" class="size-6 text-(--brand-ink)" aria-hidden="true" />
          <span>{{ business.title }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden items-center gap-8 md:flex" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">About</a>
          <a href="#offerings" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">Services</a>
          <a href="#gallery" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">Gallery</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">Hours</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">Contact</a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden items-center gap-3 sm:flex">
          <a
            :href="cleanPhoneTel"
            class="inline-flex items-center gap-2 rounded-lg bg-(--brand) px-4 py-2 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden active:scale-[0.98]"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="inline-flex items-center justify-center rounded-lg p-2 text-slate-700 hover:bg-slate-100 focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-aria-expanded="isMobileMenuOpen"
        class="border-b border-slate-200 bg-white px-4 pt-2 pb-6 md:hidden"
        :class="isMobileMenuOpen ? 'block' : 'hidden'"
      >
        <nav class="flex flex-col gap-3" aria-label="Mobile Navigation">
          <a href="#about" class="rounded-md px-3 py-2.5 text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">About</a>
          <a href="#offerings" class="rounded-md px-3 py-2.5 text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Services</a>
          <a href="#gallery" class="rounded-md px-3 py-2.5 text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Gallery</a>
          <a href="#reviews" class="rounded-md px-3 py-2.5 text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="rounded-md px-3 py-2.5 text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Hours</a>
          <a href="#contact" class="rounded-md px-3 py-2.5 text-base font-medium text-slate-700 hover:bg-slate-100" @click="closeMobileMenu">Contact</a>
          <a
            :href="cleanPhoneTel"
            class="mt-2 inline-flex items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 py-3 text-base font-semibold text-white shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-white py-12 sm:py-20 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12 lg:gap-8">
            <!-- Left Copy Column -->
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3.5 py-1.5 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" aria-hidden="true" />
                <span>Service Road W, Islamabad Expressway</span>
              </div>

              <h1 class="mt-4 text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-balance">
                {{ business.title }}
              </h1>

              <p class="mt-4 text-lg text-slate-600 sm:text-xl text-pretty">
                Islamabad's distinguished wedding marquee for Nikkah, Barat, and grand celebrations. Renowned for rich buffet spreads, expansive parking, and attentive event management.
              </p>

              <!-- Star Rating Snippet -->
              <div class="mt-6 flex flex-wrap items-center gap-3">
                <div class="flex items-center gap-1 text-amber-500" aria-label="Rated 4.5 out of 5 stars">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                  <UIcon name="i-lucide-star-half" class="size-5 fill-current" aria-hidden="true" />
                </div>
                <span class="text-base font-bold text-slate-900">{{ business.review_rating }} / 5</span>
                <span class="text-sm text-slate-500">• Based on {{ business.review_count }} verified Google reviews</span>
              </div>

              <!-- Hero CTAs -->
              <div class="mt-8 flex flex-col gap-3 sm:flex-row sm:items-center">
                <a
                  :href="cleanPhoneTel"
                  class="inline-flex items-center justify-center gap-2.5 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-bold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden active:scale-[0.98]"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call Venue Direct</span>
                </a>
                <a
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2.5 rounded-xl border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-700 shadow-xs transition-colors hover:bg-slate-50 hover:text-slate-900 focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 shrink-0 text-slate-500" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Facts Chips -->
              <div class="mt-8 grid grid-cols-2 gap-4 border-t border-slate-100 pt-6 sm:grid-cols-3">
                <div>
                  <dt class="text-xs font-medium uppercase tracking-wider text-slate-400">Venue Capacity</dt>
                  <dd class="mt-1 text-sm font-semibold text-slate-800">Spacious Banquets</dd>
                </div>
                <div>
                  <dt class="text-xs font-medium uppercase tracking-wider text-slate-400">Accessibility</dt>
                  <dd class="mt-1 text-sm font-semibold text-slate-800">Wheelchair Ready</dd>
                </div>
                <div>
                  <dt class="text-xs font-medium uppercase tracking-wider text-slate-400">Catering</dt>
                  <dd class="mt-1 text-sm font-semibold text-slate-800">Full Buffet Services</dd>
                </div>
              </div>
            </div>

            <!-- Right Hero Image Column -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md overflow-hidden rounded-2xl bg-slate-100 p-2 shadow-lg ring-1 ring-slate-900/5 lg:max-w-none">
                <div v-if="heroImageUrl && !brokenImages[heroImageUrl]" class="aspect-4/3 overflow-hidden rounded-xl bg-slate-200">
                  <img
                    :src="heroImageUrl"
                    :alt="`${business.title} – ${business.category}`"
                    width="1200"
                    height="900"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="size-full object-cover"
                    @error="handleImageError(heroImageUrl)"
                  >
                </div>
                <div v-else class="flex aspect-4/3 flex-col items-center justify-center rounded-xl bg-(--brand-soft) p-8 text-center text-(--brand-ink)">
                  <UIcon name="i-lucide-building-2" class="size-16" aria-hidden="true" />
                  <p class="mt-4 text-xl font-bold">{{ business.title }}</p>
                  <p class="mt-1 text-sm text-slate-600">Islamabad, Pakistan</p>
                </div>

                <!-- Floating Venue Badge -->
                <div class="absolute bottom-6 left-6 right-6 rounded-xl border border-white/40 bg-white/90 p-4 shadow-md backdrop-blur-md">
                  <div class="flex items-center gap-3">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-calendar-heart" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs font-medium text-slate-500">Operating Hours</p>
                      <p class="text-sm font-bold text-slate-900">10:00 AM – 11:00 PM Daily</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-200 bg-slate-100/80 py-4">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-wrap items-center justify-around gap-y-4 gap-x-8 text-center sm:text-left">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-award" class="size-5 text-(--brand-ink)" aria-hidden="true" />
              <span class="text-sm font-medium text-slate-700"><strong>4.5 / 5 Rating</strong> (960 Reviews)</span>
            </div>
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-utensils" class="size-5 text-(--brand-ink)" aria-hidden="true" />
              <span class="text-sm font-medium text-slate-700"><strong>Fresh Buffet Quality</strong> &amp; Catering</span>
            </div>
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-car" class="size-5 text-(--brand-ink)" aria-hidden="true" />
              <span class="text-sm font-medium text-slate-700"><strong>Spacious Parking</strong> Facility</span>
            </div>
            <div v-if="todayDayName" class="flex items-center gap-2">
              <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" aria-hidden="true" />
              <span class="text-sm font-medium text-slate-700">Today ({{ todayDayName }}): <strong>10 AM – 11 PM</strong></span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12">
            <!-- Left Narrative -->
            <div class="lg:col-span-7">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                A Dedicated Setting for Unforgettable Celebrations
              </h2>
              <p class="mt-4 text-base leading-relaxed text-slate-600 sm:text-lg">
                Situated conveniently beside KRL Community Hall on the Islamabad Expressway, Elegance Marquee provides a well-managed venue for family weddings, Nikkah functions, Barat celebrations, and community gatherings.
              </p>
              <p class="mt-4 text-base leading-relaxed text-slate-600 sm:text-lg">
                Guests praise our generous food quality, continuous buffet service, aesthetic seating arrangements, and personal management attention throughout every 3-hour event block.
              </p>

              <!-- Enabled Attributes Grid -->
              <div v-if="enabledAttributes.length > 0" class="mt-8 border-t border-slate-200 pt-6">
                <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900">Venue Accessibility &amp; Comfort</h3>
                <ul class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-2">
                  <li v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-2.5 text-sm font-medium text-slate-700">
                    <div class="flex size-5 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-check" class="size-3.5 stroke-[3]" aria-hidden="true" />
                    </div>
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Right Visual Card -->
            <div class="lg:col-span-5">
              <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900">Venue Overview</h3>
                <dl class="mt-6 divide-y divide-slate-100">
                  <div class="flex justify-between py-3">
                    <dt class="text-sm text-slate-500">Category</dt>
                    <dd class="text-sm font-semibold text-slate-900">Wedding Venue / Marquee</dd>
                  </div>
                  <div class="flex justify-between py-3">
                    <dt class="text-sm text-slate-500">City &amp; Area</dt>
                    <dd class="text-sm font-semibold text-slate-900">Islamabad (Service Road W)</dd>
                  </div>
                  <div class="flex justify-between py-3">
                    <dt class="text-sm text-slate-500">Google Rating</dt>
                    <dd class="text-sm font-semibold text-slate-900">4.5 / 5.0 (960 reviews)</dd>
                  </div>
                  <div class="flex justify-between py-3">
                    <dt class="text-sm text-slate-500">Primary Event Types</dt>
                    <dd class="text-sm font-semibold text-slate-900">Nikkah, Barat, Corporate</dd>
                  </div>
                  <div class="flex justify-between py-3">
                    <dt class="text-sm text-slate-500">Parking</dt>
                    <dd class="text-sm font-semibold text-slate-900">Spacious On-Site Parking</dd>
                  </div>
                </dl>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="offerings" class="scroll-mt-24 bg-slate-100/60 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Event Functions &amp; Hosting Services
            </h2>
            <p class="mx-auto mt-4 max-w-2xl text-base text-slate-600 sm:text-lg text-pretty">
              Tailored event arrangements designed for high capacity, warm hospitality, and smooth execution.
            </p>
          </div>

          <div class="mt-12 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <!-- Offering 1 -->
            <div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-xs transition-shadow hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-heart-handshake" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">Wedding &amp; Nikkah Ceremonies</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                Complete hall setup for Barat festivals, Nikkah ceremonies, and family wedding receptions with dedicated on-site management support.
              </p>
            </div>

            <!-- Offering 2 -->
            <div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-xs transition-shadow hover:shadow-md">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-soup" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">Buffet Catering &amp; Dining</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                Generous food quality and quantity. Guests highlight fully stocked buffets maintained throughout the duration of your event.
              </p>
            </div>

            <!-- Offering 3 -->
            <div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-xs transition-shadow hover:shadow-md sm:col-span-2 lg:col-span-1">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-users" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">Corporate &amp; Community Gatherings</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                Aesthetically arranged seating for business community meetings, corporate conferences, and large social gatherings.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-start justify-between gap-4 md:flex-row md:items-end">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Photos Shared by Guests on Google
              </h2>
              <p class="mt-2 text-base text-slate-600">
                Real photos uploaded by visitors and hosts at Elegance Marquee.
              </p>
            </div>
          </div>

          <div class="mt-10 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <template v-for="(img, idx) in galleryImages" :key="idx">
              <div
                v-if="!brokenImages[img.url]"
                class="group relative aspect-4/3 overflow-hidden rounded-2xl bg-slate-100 shadow-xs ring-1 ring-slate-900/5"
              >
                <img
                  :src="img.url"
                  :alt="img.alt"
                  width="800"
                  height="600"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="size-full object-cover transition-transform duration-300 group-hover:scale-105 motion-reduce:transform-none"
                  @error="handleImageError(img.url)"
                >
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/70 via-transparent to-transparent p-4 flex items-end opacity-90">
                  <p class="text-xs font-medium text-white/90">{{ img.caption }}</p>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="bg-slate-900 py-16 text-white sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <h2 class="text-3xl font-extrabold tracking-tight sm:text-4xl">
              Why Hosts Recommend Elegance Marquee
            </h2>
            <p class="mt-4 text-base text-slate-300">
              Verified customer feedback highlights four key reasons families choose our marquee.
            </p>
          </div>

          <div class="mt-12 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <!-- Point 1 -->
            <div class="rounded-xl bg-slate-800/80 p-6 border border-slate-700">
              <UIcon name="i-lucide-utensils-crossed" class="size-8 text-emerald-400" aria-hidden="true" />
              <h3 class="mt-4 text-lg font-bold text-white">Generous Buffet Catering</h3>
              <p class="mt-2 text-xs leading-relaxed text-slate-300">
                "Alhamdulillah every buffet was always full... The food quality is too good."
              </p>
              <span class="mt-3 block text-[11px] text-emerald-400">— Reviewer Malik M. Arslan</span>
            </div>

            <!-- Point 2 -->
            <div class="rounded-xl bg-slate-800/80 p-6 border border-slate-700">
              <UIcon name="i-lucide-user-check" class="size-8 text-emerald-400" aria-hidden="true" />
              <h3 class="mt-4 text-lg font-bold text-white">Attentive On-Site Hosting</h3>
              <p class="mt-2 text-xs leading-relaxed text-slate-300">
                "Special thank you to Ghulzaib... He personally made sure that every little detail was taken care of."
              </p>
              <span class="mt-3 block text-[11px] text-emerald-400">— Reviewer Hijab Bilal</span>
            </div>

            <!-- Point 3 -->
            <div class="rounded-xl bg-slate-800/80 p-6 border border-slate-700">
              <UIcon name="i-lucide-map" class="size-8 text-emerald-400" aria-hidden="true" />
              <h3 class="mt-4 text-lg font-bold text-white">Convenient Location &amp; Parking</h3>
              <p class="mt-2 text-xs leading-relaxed text-slate-300">
                "The parking area is quite spacious... The approach to the marquee is also quite convenient."
              </p>
              <span class="mt-3 block text-[11px] text-emerald-400">— Reviewer Value World Int.</span>
            </div>

            <!-- Point 4 -->
            <div class="rounded-xl bg-slate-800/80 p-6 border border-slate-700">
              <UIcon name="i-lucide-accessibility" class="size-8 text-emerald-400" aria-hidden="true" />
              <h3 class="mt-4 text-lg font-bold text-white">Full Accessibility</h3>
              <p class="mt-2 text-xs leading-relaxed text-slate-300">
                Equipped with wheelchair-accessible entrances, parking, restrooms, and seating for all attendees.
              </p>
              <span class="mt-3 block text-[11px] text-emerald-400">— Verified Venue Specification</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-start gap-12 lg:grid-cols-12">
            <!-- Left: Overall Rating & Bar Chart -->
            <div class="lg:col-span-4">
              <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-xs sticky top-28">
                <h2 class="text-2xl font-bold text-slate-900">Selected Google Reviews</h2>
                <div class="mt-4 flex items-baseline gap-3">
                  <span class="text-5xl font-extrabold text-slate-900">{{ business.review_rating }}</span>
                  <div>
                    <div class="flex items-center text-amber-500" aria-label="Rated 4.5 out of 5 stars">
                      <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                      <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                      <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                      <UIcon name="i-lucide-star" class="size-5 fill-current" aria-hidden="true" />
                      <UIcon name="i-lucide-star-half" class="size-5 fill-current" aria-hidden="true" />
                    </div>
                    <p class="mt-1 text-xs text-slate-500">Based on {{ business.review_count }} total ratings</p>
                  </div>
                </div>

                <!-- Breakdown Bars -->
                <div class="mt-6 space-y-2.5">
                  <div v-for="item in ratingDistribution" :key="item.star" class="flex items-center gap-3 text-xs">
                    <span class="w-12 font-medium text-slate-600">{{ item.star }} stars</span>
                    <div class="h-2.5 grow overflow-hidden rounded-full bg-slate-100">
                      <div class="h-full rounded-full bg-amber-400" :style="{ width: `${item.percent}%` }" />
                    </div>
                    <span class="w-8 text-right font-medium text-slate-500">{{ item.count }}</span>
                  </div>
                </div>

                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="mt-6 inline-flex w-full items-center justify-center gap-2 rounded-xl border border-slate-300 bg-white py-2.5 text-sm font-semibold text-slate-700 shadow-xs transition-colors hover:bg-slate-50"
                >
                  <span>Read all reviews on Google</span>
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Right: Review Cards List -->
            <div class="lg:col-span-8 space-y-6">
              <div
                v-for="(rev, idx) in business.user_reviews"
                :key="idx"
                class="rounded-2xl border border-slate-200 bg-white p-6 shadow-xs transition-shadow hover:shadow-md"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.ProfilePicture && !brokenImages[rev.ProfilePicture]"
                      :src="rev.ProfilePicture"
                      :alt="rev.Name"
                      width="44"
                      height="44"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-11 rounded-full object-cover border border-slate-200"
                      @error="handleImageError(rev.ProfilePicture)"
                    >
                    <div v-else class="flex size-11 items-center justify-center rounded-full bg-(--brand-soft) text-sm font-bold text-(--brand-ink)">
                      {{ rev.Name.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="text-base font-bold text-slate-900">{{ rev.Name }}</h3>
                      <p class="text-xs text-slate-500">{{ formatReviewDate(rev.published_at) }}</p>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex text-amber-400">
                    <UIcon v-for="s in rev.Rating" :key="s" name="i-lucide-star" class="size-4 fill-current" aria-hidden="true" />
                  </div>
                </div>

                <div class="mt-4">
                  <p
                    class="text-sm leading-relaxed text-slate-700 whitespace-pre-line"
                    :class="!expandedReviews[idx] ? 'line-clamp-4' : ''"
                  >
                    {{ rev.text_original || rev.Description }}
                  </p>
                  <button
                    v-if="(rev.text_original || rev.Description).length > 250"
                    type="button"
                    class="mt-2 text-xs font-bold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                    @click="toggleReviewExpand(idx)"
                  >
                    {{ expandedReviews[idx] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 bg-slate-100/60 py-16 sm:py-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Operating Schedule
            </h2>
            <p class="mt-2 text-base text-slate-600">
              Elegance Marquee opens daily to facilitate event management and client site visits.
            </p>
          </div>

          <div class="mt-10 overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-xs">
            <div class="divide-y divide-slate-100">
              <div
                v-for="(ranges, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="todayDayName === day ? 'bg-(--brand-soft)/70 font-semibold text-(--brand-ink)' : 'hover:bg-slate-50'"
              >
                <div class="flex items-center gap-3">
                  <span class="text-sm font-medium text-slate-900">{{ day }}</span>
                  <span v-if="todayDayName === day" class="rounded-full bg-(--brand) px-2 py-0.5 text-[10px] font-bold text-white">
                    Today
                  </span>
                </div>
                <div class="text-sm text-slate-700">
                  <span v-for="(r, i) in ranges" :key="i">{{ r }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Map Section -->
      <section id="visit" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12">
            <!-- Left Info -->
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Location &amp; Access
              </h2>
              <p class="mt-4 text-base text-slate-600">
                Conveniently situated along the Service Road West of Islamabad Expressway, offering smooth access for guests traveling from all parts of the twin cities.
              </p>

              <dl class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <dt class="text-xs font-medium uppercase tracking-wider text-slate-400">Full Address</dt>
                    <dd class="mt-1 text-sm font-semibold text-slate-900 leading-normal">{{ fullAddress }}</dd>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <dt class="text-xs font-medium uppercase tracking-wider text-slate-400">Direct Contact</dt>
                    <dd class="mt-1 text-sm font-semibold text-slate-900">
                      <a :href="cleanPhoneTel" class="hover:underline">{{ business.phone }}</a>
                    </dd>
                  </div>
                </div>
              </dl>

              <div class="mt-8 flex flex-wrap gap-4">
                <a
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 rounded-xl bg-(--brand) px-5 py-3 text-sm font-bold text-white shadow-xs hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 rounded-xl border border-slate-300 bg-white px-5 py-3 text-sm font-semibold text-slate-700 shadow-xs hover:bg-slate-50 transition-colors"
                >
                  <UIcon name="i-lucide-map" class="size-4" aria-hidden="true" />
                  <span>View on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Embedded Map -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 shadow-md aspect-16/10">
                <iframe
                  v-if="mapEmbedSrc"
                  :src="mapEmbedSrc"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                  class="size-full"
                />
                <div v-else class="flex size-full flex-col items-center justify-center p-8 text-center text-slate-500">
                  <UIcon name="i-lucide-map-pin-off" class="size-12" aria-hidden="true" />
                  <p class="mt-2 text-sm">Map preview unavailable</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Banner -->
      <section id="contact" class="scroll-mt-24 bg-(--brand-soft) py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
            Plan Your Special Event Today
          </h2>
          <p class="mx-auto mt-3 max-w-xl text-base text-slate-700 sm:text-lg">
            Connect directly with venue management to check hall availability, discuss buffet menus, or schedule an in-person tour.
          </p>

          <div class="mt-8 flex flex-col items-center justify-center gap-4 sm:flex-row">
            <a
              :href="cleanPhoneTel"
              class="inline-flex items-center gap-3 rounded-xl bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden active:scale-[0.98]"
            >
              <UIcon name="i-lucide-phone" class="size-6 shrink-0" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>

            <a
              :href="googleMapsDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-3 rounded-xl border border-slate-300 bg-white px-8 py-4 text-lg font-semibold text-slate-800 shadow-xs transition-colors hover:bg-slate-50"
            >
              <UIcon name="i-lucide-navigation" class="size-6 shrink-0 text-(--brand-ink)" aria-hidden="true" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-white py-12 text-slate-600">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
          <!-- Col 1: Identity -->
          <div>
            <span class="text-lg font-bold text-slate-900">{{ business.title }}</span>
            <p class="mt-2 text-xs leading-relaxed text-slate-500">
              Wedding venue in Islamabad, Pakistan. Offering dedicated hall management for wedding functions, Nikkah, Barat, and community banquets.
            </p>
          </div>

          <!-- Col 2: Navigation -->
          <div>
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-900">Navigation</h3>
            <ul class="mt-3 space-y-2 text-sm">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Venue</a></li>
              <li><a href="#offerings" class="hover:text-(--brand-ink)">Event Services</a></li>
              <li><a href="#gallery" class="hover:text-(--brand-ink)">Guest Photos</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-(--brand-ink)">Opening Schedule</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact & Hours -->
          <div>
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-900">Contact &amp; Hours</h3>
            <ul class="mt-3 space-y-2 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-400" aria-hidden="true" />
                <a :href="cleanPhoneTel" class="hover:underline">{{ business.phone }}</a>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0 text-slate-400" aria-hidden="true" />
                <span>10:00 AM – 11:00 PM Daily</span>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-400 mt-0.5" aria-hidden="true" />
                <span class="text-xs text-slate-500">{{ fullAddress }}</span>
              </li>
            </ul>
          </div>

          <!-- Col 4: Map Link -->
          <div>
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-900">Find Us Online</h3>
            <p class="mt-2 text-xs text-slate-500">
              Verified local business profile on Google Maps with 960+ guest reviews.
            </p>
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="mt-4 inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) hover:underline"
            >
              <span>View Google Maps Listing</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
            </a>
          </div>
        </div>

        <div class="mt-12 border-t border-slate-100 pt-6 text-center text-xs text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
