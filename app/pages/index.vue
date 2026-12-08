<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (liveData.value ? liveData.value : {
  longitude: 67.0490075,
  title: "The Dental Clinic Dr. Raheel Mughal and associates",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Building no: F-26/1A ground floor, The Dental Clinic Dr. Raheel Mughal and associates, usman plaza, behind javed miadad Park, adjacent to Altamashkarachi, Zone C - Block 7 block 08 South, Karachi, 75600, Pakistan",
  open_hours: {
    Friday: ["3–9 PM"],
    Monday: ["3–9 PM"],
    Saturday: ["3–9 PM"],
    Sunday: ["Closed"],
    Thursday: ["3–9 PM"],
    Tuesday: ["3–9 PM"],
    Wednesday: ["3–9 PM"]
  },
  web_site: "",
  phone: "+92 310 2336336",
  review_count: 12,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 12 },
  latitude: 24.828338,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeESMKQopZGSsqWDs4xB3qAqlM9WOAy_VTQ7fUkylnafnggAjvQBi6Lwrzx2saQuNzEVpyuvtL6QWwV_1jn1e5l9JpQ0uaaHQod6KNB8y57ihr4mEqkizJic-AktdpdVis6p3o8dAUviaJi=w408-h306-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJVWGcJbo9sz4R10N75l5t9JM",
  complete_address: {
    borough: "Zone C - Block 7 block 08 South",
    street: "Building no: F-26/1A ground floor, usman plaza, behind javed miadad Park, adjacent to Altamashkarachi",
    city: "Karachi",
    postal_code: "75600",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Muhammad Hamza",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWe8dgKHO639m0PD7t_JV8hoq0Q6FcwXTLMH6Lladx_BQThD5C_=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr Raheel is very experienced and passionate about providing dental care to those in need, and has a very professional staff, very much recommended👍",
      When: "a year ago",
      published_at: "2025-11-27T14:01:05.007087Z"
    },
    {
      Name: "Dr Ali Hamza",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXp4rdYl8LPi0BQaKdBi3RFzGYfYvbdqcisftaFefpYBfEkPAe2=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Great Doctor , very Experienced And Humble ☺️ I went For my Root canal and i Am anow Completely Fine ☺️ He Handed It Very professionally and Efficiently 👌\nHighly Recommended 👌",
      When: "3 years ago",
      published_at: "2023-03-13T13:37:02.937239Z"
    },
    {
      Name: "Sonia Remil",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVskUoa57_MBBYLupkcf-UONdRKrjqzlt_PbX6TOg-bLV6sZ9eW=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr. Raheel is such an amazing dentist! Highly skilled and so cooperative. Highly recommended..",
      When: "3 years ago",
      published_at: "2023-03-13T13:43:45.548438Z"
    },
    {
      Name: "Mohammad Yahya",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIH7-JBtRJeZs6gbWM6Rdo8iUXPiRGv2mA-6uM1XwzPkgZXZA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr Raheel is such a great dr  He is very kind and so humble\nI got so much relieved from pain by his treatment ... Highly recommend👍",
      When: "3 years ago",
      published_at: "2023-03-13T14:23:09.292123Z"
    },
    {
      Name: "Mariya Quraishi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKU5DV6TWGD2ergwNjL68jYMtZF-XhF-H8hPmPzy09-GyPk0A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very kind and humble doctor, i am very satisfied with my treatment.\nEnvironment is also clean and hygienic. Highly recommend.",
      When: "3 years ago",
      published_at: "2023-07-13T10:10:22.40995Z"
    }
  ]
}))

