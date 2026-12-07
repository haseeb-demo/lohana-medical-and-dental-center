<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const defaultData = {
  "longitude": 67.0480374,
  "input_id": "27763206-8a5b-4608-8f5c-b65d99170c84",
  "link": "https://www.google.com/maps/place/Lohana+Medical+and+Dental+Center/data=!4m7!3m6!1s0x3eb36b653589a611:0x7a7f70e5d89c69b8!8m2!3d24.8687255!4d67.0480374!16s%2Fg%2F11xlkn_h3z!19sChIJEaaJNWVrsz4RuGmc2OVwf3o?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "8826897927153412536",
  "title": "Lohana Medical and Dental Center",
  "categories": ["Dental clinic"],
  "category": "Dental clinic",
  "address": "2-L KARACHI, near SOCIETY OFFICE CHOWRANGI, BLOCK 11 P.E.C.H.S., Karachi, 75400, Pakistan",
  "open_hours": {
    "Friday": ["11 AM–10 PM"],
    "Monday": ["11 AM–10 PM"],
    "Saturday": ["11 AM–10 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["11 AM–10 PM"],
    "Tuesday": ["11 AM–10 PM"],
    "Wednesday": ["11 AM–10 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 334 3775229",
  "plus_code": "V29X+F6 PECHS, Karachi, Pakistan",
  "review_count": 6,
  "review_rating": 5,
  "reviews_per_rating": { "1": 0, "2": 0, "3": 0, "4": 0, "5": 6 },
  "latitude": 24.8687255,
  "longtitude": 67.0480374,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLc5doFSIT9mxvV-mHbip9jrlHDWk7T2IX6lmSnvkcwHcr4QGznMQybaoJWOISgrD0PRXGOT9TFMQ2hINlhGm6tCjDJcppjMUfjZaAijtPZ_Ba-wV1-2YLZZ-yy-O4UJIUvFXXxDBqW_9H_C=w408-h306-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb36b653589a611:0x7a7f70e5d89c69b8",
  "street_view_url": "",
  "place_id": "ChIJEaaJNWVrsz4RuGmc2OVwf3o",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": {
    "id": "115267845648719724277",
    "name": "Lohana Medical and Dental Center (Owner)",
    "link": "https://www.google.com/maps/contrib/115267845648719724277"
  },
  "complete_address": {
    "borough": "BLOCK 11 P.E.C.H.S.",
    "street": "2-L KARACHI, near SOCIETY OFFICE CHOWRANGI",
    "city": "Karachi",
    "postal_code": "75400",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Zoaib Tharwani",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJ8W0qNFi_MS8OjTyR5B-DmHjirCXQdLUk-0pD5wbmMz1qV=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Went for scaling and filling and had a great experience. Excellent work by Dr. Mohit, he’s a professional. Highly recommended.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xvdFpUUktNbVZPU1RSeFIyeEtiVXRvUVcxRFIxRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116335609222674466963/reviews?hl=en-US",
      "language": "en",
      "text_original": "Went for scaling and filling and had a great experience. Excellent work by Dr. Mohit, he’s a professional. Highly recommended.",
      "published_at": "2025-09-23T16:10:36.04033Z"
    },
    {
      "Name": "Darhan Saami",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKDqX-b1zLao1tCXLQQ8hZS576dL5lWp_OIXQn_5mPP66UW0w=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Great dental technicians and Doctors!",
      "Images": null,
      "When": "8 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2psemVEWnJRM1JPZWpGdFQyazVkM2hPVEc5RFExRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102404599871079142262/reviews?hl=en-US",
      "language": "en",
      "text_original": "Great dental technicians and Doctors!",
      "published_at": "2026-04-04T21:15:12.985792Z"
    },
    {
      "Name": "Harry",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjU4mrQeE7r90yboi5mLgY4p2crbT_gqagkuzO49dJPGkAoz-EoF=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Professional service by Dr.Mohit, highly recommended",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xoSFpXMTBRV2gwYlY5TWQyaHplVTVMUjNRdFZIYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103843029331131012185/reviews?hl=en-US",
      "language": "en",
      "text_original": "Professional service by Dr.Mohit, highly recommended",
      "published_at": "2025-10-12T18:26:15.934249Z"
    },
    {
      "Name": "javed baloch",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJEk510j9QkWtXQPUzDw1wxxBynr82qbp8FBLWJKaJLYFsIzQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "4 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21oUVQwWmpZalJaVHpKUVJ6TndlVGxmUlhOWVVrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/101452844908299292682/reviews?hl=en-US",
      "language": "",
      "text_original": "",
      "published_at": "2026-07-22T13:20:41.440379Z"
    },
    {
      "Name": "Najjia Sadiq",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIqXCeJTsq-wfLmp8cfesNeMBkTSdMc91sPtzXRwww4WyXu7w=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "5 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2t4eGFXUXdVbEpEZEVsT01WTXdZMHBMZEZCbmRWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108763496185695749185/reviews?hl=en-US",
      "language": "",
      "text_original": "",
      "published_at": "2026-07-01T16:59:08.002201Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => liveData.value || defaultData)

useSeoMeta({
  title: `${b.value?.title || 'Lohana Medical and Dental Center'} | ${b.value?.category || 'Dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental and medical care at ${b.value?.title || 'Lohana Medical and Dental Center'} located in ${b.value?.complete_address?.city || 'Karachi'}. Highly rated by patients for scaling, filling, and expert treatments.`,
  ogTitle: `${b.value?.title || 'Lohana Medical and Dental Center'} | Dental Care`,
  ogDescription: `Professional dental and medical care in ${b.value?.complete_address?.city || 'Karachi'}. Rated 5 stars by patients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Lohana Medical and Dental Center'}`,
  twitterDescription: `Professional dental and medical care in ${b.value?.complete_address?.city || 'Karachi'}.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || ''
})

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const safeArray = <T = unknown>(val: unknown): T[] => {
  return Array.isArray(val) ? (val as T[]): []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Lohana Medical and Dental Center')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 334 3775229')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Karachi, Pakistan')
const reviewRating = computed(() => Number(b.value?.review_rating) || 5)
const reviewCount = computed(() => Number(b.value?.review_count) || 6)
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail))

const formattedReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  return reviews
    .map((r: any) => ({
      name: cleanString(r?.Name) || 'Verified Patient',
      rating: Number(r?.Rating) || 5,
      text: cleanString(r?.text_original || r?.Description) || '',
      when: cleanString(r?.When) || '',
      profilePic: cleanString(r?.ProfilePicture) || ''
    }))
    .filter(r => r.text.length > 0)
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return []
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => {
    const times = (oh as Record<string, any>)[day]
    return {
      day,
      hours: Array.isArray(times) ? times.join(', ') : (typeof times === 'string' ? times : 'Closed')
    }
  })
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const submitContactForm = () => {
  if (contactForm.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = 'info@lohanamedical.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'N/A'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email client automatically.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            L
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-stone-900 leading-tight">{{ businessTitle }}</span>
            <span class="text-xs text-stone-500 font-medium tracking-wide uppercase">{{ businessCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-800 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            {{ businessPhone }}
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-xl text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a :href="`tel:${businessPhone}`" class="flex items-center gap-2 font-semibold text-stone-900">
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand)" />
            {{ businessPhone }}
          </a>
          <UButton to="#contact" @click="mobileMenuOpen = false" color="neutral" variant="solid" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-linear-to-b from-white to-stone-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="w-4 h-4 text-(--brand)" />
                5-Star Rated {{ businessCategory }} in Karachi
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-stone-900 text-balance leading-[1.1]">
                Professional dental and medical care you can trust.
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Welcome to <span class="font-semibold text-stone-900">{{ businessTitle }}</span>. Located in PECHS, Karachi, our expert professionals provide dedicated dental treatments and medical services in a welcoming environment.
              </p>

              <!-- Rating badge -->
              <div class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                </div>
                <span class="text-sm font-bold text-stone-800">{{ reviewRating.toFixed(1) }} Rating</span>
                <span class="text-stone-300">•</span>
                <span class="text-sm text-stone-600 font-medium">{{ reviewCount }} Verified Patient Reviews</span>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton to="#contact" color="neutral" variant="solid" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-sm text-base transition-all">
                  Book an Appointment
                </UButton>
                <a :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-stone-50 text-stone-800 font-semibold px-8 py-4 rounded-xl border border-stone-300 shadow-xs text-base transition-all">
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5 text-(--brand)" />
                  Call Clinic Now
                </a>
              </div>

              <!-- Highlights bar -->
              <div class="pt-8 border-t border-stone-200/80 grid grid-cols-2 sm:grid-cols-3 gap-6 text-left">
                <div>
                  <span class="block text-xs font-semibold text-stone-400 uppercase tracking-wider">Location</span>
                  <span class="block text-sm font-medium text-stone-800 mt-0.5">PECHS, Block 11, Karachi</span>
                </div>
                <div>
                  <span class="block text-xs font-semibold text-stone-400 uppercase tracking-wider">Schedule</span>
                  <span class="block text-sm font-medium text-stone-800 mt-0.5">Mon–Sat: 11 AM – 10 PM</span>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <span class="block text-xs font-semibold text-stone-400 uppercase tracking-wider">Specialty</span>
                  <span class="block text-sm font-medium text-stone-800 mt-0.5">Dental Scaling & Filling</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-linear-to-tr from-(--brand) to-teal-400 rounded-3xl opacity-10 blur-xl"></div>
                <div class="relative rounded-3xl overflow-hidden shadow-xl border border-stone-200 bg-white aspect-4/3">
                  <img 
                    v-if="businessThumbnail" 
                    :src="businessThumbnail" 
                    :alt="businessTitle" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-center">
                    <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-(--brand) mb-4" />
                    <h3 class="font-bold text-lg text-stone-800">{{ businessTitle }}</h3>
                    <p class="text-sm text-stone-600 mt-1">Professional healthcare & dental services</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-stone-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div class="space-y-1">
              <div class="text-3xl lg:text-4xl font-extrabold text-cyan-400">5.0 ★</div>
              <div class="text-sm text-stone-300 font-medium">Patient Satisfaction</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl lg:text-4xl font-extrabold text-cyan-400">100%</div>
              <div class="text-sm text-stone-300 font-medium">Professional Care</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl lg:text-4xl font-extrabold text-cyan-400">7 Days</div>
              <div class="text-sm text-stone-300 font-medium">Flexible Hours</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl lg:text-4xl font-extrabold text-cyan-400">PECHS</div>
              <div class="text-sm text-stone-300 font-medium">Convenient Karachi Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Dedicated to your family's oral health and medical well-being.
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Located near Society Office Chowrangi in Block 11 P.E.C.H.S., Karachi, <span class="font-semibold text-stone-800">{{ businessTitle }}</span> provides dependable healthcare and professional dental treatments. Patients frequently highlight our attentive professionals, thorough scaling and filling procedures, and welcoming clinical environment.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Expert Dental Professionals</h3>
                    <p class="text-sm text-stone-600">Skilled dental technicians and doctors providing precision care.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Comprehensive Treatments</h3>
                    <p class="text-sm text-stone-600">Specialized in scaling, fillings, routine checkups, and general care.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Accessible Location & Hours</h3>
                    <p class="text-sm text-stone-600">Open late daily (11 AM – 10 PM) for your convenience.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-100 rounded-3xl p-8 lg:p-12 border border-stone-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Quick Clinic Overview</h3>
                <div class="space-y-4 divide-y divide-stone-200">
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-stone-600 font-medium">Primary Category</span>
                    <span class="font-semibold text-stone-900">{{ businessCategory }}</span>
                  </div>
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-stone-600 font-medium">Overall Rating</span>
                    <span class="font-semibold text-amber-600 flex items-center gap-1">5.0 ★ ({{ reviewCount }} reviews)</span>
                  </div>
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-stone-600 font-medium">Phone Enquiries</span>
                    <a :href="`tel:${businessPhone}`" class="font-semibold text-(--brand) hover:underline">{{ businessPhone }}</a>
                  </div>
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-stone-600 font-medium">Area</span>
                    <span class="font-semibold text-stone-900">PECHS, Karachi</span>
                  </div>
                </div>
                <div class="pt-4">
                  <UButton to="#contact" color="neutral" variant="solid" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
                    Get in Touch
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-24 bg-stone-100 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Professional Dental & Medical Services
            </h2>
            <p class="text-stone-600 text-lg">
              We offer dedicated dental and medical treatments delivered with professionalism and care.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl">
                🦷
              </div>
              <h3 class="text-xl font-bold text-stone-900">Dental Scaling & Cleaning</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Thorough dental scaling to remove plaque and tartar buildup, promoting healthy gums and a bright smile, as highlighted by our patients.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl">
                ✨
              </div>
              <h3 class="text-xl font-bold text-stone-900">Dental Fillings</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Restorative dental filling treatments performed with precision to repair cavities and protect tooth integrity.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl">
                🩺
              </div>
              <h3 class="text-xl font-bold text-stone-900">General Consultation</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Expert dental checkups, consultations, and professional medical advice from experienced doctors and technicians.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                Patient Focused
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Why patients recommend Lohana Medical & Dental Center
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Our commitment to patient comfort and clinical excellence is reflected in our 5-star rating and positive community feedback.
              </p>
              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="w-8 h-8 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold shrink-0">1</div>
                  <div>
                    <h3 class="font-bold text-stone-900">Professional Specialists</h3>
                    <p class="text-sm text-stone-600">Patients frequently commend doctors like Dr. Mohit for exceptional and professional care.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-8 h-8 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold shrink-0">2</div>
                  <div>
                    <h3 class="font-bold text-stone-900">Convenient Daily Hours</h3>
                    <p class="text-sm text-stone-600">Open 7 days a week from 11 AM to 10 PM, accommodating your busy schedule.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-8 h-8 rounded-full bg-cyan-100 text-cyan-800 flex items-center justify-center font-bold shrink-0">3</div>
                  <div>
                    <h3 class="font-bold text-stone-900">Central PECHS Location</h3>
                    <p class="text-sm text-stone-600">Easily accessible near Society Office Chowrangi in Block 11 P.E.C.H.S., Karachi.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-(--brand-soft) rounded-3xl p-8 lg:p-12 border border-cyan-100 space-y-6 text-stone-800">
              <div class="flex items-center gap-2 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-6 h-6 fill-amber-500" />
              </div>
              <blockquote class="text-xl font-medium leading-relaxed italic text-stone-800">
                "Went for scaling and filling and had a great experience. Excellent work by Dr. Mohit, he’s a professional. Highly recommended."
              </blockquote>
              <div>
                <div class="font-bold text-stone-900">— Zoaib Tharwani</div>
                <div class="text-sm text-stone-600">Verified Patient Review</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to experience professional dental care?
          </h2>
          <p class="text-cyan-100 text-lg max-w-2xl mx-auto">
            Book your appointment today or call our clinic directly for inquiries and scheduling.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4 pt-4">
            <UButton to="#contact" color="neutral" variant="solid" class="bg-white text-(--brand) hover:bg-stone-100 font-semibold px-8 py-4 rounded-xl shadow-md text-base">
              Book Appointment Now
            </UButton>
            <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 bg-transparent hover:bg-white/10 text-white font-semibold px-8 py-4 rounded-xl border border-white/30 text-base transition-all">
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-100 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Reviews from Our Patients
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              </div>
              <span class="font-bold text-stone-800">{{ reviewRating.toFixed(1) }} / 5.0</span>
              <span class="text-stone-400">({{ reviewCount }} total reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in formattedReviews" :key="index" class="bg-white rounded-2xl p-6 border border-stone-200 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar v-if="review.profilePic" :src="review.profilePic" :alt="review.name" size="md" />
                    <div v-else class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center">
                      {{ review.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-stone-900 text-sm">{{ review.name }}</h3>
                      <span class="text-xs text-stone-500">{{ review.when }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed">
                  "{{ review.text }}"
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-500">
                <span>Verified Google Review</span>
                <span class="font-medium text-(--brand)">5.0 Stars</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-lg">
              Visit us throughout the week. We are open daily to serve your healthcare needs.
            </p>
          </div>

          <div class="bg-stone-50 rounded-3xl border border-stone-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-stone-200">
              <div 
                v-for="item in openHoursMap" 
                :key="item.day" 
                class="flex items-center justify-between px-6 py-4 sm:px-8"
                :class="{ 'bg-(--brand-soft) font-semibold': item.day === todayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-stone-900">{{ item.day }}</span>
                  <span v-if="item.day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                </div>
                <span :class="item.hours === 'Closed' ? 'text-rose-600 font-medium' : 'text-stone-700'">
                  {{ item.hours }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-stone-100 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Location & Contact
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Visit Our Clinic in Karachi
            </h2>
            <p class="text-stone-600 text-lg">
              {{ businessAddress }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-stone-200 shadow-xs">
              <h3 class="text-xl font-bold text-stone-900">Clinic Details</h3>
              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">Address</h4>
                    <p class="text-sm text-stone-600 mt-0.5">2-L Karachi, near Society Office Chowrangi, Block 11 P.E.C.H.S., Karachi, 75400, Pakistan</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">Phone</h4>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) font-semibold hover:underline mt-0.5 block">{{ businessPhone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">Hours</h4>
                    <p class="text-sm text-stone-600 mt-0.5">Monday – Saturday: 11 AM – 10 PM</p>
                  </div>
                </div>
              </div>
              <div class="pt-4">
                <a href="https://www.google.com/maps/place/Lohana+Medical+and+Dental+Center/data=!4m7!3m6!1s0x3eb36b653589a611:0x7a7f70e5d89c69b8!8m2!3d24.8687255!4d67.0480374!16s%2Fg%2F11xlkn_h3z!19sChIJEaaJNWVrsz4RuGmc2OVwf3o?authuser=0&hl=en" target="_blank" rel="noopener noreferrer" class="block w-full text-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl transition-all shadow-xs">
                  Open in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-96 rounded-3xl overflow-hidden border border-stone-200 shadow-xs bg-stone-200">
              <iframe
                title="Google Maps Location"
                src="https://maps.google.com/maps?q=24.8687255,67.0480374&z=15&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-lg">
              Find answers to common questions about our clinic and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 rounded-2xl p-6 border border-stone-200 transition-all open:bg-white open:shadow-sm">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 11:00 AM to 10:00 PM. Sundays are closed.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl p-6 border border-stone-200 transition-all open:bg-white open:shadow-sm">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at 2-L Karachi, near Society Office Chowrangi, Block 11 P.E.C.H.S., Karachi, 75400, Pakistan.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl p-6 border border-stone-200 transition-all open:bg-white open:shadow-sm">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can call us directly at +92 334 3775229 or fill out the contact form below to prepare your enquiry.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl p-6 border border-stone-200 transition-all open:bg-white open:shadow-sm">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What dental services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We specialize in professional dental scaling, fillings, and general dental consultations.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-100 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Contact Our Clinic
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Have questions or want to schedule a visit? Reach out via phone or send us a message using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-white text-(--brand) flex items-center justify-center border border-stone-200 shadow-xs shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-stone-400 uppercase tracking-wider">Phone</span>
                    <a :href="`tel:${businessPhone}`" class="block font-bold text-stone-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-white text-(--brand) flex items-center justify-center border border-stone-200 shadow-xs shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-stone-400 uppercase tracking-wider">Location</span>
                    <span class="block font-bold text-stone-900">PECHS, Block 11, Karachi</span>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-white text-(--brand) flex items-center justify-center border border-stone-200 shadow-xs shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-stone-400 uppercase tracking-wider">Hours</span>
                    <span class="block font-bold text-stone-900">11 AM – 10 PM (Mon–Sat)</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white rounded-3xl p-8 lg:p-10 border border-stone-200 shadow-xs">
              <form @submit.prevent="submitContactForm" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-stone-800">Your Name <span class="text-rose-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-stone-800">Email Address <span class="text-rose-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-stone-800">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-stone-800">Your Message <span class="text-rose-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium space-y-1" aria-live="polite">
                  <p class="font-bold">Your email application should have opened with your message.</p>
                  <p class="text-xs">If it did not open automatically, please contact us directly at <span class="underline">info@lohanamedical.example</span> or call <span class="font-semibold">{{ businessPhone }}</span>.</p>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full h-12 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-sm transition-all text-base flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                    :disabled="formStatus === 'sending'"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-arrow-right" class="w-5 h-5" />
                  </button>
                  <p class="text-xs text-stone-500 text-center mt-3">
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
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-(--brand) text-white font-bold flex items-center justify-center">
                L
              </div>
              <span class="text-white font-bold text-lg">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Providing professional dental and medical care in Karachi. Dedicated to patient comfort, dental scaling, fillings, and health consultations.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a></li>
              <li><span>PECHS, Block 11, Karachi</span></li>
              <li><span>Mon–Sat: 11 AM – 10 PM</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-stone-500">Professional healthcare services in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 flex items-center justify-around gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a :href="`tel:${businessPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 bg-stone-100 hover:bg-stone-200 text-stone-900 font-semibold py-3 rounded-xl text-sm transition-all">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        Call Now
      </a>
      <UButton to="#contact" color="neutral" variant="solid" class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl text-sm shadow-xs">
        Book Appointment
      </UButton>
    </div>

  </div>
</template>
