<template>
  <div class="min-h-screen bg-[#0a0e27] relative overflow-hidden">
    <!-- Animated stars background -->
    <div class="fixed inset-0 pointer-events-none">
      <div
        v-for="star in backgroundStars"
        :key="star.id"
        class="absolute rounded-full bg-white animate-twinkle"
        :style="{
          left: star.x + '%',
          top: star.y + '%',
          width: star.size + 'px',
          height: star.size + 'px',
          animationDelay: star.delay + 's',
          opacity: star.opacity
        }"
      ></div>
    </div>

    <!-- Navigation -->
    <Navigation />

    <!-- Hero Section -->
    <section id="home" class="relative min-h-screen flex flex-col items-center justify-center px-6 pt-20">
      <!-- Floating stars decoration -->
      <svg class="w-8 h-8 text-yellow-400 absolute top-32 left-20 animate-float hidden lg:block" fill="currentColor" viewBox="0 0 20 20">
        <path d="M10 3l2 6h6l-5 4 2 6-5-4-5 4 2-6-5-4h6z"/>
      </svg>

      <!-- Welcome Badge -->
      <div class="flex items-center gap-2 px-5 py-2.5 border border-gray-700/50 rounded-full mb-10 bg-gray-900/30 backdrop-blur-sm">
        <svg class="w-5 h-5 text-yellow-400" fill="currentColor" viewBox="0 0 20 20">
          <path d="M10 3l2 6h6l-5 4 2 6-5-4-5 4 2-6-5-4h6z"/>
        </svg>
        <span class="text-gray-300 text-sm font-medium">Welcome to my universe</span>
      </div>

      <!-- Main Heading -->
      <h1 class="text-3xl md:text-4xl lg:text-5xl xl:text-6xl font-bold text-center mb-8 leading-tight">
        <span class="text-white">Hi, I'm </span>
        <span class="text-blue-400 glow-text">Ravie Jay Puspus</span>
      </h1>

      <!-- Subtitle -->
      <p class="text-lg md:text-xl lg:text-2xl text-gray-400 text-center max-w-4xl mb-14 px-4 leading-relaxed">
        A passionate <span class="text-white font-semibold">Full-Stack Developer</span> crafting digital experiences across the cosmos
      </p>

      <!-- CTA Buttons -->
      <div class="flex flex-col sm:flex-row gap-5 mb-16">
        <a
          href="#projects"
          class="px-10 py-4 bg-blue-500 text-white text-base font-medium rounded-full hover:bg-blue-600 transition-all duration-300 flex items-center justify-center gap-2 group shadow-lg shadow-blue-500/30"
        >
          Explore My Work
          <svg class="w-5 h-5 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
          </svg>
        </a>
        <a
          href="#about"
          class="px-10 py-4 border-2 border-gray-600 text-white text-base font-medium rounded-full hover:bg-white/5 hover:border-gray-500 transition-all duration-300 text-center"
        >
          About Me
        </a>
      </div>

      <!-- Scroll indicator -->
      <a href="#about" class="absolute bottom-12 animate-bounce">
        <svg class="w-6 h-6 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
        </svg>
      </a>

      <!-- Floating stars decoration -->
      <svg class="w-6 h-6 text-blue-400 absolute bottom-40 right-32 animate-float-delayed hidden lg:block" fill="currentColor" viewBox="0 0 20 20">
        <path d="M10 3l2 6h6l-5 4 2 6-5-4-5 4 2-6-5-4h6z"/>
      </svg>
    </section>

    <!-- About Section -->
    <section id="about" class="relative min-h-screen py-24 px-6">
      <div class="max-w-7xl mx-auto">
        <!-- Section Label -->
        <div class="mb-6">
          <span class="text-blue-400 text-sm font-semibold tracking-wide uppercase">About Me</span>
        </div>

        <!-- Section Title -->
        <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white mb-20">
          Navigating the Digital Galaxy
        </h2>

        <div class="grid lg:grid-cols-2 gap-16 xl:gap-20 items-center">
          <!-- Left: Text Content -->
          <div class="space-y-8">
            <!-- Bio Text -->
            <div class="space-y-6 text-gray-300 text-base md:text-lg leading-relaxed">
              <p>
                I'm a developer who believes in creating experiences that transcend the ordinary. With years of experience in building modern web applications, I bring ideas to life with clean code and stunning designs.
              </p>
              <p>
                When I'm not coding, you'll find me exploring new technologies, contributing to open source, or gazing at the stars for inspiration.
              </p>
            </div>

            <!-- Skills Grid -->
            <div class="grid sm:grid-cols-2 gap-5 mt-12">
              <!-- Development -->
              <div class="p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300 group">
                <svg class="w-12 h-12 text-blue-400 mb-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/>
                </svg>
                <h3 class="text-white text-lg font-semibold mb-2">Development</h3>
                <p class="text-sm text-gray-400 leading-relaxed">Vue, Laravel, Yii2</p>
              </div>

              <!-- Design -->
              <div class="p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300 group">
                <svg class="w-12 h-12 text-blue-400 mb-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"/>
                </svg>
                <h3 class="text-white text-lg font-semibold mb-2">Design</h3>
                <p class="text-sm text-gray-400 leading-relaxed">UI/UX, Figma</p>
              </div>

              <!-- Performance -->
              <div class="p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300 group">
                <svg class="w-12 h-12 text-blue-400 mb-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                </svg>
                <h3 class="text-white text-lg font-semibold mb-2">Performance</h3>
                <p class="text-sm text-gray-400 leading-relaxed">Optimization, Speed</p>
              </div>

              <!-- Innovation -->
              <div class="p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300 group">
                <svg class="w-12 h-12 text-blue-400 mb-5 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"/>
                </svg>
                <h3 class="text-white text-lg font-semibold mb-2">Automation</h3>
                <p class="text-sm text-gray-400 leading-relaxed">N8N</p>
              </div>
            </div>
          </div>

          <!-- Right: Avatar/Image -->
          <div class="flex justify-center lg:justify-end">
            <div class="relative w-full max-w-md">
              <!-- Orbit rings -->
              <div class="absolute inset-0 rounded-full border-2 border-blue-500/20 animate-spin-slow w-full aspect-square"></div>
              <div class="absolute inset-0 rounded-full border-2 border-purple-500/15 animate-spin-reverse w-full aspect-square" style="animation-duration: 15s;"></div>

              <!-- Orbiting dots -->
              <div class="absolute top-0 left-1/2 w-3 h-3 bg-yellow-400 rounded-full animate-orbit shadow-lg shadow-yellow-400/50"></div>
              <div class="absolute top-1/2 right-0 w-2.5 h-2.5 bg-blue-400 rounded-full animate-orbit-reverse shadow-lg shadow-blue-400/50"></div>
              <div class="absolute bottom-0 left-1/2 w-2.5 h-2.5 bg-purple-400 rounded-full animate-orbit shadow-lg shadow-purple-400/50" style="animation-delay: 2s;"></div>

              <!-- Center avatar -->
              <div class="relative z-10 w-64 h-64 md:w-80 md:h-80 lg:w-96 lg:h-96 rounded-full bg-gradient-to-br from-blue-600 to-purple-600 flex items-center justify-center mx-auto shadow-2xl">
                <div class="text-8xl md:text-9xl">👨‍🚀</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="relative min-h-screen py-24 px-6">
      <div class="max-w-7xl mx-auto">
        <!-- Section Label -->
        <div class="text-center mb-6">
          <span class="text-blue-400 text-sm font-semibold tracking-wide uppercase">My Work</span>
        </div>

        <!-- Section Title -->
        <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white text-center mb-6">
          Stellar Projects
        </h2>

        <p class="text-gray-400 text-center text-base md:text-lg max-w-2xl mx-auto mb-20 leading-relaxed">
          Hover over the stars to explore my constellation of projects. Each star represents a unique journey through code.
        </p>

        <!-- Constellation Canvas - Desktop -->
        <div class="hidden md:block relative h-[600px] border border-gray-800/50 rounded-2xl bg-gray-900/20 backdrop-blur overflow-hidden mb-12 shadow-xl">
          <!-- SVG for constellation lines -->
          <svg class="absolute inset-0 w-full h-full pointer-events-none">
            <g v-for="(project, index) in projects" :key="'line-' + index">
              <line
                v-for="connection in project.connections"
                :key="'conn-' + index + '-' + connection"
                :x1="projects[index].x + '%'"
                :y1="projects[index].y + '%'"
                :x2="projects[connection].x + '%'"
                :y2="projects[connection].y + '%'"
                :stroke="hoveredProject === index || hoveredProject === connection ? '#3b82f6' : '#1e293b'"
                :stroke-width="hoveredProject === index || hoveredProject === connection ? '2' : '1'"
                class="transition-all duration-300"
                :opacity="hoveredProject === index || hoveredProject === connection ? '0.6' : '0.3'"
              />
            </g>
          </svg>

          <!-- Project Stars -->
          <div
            v-for="(project, index) in projects"
            :key="'star-' + index"
            class="absolute transition-all duration-300 cursor-pointer group"
            :style="{
              left: project.x + '%',
              top: project.y + '%',
              transform: 'translate(-50%, -50%)'
            }"
            @mouseenter="hoveredProject = index"
            @mouseleave="hoveredProject = null"
          >
            <!-- Star glow effect -->
            <div
              class="absolute inset-0 rounded-full blur-xl transition-all duration-300"
              :class="hoveredProject === index ? 'bg-yellow-400 opacity-60 scale-150' : 'bg-yellow-400 opacity-20 scale-100'"
              style="width: 40px; height: 40px; margin: -12px;"
            ></div>

            <!-- Star icon -->
            <svg
              class="relative z-10 transition-all duration-300"
              :class="hoveredProject === index ? 'text-yellow-300 scale-125' : 'text-yellow-400 scale-100'"
              :width="hoveredProject === index ? '32' : '24'"
              :height="hoveredProject === index ? '32' : '24'"
              fill="currentColor"
              viewBox="0 0 20 20"
            >
              <path d="M10 3l2 6h6l-5 4 2 6-5-4-5 4 2-6-5-4h6z"/>
            </svg>

            <!-- Project Info Card (appears on hover) -->
            <!-- Smart positioning: adjust both horizontal and vertical based on star location -->
            <transition name="fade-scale">
              <div
                v-if="hoveredProject === index"
                class="absolute w-80 p-6 bg-gray-900 border border-gray-700 rounded-xl shadow-2xl z-50"
                :class="[
                  project.x > 60 ? 'right-full mr-6' : 'left-full ml-6',
                  project.y < 25 ? 'top-0' : project.y > 75 ? 'bottom-0' : 'top-1/2 -translate-y-1/2'
                ]"
              >
                <!-- Arrow pointing to star -->
                <div 
                  class="absolute w-3 h-3 bg-gray-900 border-gray-700 rotate-45"
                  :class="[
                    project.x > 60 ? '-right-1.5 border-r border-t' : '-left-1.5 border-l border-b',
                    project.y < 25 ? 'top-6' : project.y > 75 ? 'bottom-6' : 'top-1/2 -translate-y-1/2'
                  ]"
                ></div>

                <div class="flex items-start gap-4 mb-4">
                  <div class="text-4xl">{{ project.icon }}</div>
                  <div class="flex-1">
                    <h3 class="text-xl font-bold text-white mb-2">{{ project.title }}</h3>
                    <p class="text-sm text-gray-400 leading-relaxed mb-4">{{ project.description }}</p>
                  </div>
                </div>

                <div class="flex flex-wrap gap-2 mb-4">
                  <span
                    v-for="tech in project.technologies"
                    :key="tech"
                    class="px-3 py-1 text-xs bg-blue-500/20 text-blue-300 rounded-full font-medium"
                  >
                    {{ tech }}
                  </span>
                </div>

                <div class="flex gap-3">
                  <a
                    v-if="project.liveUrl"
                    :href="project.liveUrl"
                    target="_blank"
                    class="flex-1 px-4 py-2 bg-blue-500 text-white text-sm font-medium rounded-lg hover:bg-blue-600 transition text-center"
                  >
                    Live Demo
                  </a>
                  <a
                    v-if="project.githubUrl"
                    :href="project.githubUrl"
                    target="_blank"
                    class="flex-1 px-4 py-2 border border-gray-600 text-gray-300 text-sm font-medium rounded-lg hover:bg-gray-800 transition text-center"
                  >
                    GitHub
                  </a>
                </div>
              </div>
            </transition>
          </div>
        </div>

        <!-- Project Grid - Mobile -->
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 md:hidden">
          <div
            v-for="(project, index) in projects"
            :key="'mobile-' + index"
            class="p-6 bg-gray-900/50 border border-gray-800 rounded-xl hover:border-blue-500/50 transition-all duration-300 backdrop-blur"
          >
            <div class="text-4xl mb-4">{{ project.icon }}</div>
            <h3 class="text-xl font-bold text-white mb-2">{{ project.title }}</h3>
            <p class="text-sm text-gray-400 leading-relaxed mb-4">{{ project.description }}</p>

            <div class="flex flex-wrap gap-2 mb-4">
              <span
                v-for="tech in project.technologies"
                :key="tech"
                class="px-3 py-1 text-xs bg-blue-500/20 text-blue-300 rounded-full font-medium"
              >
                {{ tech }}
              </span>
            </div>

            <div class="flex gap-3">
              <a
                v-if="project.liveUrl"
                :href="project.liveUrl"
                target="_blank"
                class="flex-1 px-4 py-2 bg-blue-500 text-white text-sm font-medium rounded-lg hover:bg-blue-600 transition text-center"
              >
                Live Demo
              </a>
              <a
                v-if="project.githubUrl"
                :href="project.githubUrl"
                target="_blank"
                class="flex-1 px-4 py-2 border border-gray-600 text-gray-300 text-sm font-medium rounded-lg hover:bg-gray-800 transition text-center"
              >
                GitHub
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="relative min-h-screen py-24 px-6">
      <div class="max-w-6xl mx-auto">
        <!-- Section Label -->
        <div class="text-center mb-6">
          <span class="text-blue-400 text-sm font-semibold tracking-wide uppercase">Get In Touch</span>
        </div>

        <!-- Section Title -->
        <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white text-center mb-6">
          Let's Build Something Amazing
        </h2>

        <p class="text-gray-400 text-center text-base md:text-lg max-w-2xl mx-auto mb-20 leading-relaxed">
          Have a project in mind? Let's connect and bring your ideas to life.
        </p>

        <div class="grid lg:grid-cols-2 gap-10 xl:gap-16">
          <!-- Contact Form -->
          <div class="p-8 lg:p-10 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur">
            <h3 class="text-2xl font-bold text-white mb-8">Send a Message</h3>

            <form @submit.prevent="handleSubmit" class="space-y-6">
              <div>
                <label class="block text-sm font-medium text-gray-300 mb-2">Name</label>
                <input
                  type="text"
                  v-model="form.name"
                  class="w-full px-4 py-3 bg-gray-800/50 border border-gray-700 rounded-xl text-white placeholder-gray-500 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition"
                  placeholder="Your name"
                  required
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-300 mb-2">Email</label>
                <input
                  type="email"
                  v-model="form.email"
                  class="w-full px-4 py-3 bg-gray-800/50 border border-gray-700 rounded-xl text-white placeholder-gray-500 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition"
                  placeholder="your.email@example.com"
                  required
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-300 mb-2">Message</label>
                <textarea
                  v-model="form.message"
                  rows="5"
                  class="w-full px-4 py-3 bg-gray-800/50 border border-gray-700 rounded-xl text-white placeholder-gray-500 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition resize-none"
                  placeholder="Tell me about your project..."
                  required
                ></textarea>
              </div>

              <button
                type="submit"
                class="w-full px-6 py-4 bg-blue-500 text-white font-medium rounded-xl hover:bg-blue-600 transition-all duration-300 flex items-center justify-center gap-2 group shadow-lg shadow-blue-500/30"
              >
                Send Message
                <svg class="w-5 h-5 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
                </svg>
              </button>
            </form>
          </div>

          <!-- Contact Info -->
          <div class="space-y-6">
            <!-- Email -->
            <div class="p-6 lg:p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300">
              <div class="flex items-start gap-5">
                <div class="p-3 bg-blue-500/20 rounded-xl">
                  <svg class="w-6 h-6 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="text-white font-semibold text-lg mb-2">Email</h3>
                  <a href="mailto:puspusraviejay@gmail.com" class="text-gray-400 hover:text-blue-400 transition">
                    puspusraviejay@gmail.com
                  </a>
                </div>
              </div>
            </div>

            <!-- Location -->
            <div class="p-6 lg:p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300">
              <div class="flex items-start gap-5">
                <div class="p-3 bg-blue-500/20 rounded-xl">
                  <svg class="w-6 h-6 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="text-white font-semibold text-lg mb-2">Location</h3>
                  <p class="text-gray-400">Butuan City, Phillipines</p>
                </div>
              </div>
            </div>

            <!-- Social Media -->
            <div class="p-6 lg:p-7 border border-gray-800 rounded-2xl bg-gray-900/30 backdrop-blur hover:border-blue-500/50 transition-all duration-300">
              <div class="flex items-start gap-5">
                <div class="p-3 bg-blue-500/20 rounded-xl">
                  <svg class="w-6 h-6 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                  </svg>
                </div>
                <div>
                  <h3 class="text-white font-semibold text-lg mb-3">Social Media</h3>
                  <div class="flex gap-4">
                    <a href="https://github.com/raviejay" class="text-gray-400 hover:text-blue-400 transition-colors">
                      <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                      </svg>
                    </a>
                    <a href="www.linkedin.com/in/ravie-jay-puspus-a572ba344" class="text-gray-400 hover:text-blue-400 transition-colors">
                      <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                      </svg>
                    </a>
                    <!-- <a href="#" class="text-gray-400 hover:text-blue-400 transition-colors">
                      <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/>
                      </svg>
                    </a> -->
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Footer -->
        <div class="text-center mt-24 pt-10 border-t border-gray-800/50">
          <p class="text-gray-400 text-sm">
            © 2026 Ravie. Crafted with ❤️ and ☕
          </p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Navigation from '../components/Navigation.vue'

