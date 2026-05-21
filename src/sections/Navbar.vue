<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const activeSection = ref("home");
const mobileMenuOpen = ref(false);

const navItems = [
  { label: "Home", id: "home" },
  { label: "About", id: "about" },
  { label: "Projects", id: "project" },
  { label: "Contact", id: "contact" },
];

let observer;

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
};

const closeMobileMenu = () => {
  mobileMenuOpen.value = false;
};

onMounted(() => {
  const sections = document.querySelectorAll("[data-section]");

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id;
        }
      });
    },
    {
      threshold: 0.45,
    },
  );

  sections.forEach((section) => observer.observe(section));
});

onBeforeUnmount(() => {
  if (observer) observer.disconnect();
});
</script>

<template>
  <header
    class="fixed top-0 left-0 w-full z-50 bg-blue-950/80 backdrop-blur border-b border-white/10"
  >
    <div
      class="max-w-6xl mx-auto px-5 md:px-6 py-4 flex items-center justify-between"
    >
      <!-- Logo / Name -->
      <a
        href="#home"
        class="text-white font-bold text-lg tracking-wide"
        @click="closeMobileMenu"
      >
        Portfolio
      </a>

      <!-- Desktop Navigation -->
      <nav class="hidden md:flex gap-8 lg:gap-12">
        <a
          v-for="item in navItems"
          :key="item.id"
          :href="`#${item.id}`"
          class="relative text-sm md:text-base font-medium text-white/80 hover:text-indigo-400 transition"
          :class="{ 'text-indigo-400': activeSection === item.id }"
        >
          {{ item.label }}

          <span
            class="absolute left-1/2 -translate-x-1/2 -bottom-2 h-[2px] bg-indigo-400 rounded-full transition-all duration-300"
            :class="activeSection === item.id ? 'w-6' : 'w-0'"
          ></span>
        </a>
      </nav>

      <!-- Mobile Hamburger Button -->
      <button
        @click="toggleMobileMenu"
        class="md:hidden flex flex-col justify-center items-center w-10 h-10 rounded-lg border border-white/10 bg-white/5 text-white"
        aria-label="Toggle menu"
      >
        <span
          class="block w-5 h-[2px] bg-white rounded transition-all duration-300"
          :class="mobileMenuOpen ? 'rotate-45 translate-y-[6px]' : ''"
        ></span>
        <span
          class="block w-5 h-[2px] bg-white rounded my-1 transition-all duration-300"
          :class="mobileMenuOpen ? 'opacity-0' : ''"
        ></span>
        <span
          class="block w-5 h-[2px] bg-white rounded transition-all duration-300"
          :class="mobileMenuOpen ? '-rotate-45 -translate-y-[6px]' : ''"
        ></span>
      </button>
    </div>

    <!-- Mobile Menu -->
    <transition
      enter-active-class="transition duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-3"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-3"
    >
      <div v-if="mobileMenuOpen" class="md:hidden px-5 pb-5">
        <div
          class="bg-blue-900/90 border border-white/10 rounded-2xl p-4 shadow-xl backdrop-blur-lg"
        >
          <nav class="flex flex-col gap-2">
            <a
              v-for="item in navItems"
              :key="item.id"
              :href="`#${item.id}`"
              @click="closeMobileMenu"
              class="px-4 py-3 rounded-xl text-sm font-medium transition"
              :class="
                activeSection === item.id
                  ? 'bg-indigo-500/15 text-indigo-400'
                  : 'text-white/80 hover:bg-white/5 hover:text-white'
              "
            >
              {{ item.label }}
            </a>
          </nav>
        </div>
      </div>
    </transition>
  </header>
</template>
