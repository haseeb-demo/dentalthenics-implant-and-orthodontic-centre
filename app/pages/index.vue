<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental implant and orthodontic care in Karachi. Providing high-quality, comfortable dental services with patient-focused care. Book your visit today.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: 'Professional dental implant and orthodontic care in Karachi. Providing high-quality, comfortable dental services with patient-focused care. Book your visit today.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: 'Professional dental implant and orthodontic care in Karachi.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const sections = [
  { id: 'about', name: 'About' },
  { id: 'reviews', name: 'Reviews' },
  { id: 'location', name: 'Location' },
  { id: 'contact', name: 'Contact' }
]

const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.website) return
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@dentalthenics.com'}?subject=${encodeURIComponent('Enquiry from ' + form.name + ' via the website')}&body=${encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage:\n${form.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-gray-900 truncate">{{ b?.title || 'Dental Clinic' }}</a>
        <nav class="hidden md:flex gap-8 items-center">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand-ink)">{{ s.name }}</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold rounded-lg transition-colors">Book Now</a>
        </nav>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
    </header>

    <main>
      <section id="top" class="py-20 md:py-32 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6 text-balance">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing advanced dental implant and orthodontic care for your family's brightest smiles in Karachi.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="px-8 py-4 bg-(--brand) text-white font-semibold rounded-lg hover:bg-(--brand-dark)">Book Appointment</a>
          <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-gray-100 text-gray-900 font-semibold rounded-lg hover:bg-gray-200">Call Now</a>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center">
          <h2 class="text-3xl font-bold mb-8">About Our Practice</h2>
          <p class="text-lg text-gray-700 leading-relaxed">
            At {{ b?.title }}, we prioritize your dental health through patient-focused care. Our clinic in P.E.C.H.S. specializes in modern implant and orthodontic procedures, delivering high-quality treatment that is both reliable and accessible.
          </p>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4 sm:px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="r in (b?.user_reviews?.slice(0, 3) || [])" :key="r.review_id" class="p-6 border rounded-xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" size="md" />
              <div>
                <p class="font-semibold text-sm">{{ r.Name }}</p>
                <div class="flex text-yellow-400 text-xs">
                  <UIcon v-for="i in r.Rating" :key="i" name="i-lucide-star" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm line-clamp-4">{{ r.Description }}</p>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 border-t">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Find Us</h2>
            <p class="text-lg mb-4">{{ b?.address }}</p>
            <p class="text-(--brand-ink) font-semibold">{{ b?.phone }}</p>
          </div>
          <div class="h-64 bg-gray-100 rounded-xl overflow-hidden">
            <iframe 
              width="100%" height="100%" frameborder="0" style="border:0"
              :src="`https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY_HERE&q=${encodeURIComponent(b?.address || 'Karachi')}`"
              allowfullscreen loading="lazy" referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold mb-8 text-center">Contact Us</h2>
          <form @submit.prevent="submitForm" class="space-y-6">
            <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" v-model="form.website">
            <div>
              <label class="block text-sm font-medium mb-1">Full Name</label>
              <input v-model="form.name" required class="w-full p-3 border rounded-lg" placeholder="John Doe">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email Address</label>
              <input v-model="form.email" type="email" required class="w-full p-3 border rounded-lg" placeholder="john@example.com">
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-3 border rounded-lg" placeholder="How can we help you?"></textarea>
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <button type="submit" :disabled="status === 'sending'" class="w-full py-4 bg-(--brand) text-white font-bold rounded-lg hover:bg-(--brand-dark)">Send Enquiry</button>
          </form>
          <div v-if="status === 'success'" class="mt-6 p-4 bg-green-50 text-green-800 rounded-lg text-center" aria-live="polite">
            Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@dentalthenics.com' }}.
          </div>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-2 flex gap-2 pb-[env(safe-area-inset-bottom)] z-40">
      <a :href="`tel:${b?.phone}`" class="flex-1 py-3 text-center bg-gray-100 font-semibold rounded-lg">Call</a>
      <a href="#contact" class="flex-1 py-3 text-center bg-(--brand) text-white font-semibold rounded-lg">Book</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
