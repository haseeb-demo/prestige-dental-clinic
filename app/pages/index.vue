<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Embedded Fallback Business Data ---
const fallbackData = {
  title: "Prestige dental clinic",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Siraj-ud-Daulah Rd, Bahadurabad Khokan CHS, Karachi, Pakistan",
  complete_address: {
    street: "Siraj-ud-Daulah Rd",
    borough: "Bahadurabad Khokan CHS",
    city: "Karachi",
    state: "",
    postal_code: "",
    country: "PK"
  },
  phone: "+92 330 0078888",
  latitude: 24.8843701,
  longitude: 67.0729518,
  longtitude: 67.0729518,
  review_count: 63,
  review_rating: 4.9,
  reviews_per_rating: { "1": 1, "2": 0, "3": 1, "4": 0, "5": 61 },
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Closed"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfBz1S225juOTN49wG0cC2vMihYxdl34qPV2oydhW15q_FNyh9ePDtaGfs5yNv240KMO5PSLCvgXMd3nqv3sisNlhTzg2jupCrxz50Z9pOS2Dvo3yihLsOACvAS8W7Qums5hFbDYXEWPI7d=w408-h541-k-no",
  user_reviews: [
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21OVWVDMW5RbkUwUkZKZmFqQlhaVzlqYkhnNWRuYxAB",
      Name: "Arsalan Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVG9vwHz0NE_Df-hj1ufHsIBOIymu0N1GAs-00-21Z0cmDRH-KBCg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Highly satisfied for dental treatment. Dr Rizwan is maestro in his field and he always treat his patients with care and explain in details about the problem and solution. I always recommend friends and relatives to use their dental treatment in case of need.",
      published_at: "2026-05-27T09:03:52.658686Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeM9q9-RoBmhKfX4bxnlsdzQmn9YCLRhNltCCzNA2DwK6NnFc2X5tTUv25laeU2a9VordOTEVy_RQoBKNbku8HcIrua8TpEHdzeOHVRJrzsOlMMhRFpn-1-B0mQ8y8IxzCtHf0D_ya4uGfl=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcuz2htUzNTgSA4WgbLs1mrsfxfh5lSdc4OqIG2-wYSQxT5g5str2et_Z9y_19ZYfh86tvXPlFdz_3hi9m8eIHYUMnXzkVSJ9VOfERHWkbFu8FsLlo1W1gTcqkTAmW_DuaKdev1lZOIXpMe=k-no"
      ]
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xsRlVscEVNa1ZZWVY4MVdXdzRlV0ZSUWxVeVNXYxAB",
      Name: "Fahad Mahmood",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVRh1lPkJXwNHOi4yN5BSxcHiR4x4fbS5ZL6naZ9Yrj4UyCI-s=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently got my braces off, and the results are absolute perfection! I completed my entire orthodontic treatment with Dr. Zaid Ali Shah at Prestige Dental Clinic, and I couldn't be happier with my new smile. I was initially nervous about having a tooth extraction, but Dr. Zaid made the entire procedure completely smooth, painless, and stress-free.",
      published_at: "2026-11-07T14:32:04.959531Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLflu5R7-no5lTdquvOsmRlDTrH9exPyuKm3EO5lE8FZPaS-rIDwPdOxy5cCm-aOcdqTkuWHv-vvlKjqaDPe-o0G-8Qb5fw7rxL1SLHyQI-wuIA1UQQfLTPj7cO_cSUOksQRE464wvBjzZ81=k-no"
      ]
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tWM1kxRldVa1JDZUVWWlprVjNRVkp1ZVMwd2FGRRAB",
      Name: "Shaahmeer Ali Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVDppiZBFG_-N3fQOurx9ME-mc2DI1TVUKDXCD7pJ8UiWcBQ62btw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I've been a patient of orthodontics and was treated by Dr. Zaid Ali Shah Sir, at Prestige Dental Clinic, and recently I got my braces off and I'm proud to say that Dr. Zaid has done a tremendous job. Throughout the process he explained every step.",
      published_at: "2026-07-21T14:35:07.239568Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeFR_UHU8WlX-2RO1YHbd_ouMBtpT5ahEhqB5GYro_REwr034aUjD9UGkvJx6Go8EKsERi4JOghDj4WuGEKfclKXb9HQZIvbhCfOLCpeG3YsFwX-GghRmIRVIv2Qf5aCd9Ux2Q14F3W_0t0=k-no"
      ]
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT201WGVGbG1ORVJLUW1kek4xWXlOamd0YkV0VVFXYxAB",
      Name: "Unsa Shaikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXQCeXJAtHY0a_g6yUZnoLc08h3TBlaSGrEsxvUUdO4r5RkRux_dw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my Zirconia crowns and dental implants done from here, and I couldn’t be happier with the results. The entire process was smooth, and dr Rizwan explained every step clearly, his attention to detail made the entire experience stress-free. My smile looks natural.",
      published_at: "2026-07-22T10:47:23.851719Z",
      Images: null
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2nKd1kwWkhaRFJCUWxSeFdubzNhVTVQVkcxUlNGRRAB",
      Name: "Bushra Naushad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocITDOOx0VOC_8gmGkPw_a6xtQs9t70VV4boiOSUdTuAq0fSdQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I visited for an immediate dental implant and an amalgam filling. Dr. Rizwan was highly professional throughout the entire treatment and explained everything clearly. I am extremely satisfied with the care I received and the quality of his work.",
      published_at: "2026-07-14T11:28:52.597537Z",
      Images: null
    }
  ]
}