const hoveredProject = ref(null)

// Background stars
const backgroundStars = ref([])
for (let i = 0; i < 100; i++) {
  backgroundStars.value.push({
    id: i,
    x: Math.random() * 100,
    y: Math.random() * 100,
    size: Math.random() * 2 + 1,
    opacity: Math.random() * 0.5 + 0.2,
    delay: Math.random() * 3
  })
}

// Projects as constellation stars forming Aquarius pattern (based on actual constellation)
const projects = ref([
  {
    title: 'Panaraga Pulse',
    description: 'Panaraga Pulse is a qr powered coral reef monitoring app designed to collect, track, and visualize data on reef health and marine conditions.',
    icon: '🛒',
    technologies: ['Vue.js', 'Supabase'],
    x: 20,
    y: 15,
    connections: [1],
    liveUrl: 'https://panaraga-pulse.vercel.app/',
    githubUrl: 'https://github.com/raviejay/PanaragaPulse'
  },
  {
    title: 'Career Ques',
    description: 'A job portal that helps job seekers find and apply to jobs.',
    icon: '📊',
    technologies: ['React', 'TypeScript', 'Chart.js', 'Firebase'],
    x: 35,
    y: 25,
    connections: [0, 2],
    liveUrl: 'https://career-quest-frontend.vercel.app/',
    githubUrl: 'https://github.com/raviejay/CareerQuestFrontend'
  },
  {
    title: 'AI Chat Application',
    description: 'Real-time chat app with AI-powered message suggestions and sentiment analysis.',
    icon: '💬',
    technologies: ['Vue.js', 'Python', 'WebSocket', 'OpenAI'],
    x: 45,
    y: 40,
    connections: [1, 3],
    liveUrl: 'https://example.com',
    githubUrl: 'https://github.com/yourusername/project3'
  },
  {
    title: 'Task Management Tool',
    description: 'Collaborative project management platform with kanban boards and team features.',
    icon: '✅',
    technologies: ['Nuxt.js', 'Supabase', 'Tailwind'],
    x: 30,
    y: 55,
    connections: [2, 4],
    liveUrl: 'https://example.com',
    githubUrl: 'https://github.com/yourusername/project4'
  },
  {
    title: 'Weather Forecast App',
    description: 'Beautiful weather application with 7-day forecasts and interactive maps.',
    icon: '🌤️',
    technologies: ['React', 'OpenWeather API', 'Leaflet'],
    x: 40,
    y: 70,
    connections: [3, 5],
    liveUrl: 'https://example.com',
    githubUrl: 'https://github.com/yourusername/project5'
  },
  {
    title: 'Portfolio Generator',
    description: 'Tool to create stunning developer portfolios with customizable themes.',
    icon: '🎨',
    technologies: ['Vue.js', 'Vite', 'Tailwind CSS'],
    x: 55,
    y: 60,
    connections: [4, 6],
    liveUrl: 'https://example.com',
    githubUrl: 'https://github.com/yourusername/project6'
  },
  {
    title: 'Fitness Tracker',
    description: 'Mobile-first fitness tracking app with workout plans and progress analytics.',
    icon: '💪',
    technologies: ['React Native', 'Node.js', 'PostgreSQL'],
    x: 70,
    y: 65,
    connections: [5, 7],
    liveUrl: 'https://example.com',
    githubUrl: 'https://github.com/yourusername/project7'
  },
  {
    title: 'Music Streaming App',
    description: 'Spotify-like music player with playlists and recommendation engine.',
    icon: '🎵',
    technologies: ['React', 'Node.js', 'MongoDB', 'AWS'],
    x: 80,
    y: 55,
    connections: [6],
    liveUrl: 'https://example.com',
    githubUrl: 'https://github.com/yourusername/project8'
  }
])

