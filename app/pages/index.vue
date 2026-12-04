<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const brandStyle = {
  '--brand': '#0d9488',
  '--brand-dark': '#0f766e',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#115e59'
} as const

const business = {
  title: 'For You Event Planners (SMC-Pvt. Ltd)',
  category: 'Event planner',
  categories: ['Event planner', 'Catering food and drink supplier'],
  address: '1st Floor, Mumtaz Plaza, Main Golra Mor Chowk, Islamabad, Pakistan',
  complete_address: {
    street: '1st Floor, Mumtaz Plaza, Main Golra Mor Chowk',
    city: 'Islamabad',
    state: '',
    postal_code: '',
    country: 'PK',
    borough: ''
  },
  phone: '+92 300 5586673',
  web_site: '',
  link: 'https://www.google.com/maps/place/For+You+Event+Planners+%28SMC-Pvt.+Ltd%29/data=!4m7!3m6!1s0x38df972048f29e47:0x3be5ac0fe79fa3b8!8m2!3d33.6252439!4d72.969263!16s%2Fg%2F11vll4s528!19sChIJR57ySCCX3zgRuKOf5w-s5Ts?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  latitude: 33.6252439,
  longitude: 72.969263,
  review_count: 39,
  review_rating: 4.8,
  reviews_per_rating: { '1': 2, '2': 0, '3': 0, '4': 1, '5': 36 },
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcp8B2QY6IS8H8H8lR4D48__NpM0L9yELaeYKktmfXUhxw3tmJq9uX5TVc-5OTqEPEyU79xi7nWZl6G4n0KVSoETRRbgIivvOFzxWVlrz_vj-U7nc2lXh8UgIJaPUtqR1BCSuT3ig=w1200-k-no',
  open_hours: {
    Monday: ['10 AM–10 PM'],
    Tuesday: ['10 AM–10 PM'],
    Wednesday: ['10 AM–10 PM'],
    Thursday: ['10 AM–10 PM'],
    Friday: ['10 AM–10 PM'],
    Saturday: ['10 AM–10 PM'],
    Sunday: ['10 AM–10 PM']
  },
  user_reviews: [
    {
      Name: 'Rehan Ahmed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU6bMdACaZtjflFCq0JVF-SI6C5Z3gP3YpzoH4zUAhbxVeRqDL71Q=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Outstanding Event Organizers and food taste 100% outclass and 100%Recommend',
      Images: null,
      published_at: '2026-10-25T14:45:19.651621Z'
    },
    {
      Name: 'Naveed Qureshi',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXn2L9nXtB1REGM7Odg1x7UB4vFCj1WFxj0q3u1lNa-Rkc55m8=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "Wonder full company's set up for events with responsibilities it has good educated Management staff marvelous job",
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfuRh0MqvDSZt0o72cRUm-N4yMFZxjc5e23RJMYlRBe7viipIlQR9lZcEDrWEZYK-x4Iac2XheTidV4iiI3E4xLjeJRbOigWB_urz_-BTPxHK4lbBDVsGxtF8UGmguKt5797vAj=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfCSweUUA6n_wKPxxjju3Ig-l4zdLF_3IXFkfIYseNXJpS8zIdq6Yp7o8ZKTmkOUqbzpnvWX7CIDu_CrxP9wcz_WTt95uFcAhEcLag8Qk7AnmFgR8qVRLq4m-SRor9nn4ApudAQ=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdWcpjpcExhdRTvQ4jQpkcxalCN3q3SuEd8kAxyQK4mRdBDxmh4FVRm7XYXObHSBxJ8RZjt58GuGzbPJt8lX3a9s1tjXmuByyppvKeM4vfiDhGaA4iLDG8iMbguHRysU9i7Z5Yy=k-no'
      ],
      published_at: '2023-11-28T08:36:49.347483Z'
    },
    {
      Name: 'Asad Khalil',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJJjpUmOSBZJibNMnsfyRzDjnCYrJeR_NWJus-OslalFUdkNQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'One the best company in Rawalpindi and Islamabad my personally experience in For you event planners I am very glad and satisfied all the services I would say only thay doing wonderful and worked very professionally',
      Images: null,
      published_at: '2025-02-15T12:55:00.893818Z'
    },
    {
      Name: 'Habib Kiani',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU3QamwdUU0NwuUrC5KtEln9qpF0Zt12kN8wD7MaLrTICX8Fyo=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Thank you so much (For You Event Planners (SMC-Pvt. Ltd)! You guys are all amazing, kind, professional, attentive, on point answering back to emails, calls, changes and concerns. You all made our all events (specially wedding) events beautiful and more than what we expected!',
      Images: null,
      published_at: '2023-12-16T16:08:27.601777Z'
    },
    {
      Name: 'Muzammil Ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVgIVIbO-Op5ISrKpImN1jPvHfPsTxbQOFAC9YoRFc0vi2Agdfn=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'These people organize very good and excellent events. All the staff memebers are very well behaved and very cooperative. They organize all kinds of events like weddings, birthdays, open air events etc.',
      Images: null,
      published_at: '2024-01-02T11:48:13.763099Z'
    }
  ]
}