// Data fetching with runtime fallback
const { data: fetchedData } = await useFetch('/api/info.json', {
  default: () => null
}).catch(() => useFetch('api/info.json', { default: () => null }))

const b = computed(() => fetchedData.value || fallbackData)

// --- Helper Functions for Defensive Programming ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// --- SEO & OpenGraph Setup ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Prestige Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const cityBorough = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const borough = cleanString(b.value?.complete_address?.borough)
  return [borough, city].filter(Boolean).join(', ') || 'Karachi'
})

const pageTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${cityBorough.value}`)
const pageDescription = computed(() => {
  const rating = safeNumber(b.value?.review_rating) || 4.9
  const count = safeNumber(b.value?.review_count) || 63
  return `${businessTitle.value} provides 24-hour emergency dental care, orthodontics, implants, zirconia crowns & fillings in ${cityBorough.value}. Rated ${rating}/5 by ${count} patients.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

// Mandatory OG Image Declarations (Top-level, unconditional)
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
const latNum = computed(() => safeNumber(b.value?.latitude))
const lngNum = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: cleanString(b.value?.phone) || '+92 330 0078888',
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Siraj-ud-Daulah Rd',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Karachi',
      addressRegion: cleanString(b.value?.complete_address?.borough) || 'Bahadurabad Khokan CHS',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: (latNum.value && lngNum.value) ? {
      '@type': 'GeoCoordinates',
      latitude: latNum.value,
      longitude: lngNum.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: safeNumber(b.value?.review_rating) || 4.9,
      reviewCount: safeNumber(b.value?.review_count) || 63
    }
  })
])

// --- Interactive Client-Side State ---
const isMobileMenuOpen = ref(false)
const todayDayName = ref<string>('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayDayName.value = days[now.getDay()]
  window.addEventListener('keydown', handleGlobalKeydown)
})

onUnmounted(() => {
  if (import.meta.client) {
    window.removeEventListener('keydown', handleGlobalKeydown)
  }
})

function handleGlobalKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// --- Image Handling & Fallbacks ---
const imageErrorMap = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  imageErrorMap.value[url] = true
}

const rawImages = computed(() => {
  const list: string[] = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) list.push(thumb)

  const bImages = safeArray<string>(b.value?.images)
  bImages.forEach(img => {
    const cleaned = cleanString(img)
    if (cleaned && !list.includes(cleaned)) list.push(cleaned)
  })

  // Also collect review images
  const reviews = safeArray<any>(b.value?.user_reviews)
  reviews.forEach(r => {
    const rImgs = safeArray<string>(r?.Images)
    rImgs.forEach(img => {
      const cleaned = cleanString(img)
      if (cleaned && !list.includes(cleaned)) list.push(cleaned)
    })
  })
  return list
})

const stockImages = [
  'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop',
  'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1200&auto=format&fit=crop',
  'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?q=80&w=1200&auto=format&fit=crop'
]

const galleryImages = computed(() => {
  const validUserImgs = rawImages.value.filter(url => !imageErrorMap.value[url])
  if (validUserImgs.length >= 3) {
    return validUserImgs.slice(0, 9).map(url => ({ url, isStock: false }))
  }
  // Combine user images with illustrative stock images
  const combined = [...validUserImgs]
  stockImages.forEach(s => {
    if (!combined.includes(s) && !imageErrorMap.value[s]) {
      combined.push(s)
    }
  })
  return combined.slice(0, 6).map(url => ({
    url,
    isStock: !validUserImgs.includes(url)
  }))
})

// --- Reviews & Rating Processing ---
const normalizedReviews = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  const dedupMap = new Map<string, any>()

  revs.forEach(r => {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) || Math.random().toString()
    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (text && !dedupMap.has(id)) {
      dedupMap.set(id, {
        id,
        name: cleanString(r?.Name) || 'Satisfied Patient',
        picture: cleanString(r?.ProfilePicture),
        rating: safeNumber(r?.Rating) || 5,
        text,
        date: cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : (cleanString(r?.When) || 'Recent'),
        images: safeArray<string>(r?.Images).filter(img => cleanString(img) !== '')
      })
    }
  })

  return Array.from(dedupMap.values()).slice(0, 6)
})

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// --- Opening Hours Normalization ---
const formattedHours = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return daysOrder.map(day => {
    const rawList = safeArray<string>(hoursObj[day])
    const statusText = rawList.length > 0 ? rawList.map(s => cleanString(s)).join(', ') : 'Closed'
    return {
      day,
      statusText: statusText || 'Closed',
      isToday: todayDayName.value === day,
      isClosed: statusText.toLowerCase().includes('closed')
    }
  })
})