useSeoMeta({
  title: `${b.value?.title || 'The Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care by Dr. Raheel Mughal and associates in Clifton, Karachi. Offering expert treatments in a clean, hygienic environment. Read patient reviews and book your visit.`,
  ogTitle: `${b.value?.title || 'The Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: `Professional dental care by Dr. Raheel Mughal and associates in Clifton, Karachi. Offering expert treatments in a clean, hygienic environment.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'The Dental Clinic'} | Dental Clinic in Karachi`,
  twitterDescription: `Professional dental care by Dr. Raheel Mughal and associates in Clifton, Karachi.`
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

useSchemaOrg([
  defineWebPage({
    name: b.value?.title || 'The Dental Clinic'
  }),
  defineLocalBusiness({
    name: b.value?.title || 'The Dental Clinic Dr. Raheel Mughal and associates',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '75600',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.828338,
      longitude: b.value?.longitude || 67.0490075
    },
    priceRange: '$$'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const today = new Date().getDay()
    todayName.value = days[today] || ''
  } catch {
    todayName.value = ''
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || !email || !message) {
    formError.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formError.value = 'Please provide a valid email address.'
    return
  }

  formError.value = ''
  const recipient = 'drraheelmughal@gmail.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const faqs = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 3:00 PM to 9:00 PM. We are closed on Sundays.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'We are located at Building no: F-26/1A ground floor, Usman Plaza, behind Javed Miadad Park, adjacent to Altamash Karachi, Block 7, Clifton, Karachi.'
  },
  {
    q: 'How can I schedule an appointment?',
    a: 'You can easily book your appointment by calling us directly at +92 310 2336336 or by using our contact form.'
  },
  {
    q: 'What treatments do you provide?',
    a: 'We provide comprehensive dental care services, including restorative procedures such as root canal treatments, general consultations, and professional dental hygiene.'
  }
]
</script>

<template>
  <UApp>
    <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
      <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
        Skip to main content
      </a>

      <!-- Header -->
      <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100 transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-xl group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-stethoscope" class="w-5 h-5" />
            </div>
            <div>
              <span class="block font-semibold text-base sm:text-lg tracking-tight text-zinc-900 leading-tight">
                {{ b?.title || 'The Dental Clinic' }}
              </span>
              <span class="block text-xs text-zinc-500 font-medium">
                Dr. Raheel Mughal & Associates
              </span>
            </div>
          </a>

          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
            <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
            <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
            <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
            <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
            <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-semibold text-zinc-800 hover:text-(--brand) transition-colors">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
            <UButton as="a" href="#contact" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl shadow-xs px-5">
              Book Visit
            </UButton>
          </div>

          <button
            type="button"
            class="md:hidden p-2.5 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle menu"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg">
          <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
          <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
          <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
          <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
          <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
          <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
          <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-zinc-50 font-semibold text-zinc-900">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
            <UButton as="a" href="#contact" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl" @click="mobileMenuOpen = false">
              Book Visit
            </UButton>
          </div>
        </div>
      </header>

      <main id="main-content">
        <!-- Hero Section -->
        <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-teal-50/50 to-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
              <div class="lg:col-span-7 space-y-6 text-left">
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/70 text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                  <UIcon name="i-lucide-award" class="w-4 h-4" />
                  <span>{{ b?.category || 'Dental Clinic' }} in Clifton, Karachi</span>
                </div>

                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-[1.1]">
                  {{ b?.title || 'The Dental Clinic Dr. Raheel Mughal and associates' }}
                </h1>

                <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl leading-relaxed">
                  Led by Dr. Raheel Mughal, our clinic is dedicated to providing compassionate, highly experienced dental care in a pristine, hygienic environment.
                </p>

                <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                  <UButton as="a" href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-2xl shadow-sm px-8 justify-center">
                    Book Consultation
                  </UButton>
                  <UButton as="a" href="#services" variant="outline" size="xl" class="border-zinc-300 text-zinc-700 hover:bg-zinc-50 font-medium rounded-2xl px-8 justify-center">
                    Our Services
                  </UButton>
                </div>

                <div class="pt-6 flex items-center gap-6 border-t border-zinc-200/60 max-w-lg">
                  <div class="flex items-center gap-1">
                    <template v-for="i in 5" :key="i">
                      <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-amber-500" />
                    </template>
                  </div>
                  <div>
                    <p class="text-sm font-bold text-zinc-900">
                      {{ b?.review_rating || 5 }}.0 / 5.0 Rating
                    </p>
                    <p class="text-xs text-zinc-500">
                      Based on {{ b?.review_count || 12 }} verified patient reviews
                    </p>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-5 relative">
                <div class="relative mx-auto max-w-md lg:max-w-none">
                  <div class="absolute -inset-4 bg-teal-200/30 rounded-3xl blur-2xl -z-10"></div>
                  <div class="rounded-3xl overflow-hidden shadow-2xl border border-zinc-100 bg-white aspect-4/3 relative">
                    <img
                      v-if="b?.thumbnail"
                      :src="b.thumbnail"
                      alt="The Dental Clinic interior and equipment"
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="w-full h-full bg-teal-50 flex items-center justify-center text-teal-800">
                      <UIcon name="i-lucide-stethoscope" class="w-16 h-16 opacity-40" />
                    </div>
                  </div>
                  <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-zinc-100 hidden sm:flex items-center gap-3">
                    <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
                    </div>
                    <div>
                      <p class="text-xs font-semibold text-zinc-500">Hygiene Standard</p>
                      <p class="text-sm font-bold text-zinc-900">100% Sanitized & Clean</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Highlights Bar -->
        <section class="border-y border-zinc-200/80 bg-zinc-50/50 py-8">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
              <div class="p-4 rounded-2xl bg-white border border-zinc-100 shadow-xs">
                <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <p class="text-xs text-zinc-500 font-medium">Location</p>
                <p class="text-sm font-bold text-zinc-900 truncate">Clifton, Karachi</p>
              </div>

              <div class="p-4 rounded-2xl bg-white border border-zinc-100 shadow-xs">
                <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <p class="text-xs text-zinc-500 font-medium">Hours</p>
                <p class="text-sm font-bold text-zinc-900">Mon - Sat: 3–9 PM</p>
              </div>

              <div class="p-4 rounded-2xl bg-white border border-zinc-100 shadow-xs">
                <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                </div>
                <p class="text-xs text-zinc-500 font-medium">Direct Line</p>
                <p class="text-sm font-bold text-zinc-900 truncate">{{ b?.phone || 'Available' }}</p>
              </div>

              <div class="p-4 rounded-2xl bg-white border border-zinc-100 shadow-xs">
                <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-teal-50 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-award" class="w-5 h-5" />
                </div>
                <p class="text-xs text-zinc-500 font-medium">Patient Satisfaction</p>
                <p class="text-sm font-bold text-zinc-900">5.0 Star Rating</p>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 lg:py-32 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                  <span>About Our Practice</span>
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
                  Dedicated to gentle, professional dental excellence
                </h2>
                <p class="text-zinc-600 leading-relaxed">
                  At {{ b?.title || 'The Dental Clinic' }}, patients consistently highlight the exceptional care, patience, and clinical expertise provided by Dr. Raheel Mughal and associates. Whether you require a routine checkup, restorative treatment such as a root canal, or specialized dental care, our practice ensures a comfortable, hygienic, and reassuring environment.
                </p>
                <div class="space-y-4 pt-2">
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-zinc-900">Experienced Clinical Care</h3>
                      <p class="text-sm text-zinc-500">Patients frequently note Dr. Raheel's thorough expertise and gentle demeanor during complex procedures.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-zinc-900">Immaculate & Hygienic Environment</h3>
                      <p class="text-sm text-zinc-500">Our clinic maintains stringent standards of cleanliness and sterilization for your safety.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-zinc-900">Professional Staff</h3>
                      <p class="text-sm text-zinc-500">A cooperative, well-trained team dedicated to making your visit smooth and stress-free.</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-6">
                <div class="bg-zinc-50 border border-zinc-200/80 rounded-3xl p-8 lg:p-10 space-y-6">
                  <h3 class="text-xl font-bold text-zinc-900">Practice Information</h3>
                  <div class="space-y-4 text-sm">
                    <div class="flex items-start gap-3 pb-4 border-b border-zinc-200/60">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <p class="font-semibold text-zinc-900">Address</p>
                        <p class="text-zinc-600 mt-0.5">{{ b?.address || 'Clifton, Karachi, Pakistan' }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-3 pb-4 border-b border-zinc-200/60">
                      <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" />
                      <div>
                        <p class="font-semibold text-zinc-900">Phone</p>
                        <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-(--brand) hover:underline mt-0.5 block font-medium">{{ b.phone }}</a>
                      </div>
                    </div>
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-clock" class="w-5 h-5 text-(--brand) shrink-0" />
                      <div>
                        <p class="font-semibold text-zinc-900">Visiting Hours</p>
                        <p class="text-zinc-600 mt-0.5">Monday – Saturday: 3:00 PM – 9:00 PM</p>
                      </div>
                    </div>
                  </div>
                  <div class="pt-2">
                    <UButton as="a" href="#contact" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl">
                      Get in Touch
                    </UButton>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="py-20 lg:py-32 bg-zinc-50/50 border-y border-zinc-200/80">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Clinical Offerings</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Comprehensive Dental Care Services
              </h2>
              <p class="text-zinc-600 text-lg">
                Professional treatments tailored to maintain your oral health and restore your confident smile.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow">
                <div class="w-12 h-12 rounded-2xl bg-teal-50 flex items-center justify-center text-(--brand) mb-6">
                  <UIcon name="i-lucide-activity" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Root Canal Treatment</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Expert endodontic care performed with precision and care, praised by patients for a painless and efficient recovery.
                </p>
              </div>

              <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow">
                <div class="w-12 h-12 rounded-2xl bg-teal-50 flex items-center justify-center text-(--brand) mb-6">
                  <UIcon name="i-lucide-smile" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Restorative & General Dentistry</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Comprehensive evaluations, preventive cleanings, and restorative treatments designed to safeguard your long-term dental health.
                </p>
              </div>

              <div class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow">
                <div class="w-12 h-12 rounded-2xl bg-teal-50 flex items-center justify-center text-(--brand) mb-6">
                  <UIcon name="i-lucide-heart-handshake" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Patient-Centered Consultations</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Personalized dental consultations in a clean, hygienic environment with a friendly and supportive team.
                </p>
              </div>
            </div>
          </div>
        </section>

        <!-- Gallery Section -->
        <section v-if="b?.thumbnail" class="py-20 lg:py-32 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Clinic Gallery</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Inside Our Clinic
              </h2>
              <p class="text-zinc-600 text-lg">
                A glimpse into our modern, clean, and welcoming clinical facility in Karachi.
              </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6 max-w-4xl mx-auto">
              <div class="rounded-2xl overflow-hidden shadow-md aspect-4/3 border border-zinc-200/80 bg-zinc-50">
                <img
                  :src="b.thumbnail"
                  alt="Clinic facility view"
                  class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
              </div>
            </div>
          </div>
        </section>

        <!-- Reviews Section -->
        <section id="reviews" class="py-20 lg:py-32 bg-zinc-50/50 border-y border-zinc-200/80">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Patient Feedback</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Selected Reviews
              </h2>
              <div class="flex items-center justify-center gap-2 pt-2">
                <div class="flex items-center gap-1">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-amber-500" />
                  </template>
                </div>
                <span class="text-lg font-bold text-zinc-900">5.0 / 5.0</span>
                <span class="text-sm text-zinc-500">({{ b?.review_count || 12 }} Google reviews)</span>
              </div>
            </div>

            <div v-if="Array.isArray(b?.user_reviews) && b.user_reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
              <div
                v-for="(rev, idx) in b.user_reviews"
                :key="rev.review_id || idx"
                class="bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between"
              >
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-1">
                      <template v-for="i in (rev.Rating || 5)" :key="i">
                        <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                      </template>
                    </div>
                    <span class="text-xs text-zinc-400 font-medium">{{ rev.When || 'Verified patient' }}</span>
                  </div>
                  <p class="text-zinc-700 text-sm leading-relaxed italic">
                    "{{ rev.Description || rev.text_original || '' }}"
                  </p>
                </div>

                <div class="pt-6 mt-6 border-t border-zinc-100 flex items-center gap-3">
                  <UAvatar
                    v-if="rev.ProfilePicture"
                    :src="rev.ProfilePicture"
                    :alt="rev.Name || 'Patient'"
                    size="md"
                  />
                  <div v-else class="w-10 h-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm">
                    {{ (rev.Name || 'P').charAt(0) }}
                  </div>
                  <div>
                    <p class="font-bold text-sm text-zinc-900">{{ rev.Name || 'Verified Patient' }}</p>
                    <p class="text-xs text-zinc-500">Google Review</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Opening Hours Section -->
        <section id="hours" class="py-20 lg:py-32 bg-white">
          <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Schedule</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Opening Hours
              </h2>
              <p class="text-zinc-600">
                Visit us during our weekly visiting hours.
              </p>
            </div>

            <div class="bg-zinc-50 border border-zinc-200/80 rounded-3xl p-6 sm:p-10 shadow-xs">
              <div class="divide-y divide-zinc-200/60">
                <div
                  v-for="(times, day) in (b?.open_hours || {})"
                  :key="day"
                  class="py-4 flex items-center justify-between text-sm sm:text-base"
                  :class="{'font-bold text-(--brand)': todayName === day}"
                >
                  <span class="text-zinc-700 flex items-center gap-2">
                    {{ day }}
                    <UBadge v-if="todayName === day" size="xs" color="teal" variant="subtle">Today</UBadge>
                  </span>
                  <span class="font-medium text-zinc-900">
                    {{ Array.isArray(times) ? times.join(', ') : times }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Location Section -->
        <section id="location" class="py-20 lg:py-32 bg-zinc-50/50 border-t border-zinc-200/80">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Find Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Clinic Location & Directions
              </h2>
              <p class="text-zinc-600 text-lg">
                Conveniently situated in Clifton, Karachi, behind Javed Miadad Park.
              </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
              <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between space-y-6">
                <div class="space-y-6">
                  <h3 class="text-xl font-bold text-zinc-900">Visit Our Practice</h3>
                  <div class="space-y-4 text-sm">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <p class="font-semibold text-zinc-900">Address</p>
                        <p class="text-zinc-600 mt-0.5">{{ b?.address || 'Clifton, Karachi, Pakistan' }}</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" />
                      <div>
                        <p class="font-semibold text-zinc-900">Phone</p>
                        <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-(--brand) hover:underline mt-0.5 block font-medium">{{ b.phone }}</a>
                      </div>
                    </div>
                  </div>
                </div>

                <div>
                  <UButton
                    as="a"
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'The Dental Clinic Dr Raheel Mughal Karachi')}`"
                    target="_blank"
                    rel="noopener noreferrer"
                    block
                    size="lg"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl"
                  >
                    Open in Google Maps
                  </UButton>
                </div>
              </div>

              <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-zinc-200/80 shadow-xs min-h-[350px] bg-white">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full min-h-[350px] border-0"
                  loading="lazy"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full min-h-[350px] flex items-center justify-center bg-zinc-100 text-zinc-500">
                  Map location available via Google Maps
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- FAQ Section -->
        <section id="faq" class="py-20 lg:py-32 bg-white">
          <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Support</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Frequently Asked Questions
              </h2>
              <p class="text-zinc-600">
                Find answers to common questions about our dental clinic.
              </p>
            </div>

            <div class="space-y-4">
              <details
                v-for="(faq, idx) in faqs"
                :key="idx"
                class="group bg-zinc-50 border border-zinc-200/80 rounded-2xl p-6 open:bg-white open:shadow-md transition-all"
              >
                <summary class="flex items-center justify-between font-bold text-zinc-900 cursor-pointer list-none">
                  <span class="text-base sm:text-lg">{{ faq.q }}</span>
                  <span class="transition-transform group-open:rotate-180 text-zinc-500">
                    <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                  </span>
                </summary>
                <p class="mt-4 text-zinc-600 text-sm sm:text-base leading-relaxed">
                  {{ faq.a }}
                </p>
              </details>
            </div>
          </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="py-20 lg:py-32 bg-zinc-50/50 border-t border-zinc-200/80">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-(--brand-ink) text-xs font-semibold uppercase">
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Contact Our Practice
              </h2>
              <p class="text-zinc-600 text-lg">
                Send us a message or reach out directly to schedule your appointment.
              </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start max-w-5xl mx-auto">
              <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-8">
                <div>
                  <h3 class="text-xl font-bold text-zinc-900 mb-2">Direct Contact</h3>
                  <p class="text-sm text-zinc-600">Reach us via phone or visit our clinic during operating hours.</p>
                </div>

                <div class="space-y-6 text-sm">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-zinc-900">Phone</p>
                      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-(--brand) hover:underline mt-0.5 block font-medium">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-zinc-900">Location</p>
                      <p class="text-zinc-600 mt-0.5">{{ b?.address || 'Clifton, Karachi, Pakistan' }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-zinc-900">Hours</p>
                      <p class="text-zinc-600 mt-0.5">Monday – Saturday: 3:00 PM – 9:00 PM</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <div v-if="formStatus === 'success'" class="p-4 rounded-2xl bg-teal-50 text-teal-900 text-sm font-medium border border-teal-200">
                    Your email app should have opened with your message ready. If it did not, contact us directly at <span class="font-bold">drraheelmughal@gmail.com</span> or call <span class="font-bold">{{ b?.phone || '+92 310 2336336' }}</span>.
                  </div>

                  <div v-if="formError" class="p-4 rounded-2xl bg-red-50 text-red-900 text-sm font-medium border border-red-200">
                    {{ formError }}
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-900">Full Name <span class="text-red-500">*</span></label>
                    <input
                      id="name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input
                      id="email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                    <input
                      id="phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92..."
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help you?"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    ></textarea>
                  </div>

                  <div>
                    <button
                      type="submit"
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-colors cursor-pointer"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-zinc-500 text-center mt-3">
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
      <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
            <div class="md:col-span-6 space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-teal-900/50 flex items-center justify-center text-teal-400 font-bold text-xl">
                  <UIcon name="i-lucide-stethoscope" class="w-5 h-5" />
                </div>
                <span class="block font-semibold text-lg text-white">
                  {{ b?.title || 'The Dental Clinic' }}
                </span>
              </div>
              <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
                Professional dental care and compassionate treatment led by Dr. Raheel Mughal and associates in Clifton, Karachi.
              </p>
            </div>

            <div class="md:col-span-3 space-y-3">
              <p class="font-semibold text-white text-sm">Quick Links</p>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
                <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              </ul>
            </div>

            <div class="md:col-span-3 space-y-3">
              <p class="font-semibold text-white text-sm">Contact</p>
              <ul class="space-y-2 text-sm">
                <li v-if="b?.phone">
                  <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
                </li>
                <li>{{ b?.complete_address?.city || 'Karachi' }}, Pakistan</li>
              </ul>
            </div>
          </div>

          <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
            <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'The Dental Clinic' }}. All rights reserved.</p>
            <p class="mt-2 sm:mt-0">Professional Dental Services in Clifton, Karachi</p>
          </div>
        </div>
      </footer>

      <!-- Mobile Sticky Action Bar -->
      <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
        <a
          v-if="b?.phone"
          :href="`tel:${b.phone}`"
          class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-50 text-(--brand) font-semibold text-sm border border-teal-100"
        >
          <UIcon name="i-lucide-phone" class="w-4 h-4" />
          <span>Call Now</span>
        </a>
        <UButton as="a" href="#contact" class="flex-1 flex items-center justify-center py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-xs">
          Book Visit
        </UButton>
      </div>
    </div>
  </UApp>
</template>