const telHref = computed(() => `tel:${business.phone.replace(/[^+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)
const embedMapUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const currentDay = ref<string | null>(null)
onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch {
    currentDay.value = null
  }
})

const galleryImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: `${business.title} – Event Planner in Islamabad` })
  }
  for (const r of business.user_reviews) {
    if (r.Images) {
      for (const imgUrl of r.Images) {
        imgs.push({ url: imgUrl, alt: `Photo shared by ${r.Name} in a Google review` })
      }
    }
  }
  return imgs.slice(0, 9)
})

const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => { mobileMenuOpen.value = !mobileMenuOpen.value }
const closeMobileMenu = () => { mobileMenuOpen.value = false }

const ratingBars = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return [
    { stars: 5, count: per['5'], pct: Math.round((per['5'] / total) * 100) },
    { stars: 4, count: per['4'], pct: Math.round((per['4'] / total) * 100) },
    { stars: 3, count: per['3'], pct: Math.round((per['3'] / total) * 100) },
    { stars: 2, count: per['2'], pct: Math.round((per['2'] / total) * 100) },
    { stars: 1, count: per['1'], pct: Math.round((per['1'] / total) * 100) },
  ]
})

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const formatDate = (iso: string) => {
  try {
    const d = new Date(iso)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement | null
  if (target) {
    const wrapper = target.closest('div') || target.parentElement
    if (wrapper) wrapper.style.display = 'none'
  }
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: 'For You Event Planners (SMC-Pvt. Ltd) | Event planner in Islamabad',
  description: 'Professional event planning and catering food & drink supplier in Islamabad, Pakistan. Rated 4.8 stars by 39 clients. Weddings, birthdays, and open-air events.',
  ogTitle: 'For You Event Planners (SMC-Pvt. Ltd) | Event planner in Islamabad',
  ogDescription: 'Professional event planning and catering food & drink supplier in Islamabad, Pakistan. Rated 4.8 stars by 39 clients.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'For You Event Planners (SMC-Pvt. Ltd) | Event planner in Islamabad',
  twitterDescription: 'Professional event planning and catering food & drink supplier in Islamabad, Pakistan.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandStyle">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-bold text-zinc-900 tracking-tight max-w-[280px] sm:max-w-none truncate">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden sm:flex items-center gap-3">
          <a :href="telHref" class="inline-flex items-center justify-center px-4 py-2.5 rounded-full text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>

        <button @click="toggleMobileMenu" class="md:hidden p-2.5 rounded-lg text-zinc-700 hover:bg-zinc-100 transition-colors" :aria-expanded="mobileMenuOpen" aria-controls="mobile-menu" aria-label="Toggle menu">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Services</a>
        <a href="#gallery" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Gallery</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Hours</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)">Contact</a>
        <div class="pt-2">
          <a :href="telHref" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call {{ business.phone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                {{ business.review_rating }} out of 5 · {{ business.review_count }} Google Reviews
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty">
                Professional event planning and complete catering food & drink supplier based in Islamabad. Bringing structure, exceptional taste, and dedicated management to weddings, birthdays, and open-air celebrations.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="telHref" class="inline-flex items-center justify-center px-6 py-3.5 rounded-full text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Contact Planner
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-full text-base font-medium text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200 flex flex-wrap items-center gap-y-2 gap-x-6 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-zinc-400" />
                  <span>Mumtaz Plaza, Main Golra Mor Chowk, Islamabad</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-zinc-400" />
                  <span>Open Daily 10 AM – 10 PM</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-zinc-200 aspect-4/3 sm:aspect-square">
                <img :src="business.thumbnail" :alt="`${business.title} – Event Planner`" width="1200" height="900" decoding="async" fetchpriority="high" @error="handleImageError" class="w-full h-full object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-zinc-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900">{{ business.review_rating }}</p>
              <p class="text-xs sm:text-sm text-zinc-500 mt-1 uppercase tracking-wider font-medium">Google Rating</p>
            </div>
            <div class="p-4">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900">{{ business.review_count }}+</p>
              <p class="text-xs sm:text-sm text-zinc-500 mt-1 uppercase tracking-wider font-medium">Verified Reviews</p>
            </div>
            <div class="p-4">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900">7 Days</p>
              <p class="text-xs sm:text-sm text-zinc-500 mt-1 uppercase tracking-wider font-medium">Open Every Week</p>
            </div>
            <div class="p-4">
              <p class="text-3xl sm:text-4xl font-serif font-bold text-zinc-900">100%</p>
              <p class="text-xs sm:text-sm text-zinc-500 mt-1 uppercase tracking-wider font-medium">Client Recommendation</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About The Company
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">
                Professional Event Organization & Catering in Islamabad
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Located on the 1st Floor of Mumtaz Plaza at Main Golra Mor Chowk, For You Event Planners (SMC-Pvt. Ltd) delivers structured event setups and outstanding food quality. Reviewers repeatedly highlight our responsible, educated management staff, attention to detail, and seamless handling of weddings, birthdays, and open-air functions.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-star" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Expert Management Staff</h3>
                    <p class="text-sm text-zinc-500">Attentive, polite, and responsive coordinators handling all communications, vendor arrangements, and schedule adjustments.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-star" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Outclass Catering</h3>
                    <p class="text-sm text-zinc-500">Renowned for delicious food taste and immaculate presentation across all corporate and social gatherings.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200">
                  <h3 class="font-serif text-lg font-bold text-zinc-900 mb-2">Primary Services</h3>
                  <ul class="space-y-2 text-sm text-zinc-600">
                    <li v-for="cat in business.categories" :key="cat" class="flex items-center gap-2">
                      <span class="w-1.5 h-1.5 rounded-full bg-(--brand)"></span>
                      {{ cat }}
                    </li>
                  </ul>
                </div>
                <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200">
                  <h3 class="font-serif text-lg font-bold text-zinc-900 mb-2">Event Types</h3>
                  <ul class="space-y-2 text-sm text-zinc-600">
                    <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-(--brand)"></span> Weddings & Receptions</li>
                    <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-(--brand)"></span> Birthday Parties</li>
                    <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-(--brand)"></span> Open-Air Events</li>
                    <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-(--brand)"></span> Corporate Gatherings</li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 sm:py-28 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900 mb-4">Comprehensive Event Solutions</h2>
            <p class="text-zinc-600">From initial concept to final execution, our team manages every detail of your special occasion.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-zinc-900">Event Planning & Organization</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Full-service event coordination covering theme styling, venue preparation, vendor management, guest reception, and professional on-site supervision.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-zinc-900">Catering Food & Drink Supply</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                High-quality catering services providing exceptional food taste, hygienic preparation, professional service staff, and customizable menus for all guest counts.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900 mb-4">Event Moments & Shared Photos</h2>
            <p class="text-zinc-600">Photos shared by guests and clients on Google reviews.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative rounded-2xl overflow-hidden aspect-4/3 bg-zinc-100 shadow-xs border border-zinc-200">
              <img :src="img.url" :alt="img.alt" width="800" height="600" loading="lazy" decoding="async" @error="handleImageError" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900 mb-4">Why Clients Recommend Us</h2>
            <p class="text-zinc-600">Direct feedback from verified clients who trusted us with their weddings and celebrations.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <p class="text-zinc-700 italic text-sm leading-relaxed">"Outstanding Event Organizers and food taste 100% outclass and 100% Recommend"</p>
              <p class="text-xs font-semibold text-zinc-900 uppercase tracking-wider">— Rehan Ahmed</p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <p class="text-zinc-700 italic text-sm leading-relaxed">"Wonder full company's set up for events with responsibilities it has good educated Management staff marvelous job"</p>
              <p class="text-xs font-semibold text-zinc-900 uppercase tracking-wider">— Naveed Qureshi</p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <p class="text-zinc-700 italic text-sm leading-relaxed">"You guys are all amazing, kind, professional, attentive, on point answering back to emails, calls, changes and concerns."</p>
              <p class="text-xs font-semibold text-zinc-900 uppercase tracking-wider">— Habib Kiani</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Client Feedback</h2>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Rated <strong class="text-zinc-900">4.8 out of 5</strong> based on <strong class="text-zinc-900">{{ business.review_count }}</strong> reviews on Google Maps. We take pride in delivering exceptional experiences for every wedding, birthday, and special gathering.
              </p>
              <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-200 space-y-3">
                <div v-for="bar in ratingBars" :key="bar.stars" class="flex items-center gap-3 text-sm">
                  <span class="w-12 font-medium text-zinc-700">{{ bar.stars }} star</span>
                  <div class="flex-1 h-2.5 bg-zinc-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${bar.pct}%` }"></div>
                  </div>
                  <span class="w-8 text-right text-zinc-500 text-xs">{{ bar.count }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-zinc-50 p-6 sm:p-8 rounded-2xl border border-zinc-200 space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img :src="review.ProfilePicture" :alt="review.Name" width="48" height="48" loading="lazy" decoding="async" @error="handleImageError" class="w-12 h-12 rounded-full object-cover bg-zinc-200" />
                    <div>
                      <h3 class="font-semibold text-zinc-900 text-sm sm:text-base">{{ review.Name }}</h3>
                      <p class="text-xs text-zinc-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500" aria-label="5 out of 5 stars">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>

                <p class="text-zinc-700 text-sm leading-relaxed whitespace-pre-line" :class="{ 'line-clamp-3': !expandedReviews[idx] }">
                  {{ review.Description }}
                </p>

                <button v-if="review.Description.length > 180" @click="toggleReview(idx)" class="text-xs font-semibold text-(--brand-ink) hover:underline">
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 sm:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900 mb-4">Opening Hours</h2>
            <p class="text-zinc-600">Visit our office or call us any day of the week.</p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden">
            <div v-for="(times, day) in business.open_hours" :key="day" class="flex items-center justify-between px-6 py-4 border-b border-zinc-100 last:border-b-0 text-sm" :class="{ 'bg-(--brand-soft)/55 font-semibold text-(--brand-ink)': currentDay === day }">
              <span class="text-zinc-800 flex items-center gap-2">
                {{ day }}
                <span v-if="currentDay === day" class="text-[10px] uppercase bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
              </span>
              <span class="text-zinc-600 font-medium">{{ times.join(', ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Contact -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Visit Our Office</h2>
              <p class="text-zinc-600 leading-relaxed">
                Meet our management team to discuss your upcoming wedding, birthday, or corporate celebration in Islamabad and Rawalpindi.
              </p>

              <div class="space-y-4 pt-2 text-sm text-zinc-700">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-zinc-600">{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="telHref" class="text-(--brand-ink) hover:underline font-medium">{{ business.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-globe" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Google Maps Listing</h3>
                    <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) hover:underline">View official listing and reviews on Google</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a :href="telHref" class="inline-flex items-center justify-center px-6 py-3.5 rounded-full text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-full text-base font-medium text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-lg h-[400px] bg-zinc-100">
                <iframe :src="embedMapUrl" width="100%" height="100%" style="border:0;" allowfullscreen="false" loading="lazy" :title="`Map showing ${business.title}`" referrerpolicy="no-referrer-when-downgrade"></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="md:col-span-2 space-y-4">
            <span class="font-serif text-xl font-bold text-white">{{ business.title }}</span>
            <p class="text-sm text-zinc-400 leading-relaxed max-w-sm">
              Professional event planners and catering food & drink supplier in Islamabad, delivering outclass management and memorable celebrations.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Contact & Location</h4>
            <p class="text-sm text-zinc-400">{{ business.address }}</p>
            <p class="text-sm"><a :href="telHref" class="text-white hover:underline">{{ business.phone }}</a></p>
            <p class="text-sm pt-2"><a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-amber-400 hover:underline">View on Google Maps</a></p>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Powered by verified Google Maps business data.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