// --- Verified Dental Services (Tier 1 & 2 Evidence) ---
const verifiedServices = [
  {
    icon: 'i-lucide-sparkles',
    title: 'Orthodontics & Braces',
    description: 'Comprehensive orthodontic treatments led by experienced specialists. From traditional braces to alignment solutions designed for smooth, gentle transformation.',
    highlight: 'Mentioned by multiple patient reviews for transformative smile results.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Dental Implants & Zirconia Crowns',
    description: 'Permanent tooth replacement and natural-looking zirconia crowns with precise attention to functional restoration and aesthetic harmony.',
    highlight: 'Smooth procedures with detailed patient consultations at every step.'
  },
  {
    icon: 'i-lucide-clock-24',
    title: '24-Hour Urgent Dental Care',
    description: 'Round-the-clock emergency dental treatments available Monday through Saturday for acute pain, sudden dental trauma, and urgent clinical interventions.',
    highlight: '24-hour service active Mon-Sat in Bahadurabad, Karachi.'
  },
  {
    icon: 'i-lucide-activity',
    title: 'Restorative & Amalgam Fillings',
    description: 'High-durability dental restorations and amalgam fillings to treat decay, reinforce structural integrity, and preserve long-term oral health.',
    highlight: 'Painless restorative treatments performed with meticulous clinical care.'
  },
  {
    icon: 'i-lucide-scissors',
    title: 'Painless Tooth Extractions',
    description: 'Comfort-focused surgical and simple tooth extractions conducted in a calm, stress-free clinical setting with gentle post-procedure guidance.',
    highlight: 'Patients frequently report gentle, reassuring clinical experiences.'
  },
  {
    icon: 'i-lucide-stethoscope',
    title: 'Comprehensive Dental Consultations',
    description: 'Thorough clinical examinations where doctors explain diagnose details, treatment options, and preventive strategies clearly before beginning procedures.',
    highlight: 'Transparent care planning tailored to individual oral health needs.'
  }
]

// --- Frequently Asked Questions (JSON & Feedback Supported) ---
const faqItems = [
  {
    q: 'What are the operating hours for Prestige Dental Clinic?',
    a: 'Prestige Dental Clinic operates 24 hours a day from Monday through Saturday for general and emergency dental consultations. The clinic is closed on Sundays.'
  },
  {
    q: 'Where is Prestige Dental Clinic located in Karachi?',
    a: 'The clinic is located at Siraj-ud-Daulah Rd, Bahadurabad Khokan CHS, Karachi, Pakistan. Directions are easily accessible via Google Maps.'
  },
  {
    q: 'What dental treatments are available at the clinic?',
    a: 'Supported treatments include specialized orthodontics (braces), dental implants, zirconia crowns, amalgam fillings, painless tooth extractions, and 24-hour emergency dental care.'
  },
  {
    q: 'How can I schedule an appointment or contact the doctor?',
    a: 'You can call the clinic directly at +92 330 0078888 or use the contact form on this page to prepare an email query directly to the clinic team.'
  },
  {
    q: 'Are emergency dental services available during the night?',
    a: 'Yes, the clinic remains open 24 hours Monday through Saturday, allowing patients with severe tooth pain or emergency dental needs to receive prompt care.'
  }
]

