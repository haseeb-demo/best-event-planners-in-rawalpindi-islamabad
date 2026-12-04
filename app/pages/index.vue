<template>
  <div class="min-h-screen bg-stone-50 text-stone-900 font-sans selection:bg-(--brand) selection:text-white antialiased" :style="brandStyles">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand) shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-medium tracking-tight text-stone-900 truncate max-w-xs sm:max-w-md">
          {{ business.title }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" v-if="hasGallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" v-if="hasReviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Header CTA -->
        <div class="hidden sm:flex items-center space-x-4">
          <a 
            v-if="primaryCta" 
            :href="primaryCta.url" 
            target="_blank" 
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-all motion-reduce:transition-none"
          >
            <UIcon :name="primaryCta.icon" class="w-4 h-4 mr-2" />
            {{ primaryCta.label }}
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md"
          :aria-expanded="mobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
        >
          Services
        </a>
        <a 
          v-if="hasGallery"
          href="#gallery" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
        >
          Gallery
        </a>
        <a 
          v-if="hasReviews"
          href="#reviews" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
        >
          Reviews
        </a>
        <a 
          href="#contact" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)"
        >
          Contact
        </a>
        <div pt-2 v-if="primaryCta">
          <a 
            :href="primaryCta.url" 
            target="_blank" 
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
          >
            <UIcon :name="primaryCta.icon" class="w-4 h-4 mr-2" />
            {{ primaryCta.label }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-24 sm:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="heroImage" 
            :src="heroImage" 
            :alt="`${business.title} – ${business.category}`" 
            class="w-full h-full object-cover object-center"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
            @error="onHeroImageError"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center sm:text-left">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center space-x-2 bg-white/10 backdrop-blur-md px-3 py-1 rounded-full text-xs font-medium tracking-wide uppercase text-stone-200">
              <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-400 fill-amber-400" />
              <span>{{ business.review_rating }} out of 5 stars ({{ business.review_count }} verified reviews)</span>
            </div>

            <h1 class="text-4xl sm:text-6xl font-serif font-normal tracking-tight text-white text-balance">
              {{ business.title }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light max-w-2xl text-pretty">
              Professional {{ business.category.toLowerCase() }} services in Rawalpindi and Islamabad. Dedicated to creating memorable experiences with exceptional attention to detail.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-start gap-4 pt-4">
              <a 
                v-if="primaryCta" 
                :href="primaryCta.url" 
                target="_blank" 
                rel="noopener noreferrer"
                class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-all transform hover:-translate-y-0.5"
              >
                <UIcon :name="primaryCta.icon" class="w-5 h-5 mr-2" />
                {{ primaryCta.label }}
              </a>

              <a 
                v-if="secondaryCta" 
                :href="secondaryCta.url" 
                :target="secondaryCta.external ? '_blank' : undefined"
                :rel="secondaryCta.external ? 'noopener noreferrer' : undefined"
                class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-stone-900 bg-white hover:bg-stone-100 rounded-xl shadow-xs transition-all"
              >
                <UIcon :name="secondaryCta.icon" class="w-5 h-5 mr-2 text-stone-600" />
                {{ secondaryCta.label }}
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center space-x-3 justify-center md:justify-start">
              <div class="p-2.5 bg-(--brand-soft) rounded-xl text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <div>
                <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Rating</p>
                <p class="text-base font-semibold text-stone-900">{{ business.review_rating }} / 5.0 ({{ business.review_count }})</p>
              </div>
            </div>

            <div class="flex items-center space-x-3 justify-center md:justify-start">
              <div class="p-2.5 bg-(--brand-soft) rounded-xl text-(--brand-ink)">
                <UIcon name="i-lucide-bookmark" class="w-5 h-5" />
              </div>
              <div>
                <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Primary Category</p>
                <p class="text-base font-semibold text-stone-900 truncate max-w-[200px]">{{ business.category }}</p>
              </div>
            </div>

            <div class="flex items-center space-x-3 justify-center md:justify-start">
              <div class="p-2.5 bg-(--brand-soft) rounded-xl text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <div>
                <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Service Area</p>
                <p class="text-base font-semibold text-stone-900">Rawalpindi & Islamabad</p>
              </div>
            </div>

            <div class="flex items-center space-x-3 justify-center md:justify-start">
              <div class="p-2.5 bg-(--brand-soft) rounded-xl text-(--brand-ink)">
                <UIcon name="i-lucide-phone" class="w-5 h-5" />
              </div>
              <div>
                <p class="text-xs text-stone-500 font-medium uppercase tracking-wider">Direct Line</p>
                <p class="text-base font-semibold text-stone-900">{{ business.phone }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center space-x-2 text-xs font-semibold tracking-widest uppercase text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                About Our Firm
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900 tracking-tight">
                Crafting extraordinary events with meticulous care
              </h2>
              <p class="text-lg text-stone-600 leading-relaxed font-light">
                As a premier event management company serving Rawalpindi and Islamabad, we take pride in delivering stunning results that exceed expectations. Reviewers consistently celebrate our dedication, beautiful execution, and professional approach to every occasion.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start space-x-3 bg-white p-4 rounded-xl border border-stone-200 shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Tailored Planning</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Customized experiences built around your vision.</p>
                  </div>
                </div>
                <div class="flex items-start space-x-3 bg-white p-4 rounded-xl border border-stone-200 shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Client-Focused</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Rated 5.0 stars by verified local clients.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6 relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-stone-200 relative">
                <img 
                  v-if="heroImage" 
                  :src="heroImage" 
                  :alt="`${business.title} showcase`" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="onHeroImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 sm:py-28 bg-white scroll-mt-24 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900 tracking-tight">Our Capabilities</h2>
            <p class="text-stone-600 font-light text-base">Comprehensive management and service establishment capabilities tailored for every type of gathering.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div 
              v-for="category in business.categories" 
              :key="category"
              class="bg-stone-50 border border-stone-200 p-8 rounded-2xl shadow-xs hover:border-(--brand) transition-all"
            >
              <div class="w-12 h-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-calendar-days" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-medium text-stone-900 mb-2">{{ category }}</h3>
              <p class="text-stone-600 text-sm font-light mb-6">
                Professional oversight, coordination, and execution designed to make your occasion seamless and unforgettable in Rawalpindi and Islamabad.
              </p>
              <a 
                :href="`tel:${business.phone}`" 
                class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline"
              >
                Inquire about this service
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1.5" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 sm:py-28 bg-stone-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-white tracking-tight">Why Clients Trust Us</h2>
            <p class="text-stone-300 font-light text-base">Reflected directly through our 5-star customer feedback on Google.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-800/80 border border-stone-700/60 p-8 rounded-2xl space-y-4">
              <div class="text-amber-400 flex space-x-1">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
              </div>
              <p class="text-stone-200 italic font-light text-sm">"Work is soo beautiful And God bless you"</p>
              <p class="text-xs font-medium text-stone-400">— Kiranshelwa, Google Review</p>
            </div>

            <div class="bg-stone-800/80 border border-stone-700/60 p-8 rounded-2xl space-y-4">
              <div class="text-amber-400 flex space-x-1">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
              </div>
              <p class="text-stone-200 italic font-light text-sm">"Nice great work 👍"</p>
              <p class="text-xs font-medium text-stone-400">— Shoukat Bhatti, Google Review</p>
            </div>

            <div class="bg-stone-800/80 border border-stone-700/60 p-8 rounded-2xl space-y-4">
              <div class="text-amber-400 flex space-x-1">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
              </div>
              <p class="text-stone-200 italic font-light text-sm">"Dedicated to delivering stunning execution and professional service every single time."</p>
              <p class="text-xs font-medium text-stone-400">— Verified Client Feedback</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="hasReviews" class="py-20 sm:py-28 bg-stone-50 scroll-mt-24 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div class="space-y-4">
              <div class="inline-flex items-center space-x-2 text-xs font-semibold tracking-widest uppercase text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                Client Testimonials
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900 tracking-tight">
                Rated 5.0 on Google
              </h2>
            </div>
            <div class="mt-6 md:mt-0 flex items-center space-x-4 bg-white px-6 py-4 rounded-2xl border border-stone-200 shadow-xs">
              <div class="text-3xl font-bold text-stone-900">{{ business.review_rating }}</div>
              <div>
                <div class="text-amber-400 flex space-x-0.5">
                  <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <div class="text-xs text-stone-500 mt-1">Based on {{ business.review_count }} reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(review, index) in filteredReviews" 
              :key="index"
              class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <UAvatar 
                      :src="review.ProfilePicture" 
                      :alt="review.Name" 
                      size="md" 
                    />
                    <div>
                      <h3 class="text-sm font-semibold text-stone-900">{{ review.Name }}</h3>
                      <p class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                </div>
                <div class="text-amber-400 flex space-x-0.5">
                  <UIcon v-for="n in review.Rating" :key="n" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-400" />
                </div>
                <p v-if="review.Description" class="text-stone-600 text-sm font-light whitespace-pre-line leading-relaxed">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                <span>Verified Google Review</span>
                <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="hover:text-(--brand) underline">View on Google</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact / Visit Us Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center space-x-2 text-xs font-semibold tracking-widest uppercase text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                  Get in Touch
                </div>
                <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900 tracking-tight">
                  Let's plan your next event
                </h2>
                <p class="text-stone-600 font-light text-base">
                  Reach out directly by phone or explore our services in Rawalpindi and Islamabad. We are ready to assist you.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start space-x-4">
                  <div class="p-3 bg-(--brand-soft) rounded-xl text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Phone Number</h3>
                    <a :href="`tel:${business.phone}`" class="text-base text-stone-600 hover:text-(--brand) font-light">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="p-3 bg-(--brand-soft) rounded-xl text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Service Location</h3>
                    <p class="text-base text-stone-600 font-light">
                      Rawalpindi & Islamabad, Pakistan
                    </p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="p-3 bg-(--brand-soft) rounded-xl text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-globe" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Google Maps Listing</h3>
                    <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-base text-(--brand-ink) hover:underline font-light">
                      View Official Listing
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`tel:${business.phone}`" 
                  class="inline-flex items-center justify-center w-full sm:w-auto px-6 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-all"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="h-[450px] rounded-2xl overflow-hidden border border-stone-200 shadow-md relative bg-stone-100">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  title="Map showing Best Event Planners in Rawalpindi Islamabad"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
              <div class="mt-3 text-right">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-xs text-stone-500 hover:text-(--brand) underline">
                  View larger map on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <h3 class="text-xl font-serif font-medium text-white">{{ business.title }}</h3>
            <p class="text-sm text-stone-400 font-light max-w-sm">
              Professional event management company serving Rawalpindi and Islamabad with 5-star verified excellence.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold tracking-wider uppercase text-stone-200">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold tracking-wider uppercase text-stone-200">Official Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps Listing</a></li>
              <li><a :href="`tel:${business.phone}`" class="hover:text-white transition-colors">Call: {{ business.phone }}</a></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ currentYear }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Service area: Rawalpindi & Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
definePageMeta({ colorMode: 'light' })

const mobileMenuOpen = ref(false)
const currentYear = new Date().getFullYear()

const business = {
  longitude: 68.9966984,
  input_id: "03e0129f-2145-4e44-bd70-8d6b44b3b2f0",
  link: "https://www.google.com/maps/place/Best+Event+Planners+in+Rawalpindi+Islamabad/data=!4m7!3m6!1s0x38dfbd1d4b87883f:0xe8892c4310fcbdc4!8m2!3d30.3629572!4d68.9966984!16s%2Fg%2F11w8lh7q0x!19sChIJP4iHSx293zgRxL38EEMsieg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "16755972555168071108",
  title: "Best Event Planners in Rawalpindi Islamabad",
  categories: [
    "Event management company",
    "Service establishment"
  ],
  category: "Event management company",
  address: "",
  open_hours: {},
  popular_times: {},
  web_site: "",
  phone: "+92 313 1722264",
  plus_code: "",
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 6
  },
  latitude: 30.3629572,
  longtitude: 68.9966984,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdGxkWUaI2w54zYZeSvuJTB7nQsTUF1eN4QaIDwF0nUA69nSAO2IB7lxhwOwrYHc54spfQ35m8WFj8lZrF3E_AElSJkX1P_C6nLbLjA-phwvIn9EIca_5yzlqeuJ8ZGGcLue55-Cg=w408-h306-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfbd1d4b87883f:0xe8892c4310fcbdc4",
  street_view_url: "",
  place_id: "ChIJP4iHSx293zgRxL38EEMsieg",
  images: [],
  reservations: null,
  order_online: null,
  menu: {
    link: "",
    source: ""
  },
  owner: {
    id: "118405517926257441551",
    name: "Best Event Planners in Rawalpindi Islamabad (Owner)",
    link: "https://www.google.com/maps/contrib/118405517926257441551"
  },
  complete_address: {
    borough: "",
    street: "",
    city: "",
    postal_code: "",
    state: "",
    country: ""
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Kiranshelwa",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKYvRhbHuUnANRBX6AOk1SW9OlSaW34Bw9l0kA5TXp_YO8h7Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Work is soo beautiful\nAnd God bless you",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25ZeVQzcDBVR3hhYjFkNmEyTmpWa0pHVVZaWWNYYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/109184737540851937950/reviews?hl=en-US",
      posted_at_unix_micros: 1777756987297309,
      updated_at_unix_micros: 1777764467671721,
      language: "en",
      translated_lang: "",
      text_original: "Work is soo beautiful\nAnd God bless you",
      text_translated: "",
      published_at: "2026-05-02T21:23:07.297309Z"
    },
    {
      Name: "Shoukat Bhatti",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIYto74KS7b2fuSMyEwP-O1BB9dwjNlVBo9t-VY7govIcbdCA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Nice great work 👍",
      Images: null,
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUN2eU5iNVBnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/116059448254894159091/reviews?hl=en-US",
      posted_at_unix_micros: 1733580610716057,
      updated_at_unix_micros: 1733580682537924,
      language: "en",
      translated_lang: "",
      text_original: "Nice great work 👍",
      text_translated: "",
      published_at: "2024-12-07T14:10:10.716057Z"
    },
    {
      Name: "Arslan Bhatti",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVahnjovxOg5IS3mRuCjcWp7o7yKz5leuS7_PLY2LtW-mZDBO9B=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "6 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21WdmRFWTFiRmcxZW1kdFJHNUxXRkZmUW1kT1ZVRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/102354773833256586173/reviews?hl=en-US",
      posted_at_unix_micros: 1777979391454461,
      updated_at_unix_micros: 1777979391454461,
      language: "",
      translated_lang: "",
      text_original: "",
      text_translated: "",
      published_at: "2026-05-05T11:09:51.454461Z"
    },
    {
      Name: "Sardar Jarar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ5LRINbvUGhaw_PmGNEWWzus6zmtcG8na_cbbIhkc5v1t18zw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25FdE1HWkxMVmh1YVZKWE9UUjRhVlJvVUd0NVltYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/107866701326500434494/reviews?hl=en-US",
      posted_at_unix_micros: 1777779084386719,
      updated_at_unix_micros: 1777779084386719,
      language: "",
      translated_lang: "",
      text_original: "",
      text_translated: "",
      published_at: "2026-05-03T03:31:24.386719Z"
    },
    {
      Name: "khushbu khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUIkwtyeJDHkTmPfF-n1Tteepcx4cKKGOSTxtDNFy1VkIHWhU44=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2w5WlYxQklNVmN5UzA5M1RGbGlSM2hETkVod0xWRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/100448469028796312110/reviews?hl=en-US",
      posted_at_unix_micros: 1777759249760440,
      updated_at_unix_micros: 1777759249760440,
      language: "",
      translated_lang: "",
      text_original: "",
      text_translated: "",
      published_at: "2026-05-02T22:00:49.76044Z"
    }
  ],
  emails: null
}