const form = ref({
  name: '',
  email: '',
  message: ''
})

const handleSubmit = () => {
  alert('Message sent! (This is a demo)')
  form.value = {
    name: '',
    email: '',
    message: ''
  }
}
</script>

<style scoped>
@keyframes twinkle {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 1; }
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}

@keyframes float-delayed {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-15px); }
}

@keyframes spin-slow {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes spin-reverse {
  from { transform: rotate(360deg); }
  to { transform: rotate(0deg); }
}

@keyframes orbit {
  from { transform: rotate(0deg) translateX(200px) rotate(0deg); }
  to { transform: rotate(360deg) translateX(200px) rotate(-360deg); }
}

@keyframes orbit-reverse {
  from { transform: rotate(360deg) translateX(200px) rotate(-360deg); }
  to { transform: rotate(0deg) translateX(200px) rotate(0deg); }
}

@keyframes glow {
  0%, 100% {
    text-shadow: 
      0 0 10px rgba(59, 130, 246, 0.5),
      0 0 20px rgba(59, 130, 246, 0.3),
      0 0 30px rgba(59, 130, 246, 0.2);
  }
  50% {
    text-shadow: 
      0 0 20px rgba(59, 130, 246, 0.8),
      0 0 30px rgba(59, 130, 246, 0.6),
      0 0 40px rgba(59, 130, 246, 0.4),
      0 0 50px rgba(59, 130, 246, 0.2);
  }
}

.animate-twinkle {
  animation: twinkle 3s ease-in-out infinite;
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}

.animate-float-delayed {
  animation: float-delayed 4s ease-in-out infinite;
}

.animate-spin-slow {
  animation: spin-slow 20s linear infinite;
}

.animate-spin-reverse {
  animation: spin-reverse 25s linear infinite;
}

.animate-orbit {
  animation: orbit 10s linear infinite;
}

.animate-orbit-reverse {
  animation: orbit-reverse 12s linear infinite;
}

.glow-text {
  animation: glow 2s ease-in-out infinite;
}

.fade-scale-enter-active,
.fade-scale-leave-active {
  transition: all 0.3s ease;
}

.fade-scale-enter-from {
  opacity: 0;
  transform: translateY(-50%) scale(0.9);
}

.fade-scale-leave-to {
  opacity: 0;
  transform: translateY(-50%) scale(0.9);
}
</style>