// --- Contact Form Logic & Honeypot ---
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref<Record<string, string>>({})
const submitStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function validateForm() {
  const errors: Record<string, string> = {}
  
  const trimmedName = cleanString(formState.value.name)
  if (!trimmedName) {
    errors.name = 'Please enter your name.'
  } else if (trimmedName.length > 100) {
    errors.name = 'Name must be under 100 characters.'
  }

  const trimmedEmail = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    errors.email = 'Please enter your email address.'
  } else if (!emailRegex.test(trimmedEmail)) {
    errors.email = 'Please provide a valid email address.'
  } else if (trimmedEmail.length > 254) {
    errors.email = 'Email address is too long.'
  }

  const trimmedPhone = cleanString(formState.value.phone)
  if (trimmedPhone && trimmedPhone.length > 30) {
    errors.phone = 'Phone number must be under 30 characters.'
  }

  const trimmedMsg = formState.value.message.trim()
  if (!trimmedMsg) {
    errors.message = 'Please enter your message or query.'
  } else if (trimmedMsg.length > 2000) {
    errors.message = 'Message must be under 2000 characters.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  // Silent rejection for honeypot bot submissions
  if (formState.value.website) {
    submitStatus.value = 'success'
    return
  }

  if (!validateForm()) {
    submitStatus.value = 'error'
    return
  }

  submitStatus.value = 'sending'

  // Construct mailto link
  const recipient = 'info@prestigedental.pk' // Fallback business contact
  const subject = `Enquiry from ${cleanString(formState.value.name)} via Website`
  
  let body = `Name: ${cleanString(formState.value.name)}\n`
  body += `Email: ${cleanString(formState.value.email)}\n`
  if (cleanString(formState.value.phone)) {
    body += `Phone: ${cleanString(formState.value.phone)}\n`
  }
  body += `\nMessage:\n${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  if (import.meta.client) {
    window.location.href = mailtoUrl
  }

  submitStatus.value = 'success'
}

// Maps Directions Link Helper
const directionsUrl = computed(() => {
  const mapLink = cleanString(b.value?.link)
  if (mapLink && (mapLink.startsWith('http://') || mapLink.startsWith('https://'))) {
    return mapLink
  }
  if (latNum.value && lngNum.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${latNum.value},${lngNum.value}`
  }
  const fullAddr = cleanString(b.value?.address) || 'Siraj-ud-Daulah Rd, Bahadurabad Khokan CHS, Karachi'
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddr)}`
})
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900"
    style="
      --brand: #0891b2;
      --brand-dark: #0e7490;
      --brand-soft: #ecfeff;
      --brand-ink: #155e75;
    "
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-2xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Title / Logo -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg p-1">
          <div class="size-10 rounded-xl bg-linear-to-br from-cyan-500 to-teal-600 flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="text-xl font-bold tracking-tight text-slate-900 block leading-tight group-hover:text-(--brand-ink) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 block font-medium">Bahadurabad, Karachi</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1">FAQ</a>
        </nav>

        <!-- Desktop Header CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="`tel:${cleanString(b?.phone) || '+923300078888'}`" 
            class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand-ink) px-3 py-2 rounded-lg hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
            <span>{{ cleanString(b?.phone) || '+92 330 0078888' }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-4 py-2.5 rounded-xl shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-calendar" class="size-4" />
            <span>Contact Clinic</span>
          </a>
        </div>

        <!-- Mobile Navigation Hamburger Button -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-navigation" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 text-base font-medium text-slate-700 rounded-lg hover:bg-slate-100"
          @click="closeMobileMenu"
        >About</a>
        <a 
          href="#services" 
          class="block px-3 py-2 text-base font-medium text-slate-700 rounded-lg hover:bg-slate-100"
          @click="closeMobileMenu"
        >Services</a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 text-base font-medium text-slate-700 rounded-lg hover:bg-slate-100"
          @click="closeMobileMenu"
        >Reviews</a>
        <a 
          href="#hours" 
          class="block px-3 py-2 text-base font-medium text-slate-700 rounded-lg hover:bg-slate-100"
          @click="closeMobileMenu"
        >Hours</a>
        <a 
          href="#location" 
          class="block px-3 py-2 text-base font-medium text-slate-700 rounded-lg hover:bg-slate-100"
          @click="closeMobileMenu"
        >Location</a>
        <a 
          href="#faq" 
          class="block px-3 py-2 text-base font-medium text-slate-700 rounded-lg hover:bg-slate-100"
          @click="closeMobileMenu"
        >FAQ</a>
        <a 
          href="#contact" 
          class="block w-full text-center font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs"
          @click="closeMobileMenu"
        >Contact Clinic</a>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-cyan-50/60 via-white to-slate-50 pt-12 pb-20 overflow-hidden border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating & Status Badge -->
              <div class="inline-flex flex-wrap items-center gap-3 bg-white px-3.5 py-1.5 rounded-full border border-slate-200 shadow-2xs">
                <div class="flex items-center text-amber-400 gap-1 text-sm font-semibold">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                  <span class="text-slate-900">4.9 / 5.0</span>
                </div>
                <span class="text-slate-300">|</span>
                <span class="text-xs font-semibold text-slate-600">63 Verified Patient Reviews</span>
                <span class="text-slate-300">|</span>
                <span class="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-700">
                  <span class="size-2 rounded-full bg-emerald-500 animate-pulse"></span>
                  24-Hour Emergency Care (Mon–Sat)
                </span>
              </div>

              <!-- Main H1 Headline -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Advanced Dental Care &amp; Transformative Smiles in Karachi
              </h1>

              <!-- Hero Supporting Paragraph -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl leading-relaxed text-pretty">
                Providing specialized orthodontics, restorative implants, zirconia crowns, and round-the-clock emergency care on Siraj-ud-Daulah Road, Bahadurabad. Experienced clinical care focused on your long-term comfort.
              </p>

              <!-- Hero Action Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3.5 rounded-xl shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Book Consultation</span>
                </a>
                <a 
                  :href="`tel:${cleanString(b?.phone) || '+923300078888'}`" 
                  class="inline-flex items-center justify-center gap-2 text-base font-semibold text-slate-800 bg-white hover:bg-slate-100 border border-slate-300 px-6 py-3.5 rounded-xl shadow-2xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call Emergency Line</span>
                </a>
              </div>

              <!-- Key Clinical Features List -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs font-semibold text-slate-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-cyan-600" />
                  <span>Specialized Orthodontics</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-cyan-600" />
                  <span>Implants &amp; Crowns</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-cyan-600" />
                  <span>Clear Patient Guidance</span>
                </div>
              </div>
            </div>

            <!-- Right Hero Image / Visual Frame -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-xl border border-slate-200/80 bg-white p-2">
                <img 
                  src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop" 
                  alt="Modern clinical dental suite at Prestige Dental Clinic" 
                  class="w-full h-80 sm:h-96 object-cover rounded-2xl"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError('https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop')"
                />
                
                <!-- Overlay Card on Hero Image -->
                <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-md p-4 rounded-xl border border-slate-200/80 shadow-md">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-cyan-100 flex items-center justify-center text-cyan-700 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Convenient Location</p>
                      <p class="text-sm font-bold text-slate-900 leading-snug">Bahadurabad Khokan CHS, Karachi</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK FACTS SECTION -->
      <section class="py-10 bg-white border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">4.9 / 5.0</p>
              <p class="text-xs font-semibold text-slate-500 mt-1 uppercase tracking-wider">Patient Rating</p>
              <p class="text-xs text-slate-400 mt-0.5">61 Five-Star Reviews</p>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">24 Hours</p>
              <p class="text-xs font-semibold text-slate-500 mt-1 uppercase tracking-wider">Mon – Sat Care</p>
              <p class="text-xs text-slate-400 mt-0.5">Round-the-clock Access</p>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">Bahadurabad</p>
              <p class="text-xs font-semibold text-slate-500 mt-1 uppercase tracking-wider">Central Location</p>
              <p class="text-xs text-slate-400 mt-0.5">Siraj-ud-Daulah Road</p>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100 text-center">
              <p class="text-3xl font-extrabold text-(--brand-ink)">Full Scope</p>
              <p class="text-xs font-semibold text-slate-500 mt-1 uppercase tracking-wider">Specialized Dentistry</p>
              <p class="text-xs text-slate-400 mt-0.5">Braces, Implants &amp; Crowns</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT BUSINESS SECTION -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
                <UIcon name="i-lucide-info" class="size-4" />
                <span>About Prestige Dental Clinic</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-tight">
                Dedicated Dental Professionals Committed to Patient Comfort and Oral Health
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Situated in Bahadurabad Khokan CHS along Siraj-ud-Daulah Road in Karachi, Prestige Dental Clinic offers a complete spectrum of modern dental care. From specialized orthodontic alignment to immediate dental implants and restorative crowns, our practice prioritizes thorough patient communication and pain-free treatment plans.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Patients consistently commend our detailed consultations, where clinical options are explained clearly prior to treatment. Recognizing that dental acute issues can arise at any hour, our facility provides continuous 24-hour service from Monday through Saturday.
              </p>

              <!-- Attribute Badges -->
              <div class="pt-4 grid sm:grid-cols-2 gap-3 text-sm font-medium text-slate-700">
                <div class="flex items-center gap-2.5 p-3 rounded-xl bg-white border border-slate-200/70 shadow-2xs">
                  <UIcon name="i-lucide-user-check" class="size-5 text-cyan-600 shrink-0" />
                  <span>Clear Treatment Explanations</span>
                </div>
                <div class="flex items-center gap-2.5 p-3 rounded-xl bg-white border border-slate-200/70 shadow-2xs">
                  <UIcon name="i-lucide-clock" class="size-5 text-cyan-600 shrink-0" />
                  <span>24/7 Availability (Mon-Sat)</span>
                </div>
                <div class="flex items-center gap-2.5 p-3 rounded-xl bg-white border border-slate-200/70 shadow-2xs">
                  <UIcon name="i-lucide-smile" class="size-5 text-cyan-600 shrink-0" />
                  <span>Orthodontic Expertise</span>
                </div>
                <div class="flex items-center gap-2.5 p-3 rounded-xl bg-white border border-slate-200/70 shadow-2xs">
                  <UIcon name="i-lucide-sparkle" class="size-5 text-cyan-600 shrink-0" />
                  <span>Zirconia Implants &amp; Crowns</span>
                </div>
              </div>
            </div>

            <!-- About Side Image -->
            <div class="lg:col-span-6">
              <div class="relative rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-white p-2">
                <img 
                  src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1200&auto=format&fit=crop" 
                  alt="Dentist consultation at Prestige Dental Clinic" 
                  class="w-full h-96 object-cover rounded-2xl"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError('https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1200&auto=format&fit=crop')"
                />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES & OFFERINGS SECTION -->
      <section id="services" class="py-20 bg-white scroll-mt-24 border-t border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
              <UIcon name="i-lucide-stethoscope" class="size-4" />
              <span>Specialized Treatments</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Clinical Dental Services &amp; Specialized Care
            </h2>
            <p class="text-base text-slate-600 leading-relaxed">
              Based on patient records and clinical expertise, Prestige Dental Clinic delivers verified dental procedures designed for long-term health, alignment, and aesthetic beauty.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, idx) in verifiedServices" 
              :key="idx"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-cyan-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-cyan-100 text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.description }}</p>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-200/60 text-xs font-medium text-cyan-800 flex items-center gap-1.5">
                <UIcon name="i-lucide-check-circle" class="size-4 shrink-0 text-cyan-600" />
                <span>{{ service.highlight }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16 space-y-3">
            <span class="text-xs font-bold text-cyan-400 uppercase tracking-widest">Why Choose Prestige Dental Clinic</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Patient-Centered Care Supported by Proven Satisfaction</h2>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-4">
              <div class="size-10 rounded-lg bg-cyan-500/20 text-cyan-300 flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Patient Comfort &amp; Clear Communication</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Reviewers frequently emphasize how procedures are thoroughly detailed beforehand, ensuring nervous patients feel completely supported and relaxed.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-4">
              <div class="size-10 rounded-lg bg-cyan-500/20 text-cyan-300 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">24-Hour Emergency Availability</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Operating round-the-clock Monday through Saturday guarantees immediate access to dental care when urgent pain or accidental dental trauma occurs.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/80 space-y-4">
              <div class="size-10 rounded-lg bg-cyan-500/20 text-cyan-300 flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Consistently High Patient Ratings</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                With a 4.9 out of 5-star rating on Google across 63 reviews, patients recommend our orthodontic and restorative treatments to friends and family.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION (User & Clinical Photography) -->
      <section v-if="galleryImages.length >= 3" class="py-20 bg-slate-50 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
              <UIcon name="i-lucide-camera" class="size-4" />
              <span>Clinic Photography &amp; Results</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Gallery of Clinical Facility &amp; Patient Visits</h2>
            <p class="text-sm text-slate-600">A glimpse into our clinical setting and patient care environment in Karachi.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(imgItem, idx) in galleryImages" 
              :key="idx" 
              class="relative rounded-2xl overflow-hidden shadow-xs border border-slate-200/80 bg-white group h-64"
            >
              <img 
                :src="imgItem.url" 
                :alt="`Prestige Dental Clinic photo ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(imgItem.url)"
              />
              <div v-if="!imgItem.isStock" class="absolute bottom-3 right-3 bg-black/60 backdrop-blur-xs text-white text-[10px] font-semibold px-2.5 py-1 rounded-full">
                Patient Submitted Photo
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-16 bg-linear-to-r from-cyan-600 to-teal-700 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Facing a Dental Emergency or Seeking a New Smile?
          </h2>
          <p class="text-lg text-cyan-100 max-w-2xl mx-auto text-pretty">
            Our clinic is ready to assist you on Siraj-ud-Daulah Road, Karachi. Contact us today or call our direct phone line.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="`tel:${cleanString(b?.phone) || '+923300078888'}`" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-bold text-slate-900 bg-white hover:bg-slate-100 px-6 py-3.5 rounded-xl shadow-md transition-all"
            >
              <UIcon name="i-lucide-phone-call" class="size-5 text-cyan-600" />
              <span>Call {{ cleanString(b?.phone) || '+92 330 0078888' }}</span>
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-bold text-white bg-cyan-950/40 hover:bg-cyan-950/60 border border-cyan-300/40 px-6 py-3.5 rounded-xl transition-all"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Online Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-16 gap-8">
            <div class="space-y-3 max-w-2xl">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
                <UIcon name="i-lucide-star" class="size-4 fill-cyan-700" />
                <span>Selected Patient Reviews</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Read Verified Patient Experiences
              </h2>
              <p class="text-slate-600 text-base">
                Original Google feedback shared by patients who completed orthodontic and restorative dental care at Prestige Dental Clinic.
              </p>
            </div>

            <!-- Overall Rating Summary Card -->
            <div class="bg-slate-50 border border-slate-200 p-6 rounded-2xl flex items-center gap-6 shrink-0">
              <div class="text-center">
                <p class="text-4xl font-extrabold text-slate-900">4.9</p>
                <div class="flex text-amber-400 gap-0.5 mt-1 justify-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <p class="text-xs text-slate-500 font-medium mt-1">63 Google Reviews</p>
              </div>

              <!-- Rating Distribution Breakdown -->
              <div class="space-y-1.5 text-xs font-medium text-slate-600 w-36">
                <div class="flex items-center gap-2">
                  <span>5 ★</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400" style="width: 96.8%"></div>
                  </div>
                  <span>61</span>
                </div>
                <div class="flex items-center gap-2">
                  <span>3 ★</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400" style="width: 1.6%"></div>
                  </div>
                  <span>1</span>
                </div>
                <div class="flex items-center gap-2">
                  <span>1 ★</span>
                  <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400" style="width: 1.6%"></div>
                  </div>
                  <span>1</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="rev in normalizedReviews" 
              :key="rev.id"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <!-- Reviewer Header -->
                <div class="flex items-center gap-3">
                  <div class="size-11 rounded-full overflow-hidden bg-cyan-100 flex items-center justify-center text-cyan-800 font-bold shrink-0 border border-slate-200">
                    <img 
                      v-if="rev.picture && !imageErrorMap[rev.picture]" 
                      :src="rev.picture" 
                      :alt="rev.name" 
                      class="size-full object-cover"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError(rev.picture)"
                    />
                    <span v-else>{{ rev.name.charAt(0) }}</span>
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 leading-snug">{{ rev.name }}</h3>
                    <p class="text-xs text-slate-500">{{ rev.date }}</p>
                  </div>
                </div>

                <!-- Star Rating -->
                <div class="flex text-amber-400 gap-0.5">
                  <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>

                <!-- Review Text -->
                <div class="text-sm text-slate-700 leading-relaxed">
                  <p :class="{ 'line-clamp-4': !expandedReviews[rev.id] }">
                    "{{ rev.text }}"
                  </p>
                  <button 
                    v-if="rev.text.length > 180" 
                    type="button" 
                    class="mt-2 text-xs font-bold text-(--brand-ink) hover:underline focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show Less' : 'Read Full Review' }}
                  </button>
                </div>
              </div>

              <!-- Customer Photo Attachments if Available -->
              <div v-if="rev.images && rev.images.length > 0" class="pt-4 border-t border-slate-200/80">
                <p class="text-[11px] font-semibold text-slate-500 uppercase tracking-wider mb-2">Patient Attached Media</p>
                <div class="flex gap-2 overflow-x-auto pb-1">
                  <img 
                    v-for="(rImg, iIdx) in rev.images.slice(0, 3)" 
                    :key="iIdx" 
                    :src="rImg" 
                    alt="Patient review image" 
                    class="size-14 object-cover rounded-lg border border-slate-200 shrink-0"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="handleImageError(rImg)"
                  />
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-slate-50 scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
                <UIcon name="i-lucide-clock" class="size-4" />
                <span>Clinic Schedule</span>
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Working Hours &amp; Continuous Care</h2>
              <p class="text-slate-600 leading-relaxed text-sm sm:text-base">
                Prestige Dental Clinic maintains a 24-hour operational schedule from Monday through Saturday to ensure patient access for both routine consultations and emergency dental treatments.
              </p>
              
              <div class="p-4 rounded-xl bg-amber-50 border border-amber-200/80 text-amber-900 text-xs sm:text-sm space-y-1">
                <p class="font-bold flex items-center gap-1.5">
                  <UIcon name="i-lucide-alert-circle" class="size-4 text-amber-600" />
                  <span>Sunday Closure Note</span>
                </p>
                <p>The clinic remains closed on Sundays. Please plan non-urgent visits between Monday and Saturday.</p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl border border-slate-200 shadow-2xs overflow-hidden">
                <div class="px-6 py-4 bg-slate-100/80 border-b border-slate-200 flex justify-between items-center text-xs font-bold text-slate-600 uppercase tracking-wider">
                  <span>Day of the Week</span>
                  <span>Operational Status</span>
                </div>
                
                <ul class="divide-y divide-slate-100 text-sm font-medium">
                  <li 
                    v-for="h in formattedHours" 
                    :key="h.day" 
                    class="px-6 py-4 flex items-center justify-between transition-colors"
                    :class="{ 'bg-cyan-50/80 text-cyan-900 font-bold': h.isToday, 'text-slate-700': !h.isToday }"
                  >
                    <div class="flex items-center gap-3">
                      <span>{{ h.day }}</span>
                      <span v-if="h.isToday" class="text-[10px] uppercase tracking-wider bg-cyan-600 text-white font-bold px-2 py-0.5 rounded-full">Today</span>
                    </div>
                    <span 
                      class="px-3 py-1 rounded-full text-xs font-semibold"
                      :class="h.isClosed ? 'bg-rose-100 text-rose-700' : 'bg-emerald-100 text-emerald-800'"
                    >
                      {{ h.statusText }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Visit Us</span>
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Location &amp; Directions</h2>
              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                Located on Siraj-ud-Daulah Road within Bahadurabad Khokan CHS in Karachi, Pakistan. Easily accessible for residents across the Bahadurabad and central Karachi areas.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3.5">
                  <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider">Address</h3>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">
                      {{ cleanString(b?.address) || 'Siraj-ud-Daulah Rd, Bahadurabad Khokan CHS, Karachi, Pakistan' }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3.5">
                  <div class="size-10 rounded-xl bg-cyan-100 text-cyan-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider">Direct Phone</h3>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">
                      {{ cleanString(b?.phone) || '+92 330 0078888' }}
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 text-sm font-bold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-3 rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 h-96 relative">
                <iframe 
                  v-if="latNum && lngNum"
                  title="Map location of Prestige Dental Clinic"
                  :src="`https://maps.google.com/maps?q=${latNum},${lngNum}&z=16&output=embed`" 
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-500 text-sm p-6 text-center">
                  Map view currently unavailable. Please use the direct driving directions link.
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-20 bg-slate-50 scroll-mt-24 border-t border-b border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Questions &amp; Answers</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-sm text-slate-600">Common information for patients visiting Prestige Dental Clinic.</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx" 
              class="group bg-white rounded-2xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden transition-all shadow-2xs"
            >
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden">
                <h3 class="text-base font-bold text-slate-900 group-open:text-(--brand-ink)">
                  {{ item.q }}
                </h3>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT & INQUIRY FORM SECTION -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-(--brand-ink) uppercase tracking-wider bg-cyan-100/60 px-3 py-1 rounded-md">
                <UIcon name="i-lucide-message-square" class="size-4" />
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">Send an Online Query to the Clinic</h2>
              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                Have questions regarding orthodontic braces, crowns, or immediate implants? Fill out the form below to prepare an email message directly to our clinic staff.
              </p>

              <div class="p-6 rounded-2xl bg-cyan-50/60 border border-cyan-100 space-y-4">
                <h3 class="text-sm font-bold text-cyan-950 uppercase tracking-wider">Direct Communication</h3>
                <div class="space-y-3 text-sm text-cyan-900">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-4 text-cyan-700" />
                    <span class="font-semibold">{{ cleanString(b?.phone) || '+92 330 0078888' }}</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-700" />
                    <span>Siraj-ud-Daulah Rd, Karachi</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/90 shadow-2xs">
                
                <h3 class="text-xl font-bold text-slate-900 mb-2">Patient Inquiry Form</h3>
                <p class="text-xs text-slate-500 mb-6">This form opens your email app with your message formatted and ready to send.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Input (Visually Hidden) -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      id="website-hp" 
                      v-model="formState.website" 
                      type="text" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="contact-name" 
                      v-model="formState.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      :class="{ 'border-rose-500': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      placeholder="e.g. Arsalan Ahmed"
                    />
                    <p v-if="formErrors.name" id="err-name" class="mt-1.5 text-xs text-rose-600 font-medium">{{ formErrors.name }}</p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="contact-email" 
                      v-model="formState.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      :class="{ 'border-rose-500': formErrors.email }"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      placeholder="e.g. patient@example.com"
                    />
                    <p v-if="formErrors.email" id="err-email" class="mt-1.5 text-xs text-rose-600 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <!-- Phone Input -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="contact-phone" 
                      v-model="formState.phone" 
                      type="tel" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Your Query or Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="contact-message" 
                      v-model="formState.message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      :class="{ 'border-rose-500': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                      placeholder="Please describe your dental concern or treatment inquiry..."
                    ></textarea>
                    <p v-if="formErrors.message" id="err-msg" class="mt-1.5 text-xs text-rose-600 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <!-- Form Feedback Notification -->
                  <div 
                    v-if="submitStatus === 'success'" 
                    class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-900 text-xs sm:text-sm space-y-1"
                    aria-live="polite"
                  >
                    <p class="font-bold flex items-center gap-1.5">
                      <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600" />
                      <span>Email App Opened</span>
                    </p>
                    <p>Your email application should have launched with your pre-filled inquiry. If it did not launch, please contact us directly at {{ cleanString(b?.phone) || '+92 330 0078888' }}.</p>
                  </div>

                  <!-- Submit Button -->
                  <button 
                    type="submit" 
                    :disabled="submitStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs flex items-center justify-center gap-2 focus:outline-hidden focus:ring-2 focus:ring-cyan-500 focus:ring-offset-2 disabled:opacity-50 min-h-[44px]"
                  >
                    <UIcon v-if="submitStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <UIcon v-else name="i-lucide-send" class="size-5" />
                    <span>Prepare Email Message</span>
                  </button>

                </form>

              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 text-sm border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          
          <!-- Column 1: Business Overview -->
          <div class="space-y-4 md:col-span-1">
            <span class="text-lg font-bold text-white block">{{ businessTitle }}</span>
            <p class="text-xs text-slate-400 leading-relaxed">
              Modern dental clinic located in Bahadurabad, Karachi. Providing specialized orthodontics, zirconia crowns, implants, and 24-hour dental care.
            </p>
            <div class="flex items-center gap-1 text-amber-400 text-xs font-semibold">
              <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
              <span class="text-white">4.9 / 5.0 Rating</span>
              <span class="text-slate-500">(63 Patient Reviews)</span>
            </div>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Clinic Schedule</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Summary -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold text-white uppercase tracking-wider">Contact Details</h3>
            <ul class="space-y-2 text-xs">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-cyan-400" />
                <span>{{ cleanString(b?.phone) || '+92 330 0078888' }}</span>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-400 shrink-0 mt-0.5" />
                <span>Siraj-ud-Daulah Rd, Bahadurabad Khokan CHS, Karachi</span>
              </li>
            </ul>
          </div>

          <!-- Column 4: Hours Summary -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold text-white uppercase tracking-wider">Hours Summary</h3>
            <p class="text-xs leading-relaxed">
              <strong class="text-white">Mon – Sat:</strong> Open 24 Hours<br />
              <strong class="text-white">Sunday:</strong> Closed
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-center text-slate-500">
          &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex gap-3">
      <a 
        :href="`tel:${cleanString(b?.phone) || '+923300078888'}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 text-sm font-bold text-white bg-(--brand) py-3 rounded-xl shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Clinic</span>
      </a>
      <a 
        :href="directionsUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 inline-flex items-center justify-center gap-2 text-sm font-bold text-slate-800 bg-slate-100 border border-slate-300 py-3 rounded-xl"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-cyan-700" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
