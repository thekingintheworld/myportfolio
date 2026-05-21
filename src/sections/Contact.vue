<template>
  <section
    id="contact"
    class="min-h-screen relative bg-slate-900 py-12 md:py-24 overflow-hidden font-sans flex items-center"
  >
    <div
      class="absolute top-[-10%] right-[-5%] w-64 h-64 md:w-96 md:h-96 bg-cyan-600 rounded-full mix-blend-multiply filter blur-[90px] md:blur-[128px] opacity-40 animate-pulse"
    ></div>
    <div
      class="absolute bottom-[-10%] left-[-5%] w-64 h-64 md:w-96 md:h-96 bg-blue-600 rounded-full mix-blend-multiply filter blur-[90px] md:blur-[128px] opacity-40 animate-pulse"
      style="animation-delay: 2s"
    ></div>

    <div class="max-w-6xl mx-auto px-5 md:px-6 relative z-10 w-full">
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
        <div class="text-center lg:text-left">
          <h2
            class="text-xl md:text-២xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500 mb-4 md:mb-6 tracking-tight"
          >
            Let's build something together.
          </h2>

          <p
            class="text-slate-400 text-base md:text-មដ leading-relaxed mb-8 md:mb-12 max-w-lg mx-auto lg:mx-0"
          >
            I'm currently looking for new opportunities and exciting projects.
            Whether you have a question, a freelance inquiry, or just want to
            say hi, I'll try my best to get back to you!
          </p>

          <div
            class="space-y-6 md:space-y-8 flex flex-col items-center lg:items-start"
          >
            <div class="group">
              <p
                class="text-sm font-bold text-cyan-500 uppercase tracking-widest mb-1"
              >
                Email
              </p>
              <a
                href="mailto:souensereyvath@gmail.com"
                class="text-sm md:text-sm font-semibold text-white group-hover:text-cyan-400 transition-colors duration-300"
              >
                souensereyvath@gmail.com
              </a>
            </div>

            <div class="group">
              <p
                class="text-sm font-bold text-cyan-500 uppercase tracking-widest mb-1"
              >
                Location
              </p>
              <p class="text-sm md:text-sm font-semibold text-white">
                Toul Kork , Phnom Penh , Cambodia
              </p>
            </div>

            <div class="group">
              <p
                class="text-sm font-bold text-cyan-500 uppercase tracking-widest mb-1"
              >
                Social
              </p>
              <div
                class="flex gap-4 text-lg md:text-2xl font-semibold text-white"
              >
                <a
                  href="#"
                  class="hover:text-cyan-400 transition-colors duration-300"
                  >GitHub</a
                >
                <span class="text-slate-700">/</span>
                <a
                  href="#"
                  class="hover:text-cyan-400 transition-colors duration-300"
                  >LinkedIn</a
                >
              </div>
            </div>
          </div>
        </div>

        <div class="relative w-full max-w-lg mx-auto lg:mx-0">
          <div
            class="bg-slate-800/50 backdrop-blur-xl border border-slate-700/50 p-6 md:p-10 rounded-2xl md:rounded-3xl shadow-[0_10px_40px_-10px_rgba(0,0,0,0.5)]"
          >
            <form
              class="flex flex-col gap-5 md:gap-6"
              @submit.prevent="handleSubmit"
            >
              <div class="flex flex-col gap-2">
                <label
                  for="name"
                  class="text-sm font-semibold text-slate-300 ml-1"
                  >Your Name</label
                >
                <input
                  id="name"
                  type="text"
                  placeholder="King Async"
                  class="bg-slate-900/50 border border-slate-700 text-white rounded-xl px-5 py-3.5 outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500 transition-all placeholder:text-slate-600"
                  required
                />
              </div>

              <div class="flex flex-col gap-2">
                <label
                  for="email"
                  class="text-sm font-semibold text-slate-300 ml-1"
                  >Your Email</label
                >
                <input
                  id="email"
                  type="email"
                  placeholder="async@example.com"
                  class="bg-slate-900/50 border border-slate-700 text-white rounded-xl px-5 py-3.5 outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500 transition-all placeholder:text-slate-600"
                  required
                />
              </div>

              <div class="flex flex-col gap-2">
                <label
                  for="message"
                  class="text-sm font-semibold text-slate-300 ml-1"
                  >Your Message</label
                >
                <textarea
                  id="message"
                  placeholder="Text me via this ...."
                  rows="5"
                  class="bg-slate-900/50 border border-slate-700 text-white rounded-xl px-5 py-3.5 outline-none focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500 transition-all resize-none placeholder:text-slate-600"
                  required
                ></textarea>
              </div>

              <button
                type="submit"
                class="mt-2 w-full bg-gradient-to-r from-cyan-600 to-blue-600 text-white font-bold text-lg px-4 py-3 md:px-6 md:py-4 rounded-xl hover:from-cyan-500 hover:to-blue-500 hover:shadow-[0_0_20px_rgba(6,182,212,0.4)] transition-all duration-300 active:scale-[0.98]"
              >
                Send Message
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// Adding a simple submit handler so you can connect this to an API later (like EmailJS or Formspree)
const handleSubmit = () => {
  console.log("Form submitted!");
  // Add your form submission logic here
  alert("Thanks for reaching out! I'll get back to you soon.");
};
</script>
