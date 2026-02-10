<template>
  <nav class="fixed top-0 left-0 right-0 z-50 bg-[#0a0e27]/90 backdrop-blur-md border-b border-gray-800/50">
    <div class="max-w-7xl mx-auto px-6 lg:px-8 py-4 flex items-center justify-between">
      <!-- Logo -->
      <a href="#home" @click.prevent="scrollToSection('home')" class="flex items-center gap-2 hover:opacity-80 transition-opacity">
        <svg class="w-6 h-6 text-white" fill="currentColor" viewBox="0 0 20 20">
          <path d="M10 3l2 6h6l-5 4 2 6-5-4-5 4 2-6-5-4h6z"/>
        </svg>
        <span class="text-white text-xl font-bold">Portfolio</span>
      </a>

      <!-- Desktop Navigation -->
      <div class="hidden md:flex gap-8 text-gray-400 font-medium">
        <a
          href="#home"
          @click.prevent="scrollToSection('home')"
          class="hover:text-white transition-colors"
          :class="{ 'text-white': activeSection === 'home' }"
        >
          Home
        </a>
        <a
          href="#about"
          @click.prevent="scrollToSection('about')"
          class="hover:text-white transition-colors"
          :class="{ 'text-white': activeSection === 'about' }"
        >
          About
        </a>
        <a
          href="#projects"
          @click.prevent="scrollToSection('projects')"
          class="hover:text-white transition-colors"
          :class="{ 'text-white': activeSection === 'projects' }"
        >
          Projects
        </a>
        <a
          href="#contact"
          @click.prevent="scrollToSection('contact')"
          class="hover:text-white transition-colors"
          :class="{ 'text-white': activeSection === 'contact' }"
        >
          Contact
        </a>
      </div>

      <!-- CTA Button -->
      <a
        href="#contact"
        @click.prevent="scrollToSection('contact')"
        class="hidden md:block px-6 py-2 border-2 border-blue-500 text-blue-400 rounded-full hover:bg-blue-500/10 transition-all font-medium glow-button"
      >
        Let's Talk
      </a>

      <!-- Mobile menu button -->
      <button
        @click="mobileMenuOpen = !mobileMenuOpen"
        class="md:hidden text-white p-2 hover:bg-white/5 rounded-lg transition"
        aria-label="Toggle menu"
      >
        <svg v-if="!mobileMenuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
        <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <!-- Mobile menu -->
    <transition name="slide-fade">
      <div
        v-if="mobileMenuOpen"
        class="md:hidden bg-[#0a0e27] border-t border-gray-800/50"
      >
        <div class="px-6 py-4 flex flex-col gap-2">
          <a
            href="#home"
            @click.prevent="scrollToSectionMobile('home')"
            class="text-gray-400 hover:text-white transition-colors py-3 px-4 rounded-lg hover:bg-white/5"
            :class="{ 'text-white bg-white/5': activeSection === 'home' }"
          >
            Home
          </a>
          <a
            href="#about"
            @click.prevent="scrollToSectionMobile('about')"
            class="text-gray-400 hover:text-white transition-colors py-3 px-4 rounded-lg hover:bg-white/5"
            :class="{ 'text-white bg-white/5': activeSection === 'about' }"
          >
            About
          </a>
          <a
            href="#projects"
            @click.prevent="scrollToSectionMobile('projects')"
            class="text-gray-400 hover:text-white transition-colors py-3 px-4 rounded-lg hover:bg-white/5"
            :class="{ 'text-white bg-white/5': activeSection === 'projects' }"
          >
            Projects
          </a>
          <a
            href="#contact"
            @click.prevent="scrollToSectionMobile('contact')"
            class="text-gray-400 hover:text-white transition-colors py-3 px-4 rounded-lg hover:bg-white/5"
            :class="{ 'text-white bg-white/5': activeSection === 'contact' }"
          >
            Contact
          </a>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const mobileMenuOpen = ref(false)
const activeSection = ref('home')

// Smooth scroll to section
const scrollToSection = (sectionId) => {
  const element = document.getElementById(sectionId)
  if (element) {
    const offsetTop = element.offsetTop - 80 // Account for fixed navbar height
    window.scrollTo({
      top: offsetTop,
      behavior: 'smooth'
    })
  }
}

// Smooth scroll for mobile (also closes menu)
const scrollToSectionMobile = (sectionId) => {
  scrollToSection(sectionId)
  mobileMenuOpen.value = false
}

// Update active section based on scroll position
const updateActiveSection = () => {
  const sections = ['home', 'about', 'projects', 'contact']
  const scrollPosition = window.scrollY + 200 // Offset for navbar

  for (const sectionId of sections) {
    const element = document.getElementById(sectionId)
    if (element) {
      const offsetTop = element.offsetTop
      const offsetBottom = offsetTop + element.offsetHeight

      if (scrollPosition >= offsetTop && scrollPosition < offsetBottom) {
        activeSection.value = sectionId
        break
      }
    }
  }
}

// Set up scroll listener
onMounted(() => {
  window.addEventListener('scroll', updateActiveSection)
  updateActiveSection() // Initialize on mount
})

onUnmounted(() => {
  window.removeEventListener('scroll', updateActiveSection)
})
</script>

<style scoped>
/* Mobile menu transition */
.slide-fade-enter-active {
  transition: all 0.3s ease-out;
}

.slide-fade-leave-active {
  transition: all 0.2s ease-in;
}

.slide-fade-enter-from {
  transform: translateY(-10px);
  opacity: 0;
}

.slide-fade-leave-to {
  transform: translateY(-10px);
  opacity: 0;
}

/* Glowing button effect */
@keyframes button-glow {
  0%, 100% {
    box-shadow: 
      0 0 5px rgba(59, 130, 246, 0.3),
      0 0 10px rgba(59, 130, 246, 0.2);
  }
  50% {
    box-shadow: 
      0 0 10px rgba(59, 130, 246, 0.5),
      0 0 20px rgba(59, 130, 246, 0.3),
      0 0 30px rgba(59, 130, 246, 0.2);
  }
}

.glow-button {
  animation: button-glow 2s ease-in-out infinite;
}

.glow-button:hover {
  animation: none;
  box-shadow: 
    0 0 15px rgba(59, 130, 246, 0.6),
    0 0 25px rgba(59, 130, 246, 0.4),
    0 0 35px rgba(59, 130, 246, 0.2);
}
</style>