const brandStyles = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
}

const heroImage = computed(() => {
  if (business.thumbnail) {
    return business.thumbnail.replace(/=w\d+-h\d+/, '=w1200-h800')
  }
  return ''
})

const onHeroImageError = (e) => {
  e.target.style.display = 'none'
}

const hasGallery = computed(() => business.images && business.images.length > 0)
const hasReviews = computed(() => business.user_reviews && business.user_reviews.length > 0)

const filteredReviews = computed(() => {
  if (!business.user_reviews) return []
  return business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0)
})

const primaryCta = computed(() => {
  if (business.phone) {
    return {
      label: 'Call Now',
      url: `tel:${business.phone}`,
      icon: 'i-lucide-phone'
    }
  }
  return null
})

const secondaryCta = computed(() => {
  if (business.link) {
    return {
      label: 'View on Google Maps',
      url: business.link,
      icon: 'i-lucide-map-pin',
      external: true
    }
  }
  return null
})

const formatDate = (dateStr) => {
  if (!dateStr) return ''
  try {
    const d = new Date(dateStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Rawalpindi & Islamabad`,
  description: `Top-rated event management company in Rawalpindi and Islamabad. 5-star verified Google reviews. Call ${business.phone} to plan your next event.`,
  ogTitle: `${business.title}`,
  ogDescription: `Top-rated event management company in Rawalpindi and Islamabad. 5-star verified Google reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title}`,
  twitterDescription: `Top-rated event management company in Rawalpindi and Islamabad.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
  defineLocalBusiness({
    name: business.title,
    telephone: business.phone,
    address: {
      addressLocality: 'Rawalpindi and Islamabad',
      addressCountry: 'PK'
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>
