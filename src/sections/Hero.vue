<script setup>
import RevealOnScroll from "../components/RevealOnScroll.vue";
import { ref, onMounted, onBeforeUnmount } from "vue";

const roles = [
  "Junior Full-Stack Developer",
  "Vue.js Developer",
  "Flutter App Developer",
  "Laravel API Learner",
];

const currentRole = ref("");
let roleIndex = 0;
let charIndex = 0;
let isDeleting = false;
let interval = null;

onMounted(() => {
  interval = setInterval(() => {
    const fullText = roles[roleIndex];

    if (!isDeleting) {
      currentRole.value = fullText.substring(0, charIndex + 1);
      charIndex++;

      if (charIndex === fullText.length) {
        isDeleting = true;
      }
    } else {
      currentRole.value = fullText.substring(0, charIndex - 1);
      charIndex--;

      if (charIndex === 0) {
        isDeleting = false;
        roleIndex = (roleIndex + 1) % roles.length;
      }
    }
  }, 120);
});

onBeforeUnmount(() => {
  clearInterval(interval);
});
</script>

<template>
  <section
    id="home"
    class="relative min-h-screen bg-[#012A4A] overflow-hidden flex items-end justify-center px-6"
  >
    <!-- bg color -->
    <div
      class="absolute inset-0 bg-gradient-to-b from-[#012A4A] via-[#013a63] to-[#012A4A]"
    ></div>

    <!-- your image as background focus -->
    <div class="absolute inset-0 flex items-center justify-center">
      <img
        src="../assets/images/pfnobg.png"
        alt="Soeun Sereyvath"
        class="w-[280px] md:w-[430px] lg:w-[520px] object-contain opacity-30 md:opacity-40"
      />
    </div>

    <!-- dark overlay -->
    <div class="absolute inset-0 bg-black/20"></div>

    <!-- content -->
    <RevealOnScroll>
      <div class="relative z-10 text-center text-white max-w-3xl">
        <h1
          class="text-2xl md:text-3xl lg:text-5xl font-extrabold leading-tight"
        >
          SOEUN
          <span class="text-2xl md:text-3xl lg:text-5xl text-cyan-400">
            SEREYVATH</span
          >
        </h1>

        <p class="mt-4 text-lg md:text-2xl text-cyan-300 font-semibold h-10">
          {{ currentRole }}<span class="animate-pulse">|</span>
        </p>

        <p
          class="mt-6 text-slate-200 text-base md:text-lg leading-8 max-w-2xl mx-auto"
        >
          I build clean, responsive, and user-friendly web and mobile
          applications using Vue.js, Tailwind CSS, Flutter, Laravel, and
          JavaScript.
        </p>

        <div class="mt-8 flex justify-center gap-4 flex-wrap mb-5">
          <a
            href="#about"
            class="px-6 py-3 rounded-full bg-cyan-400 text-[#012A4A] font-semibold hover:scale-105 transition"
          >
            View My Profile
          </a>

          <a
            href="#contact"
            class="px-6 py-3 rounded-full border border-cyan-400 text-cyan-300 hover:bg-cyan-400 hover:text-[#012A4A] transition"
          >
            Contact Me
          </a>
        </div>
      </div>
    </RevealOnScroll>
  </section>
</template>
