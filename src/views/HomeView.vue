<script setup>
import About from "@/sections/About.vue";
import Contact from "@/sections/Contact.vue";
import Footer from "@/sections/Footer.vue";
import Hero from "@/sections/Hero.vue";
import Navbar from "@/sections/Navbar.vue";
import Projects from "@/sections/Projects.vue";
</script>

<template>
  <Navbar />
  <Hero id="home" data-section />
  <About id="about" data-section />
  <Projects id="project" data-section />
  <Contact id="contact" data-section />
  <Footer />
</template>
