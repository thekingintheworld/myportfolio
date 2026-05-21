<script setup>
import RevealOnScroll from "../components/RevealOnScroll.vue";
import pfnobg from "../assets/images/pfnobg.png";
import profile from "../assets/images/profile.png";
import app1Image from "../assets/images/app1.jpg";
import app2Image from "../assets/images/app2.png";
import ClothWebImage from "../assets/images/clothShopWeb.png";
import ClothMobileImage from "../assets/images/app1.jpg";
import BookImage from "../assets/images/bookShop.png";
import FoodImage from "../assets/images/footRes.png";
import NewsImage from "../assets/images/news.png";
import SystemImage from "../assets/images/sys.png";
const projects = [
  {
    title: "Electronic Shop Mobile App Full-Stack System",
    description:
      "A full-stack electronic shop system with a Flutter mobile app for customers and an admin dashboard for managing products, categories, orders, users, and sales reports. The app supports product browsing, cart management, order tracking, secure checkout, and Laravel REST API integration.",
    tech: ["Flutter", "Vue.js", "Laravel", "REST API", "JavaScript"],
    demoLink: "#",
    githubLink: "#",
    image: app1Image,
  },
  {
    title: "Clothing Shop Mobile App Full-Stack System",
    description:
      "A full-stack clothing shop system with a Flutter mobile app for customers and a Vue.js admin dashboard for managing products, categories, orders, users, and sales reports. The system uses Laravel REST API to connect the frontend apps with the database.",
    tech: ["Flutter", "Vue.js", "Laravel", "REST API", "JavaScript"],
    demoLink: "#",
    githubLink: "#",
    image: app2Image,
  },
  {
    title: "Food Order Restaurant (Frontend only)",
    description:
      "An interactive restaurant fronend website with dynamic menu, real-time order tracking, and responsive design.",
    tech: ["Next.Js", "Tailwind CSS"],
    demoLink: "#",
    githubLink: "#",
    image: FoodImage,
  },
  {
    title: "BookWeb (Frontend + Database)",
    description:
      "A website for book lovers to explore, review, and share their favorite reads using API from online book databases.",
    tech: ["HTML", "JavaScript", "Tailwind CSS", "API Integration"],
    demoLink: "#",
    githubLink: "#",
    image: BookImage,
  },

  {
    title: "Cloth Shop (Frontend only)",
    description:
      "A website for clothing shopping that build for using reusable UI sections, modern frontend tools, and responsive design ",
    tech: ["HTML", "CSS", "JavaScript"],
    demoLink: "#",
    githubLink: "#",
    image: ClothWebImage,
  },
  {
    title: "Vath News(Frontend + API)",
    description:
      "A news website that built for user to search and read news articles from various sources using API integration and responsive design.",
    tech: ["HTML", "JavaScript", "Tailwind CSS", "API Integration"],
    demoLink: "#",
    githubLink: "#",
    image: NewsImage,
  },
  {
    title: "System CRUD Operations",
    description:
      "Built by using data stucture and algorithm to perform CRUD operations on a system with efficient data management with LinkList ",
    tech: ["C++"],
    demoLink: "#",
    githubLink: "#",
    image: SystemImage,
  },
];
</script>

<template>
  <section id="project" class="bg-slate-900 py-20 px-5 md:px-6 font-sans">
    <div class="max-w-6xl mx-auto">
      <RevealOnScroll>
        <div class="text-center mb-16">
          <h2
            class="text-xl md:text-3xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500 mb-4"
          >
            Things I've Built
          </h2>
          <p class="text-slate-400 text-sm md:text-lg max-w-2xl mx-auto">
            A collection of my recent full stack projects, focusing on clean UI,
            state management, and responsive design.
          </p>
        </div>
      </RevealOnScroll>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <RevealOnScroll
          v-for="(project, index) in projects"
          :key="project.title"
          :delay="index * 120"
        >
          <div
            class="group h-full flex flex-col bg-slate-800/50 backdrop-blur-md rounded-2xl border border-slate-700 overflow-hidden hover:-translate-y-2 hover:shadow-[0_10px_30px_-10px_rgba(6,182,212,0.4)] hover:border-cyan-500/50 transition-all duration-300"
          >
            <div
              class="relative w-full h-48 sm:h-56 overflow-hidden bg-slate-800"
            >
              <img
                :src="project.image"
                :alt="project.title"
                class="w-full h-full object-cover transform group-hover:scale-110 transition-transform duration-500"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-slate-900 to-transparent opacity-60"
              ></div>
            </div>

            <div class="p-6 md:p-8 flex flex-col flex-grow">
              <h3
                class="text-2xl font-bold text-white mb-3 group-hover:text-cyan-400 transition-colors"
              >
                {{ project.title }}
              </h3>

              <p class="text-slate-400 text-sm leading-relaxed mb-6 flex-grow">
                {{ project.description }}
              </p>

              <div class="flex flex-wrap gap-2 mb-8">
                <span
                  v-for="tech in project.tech"
                  :key="tech"
                  class="bg-cyan-500/10 text-cyan-400 border border-cyan-500/20 text-xs px-3 py-1.5 rounded-full font-medium tracking-wide"
                >
                  {{ tech }}
                </span>
              </div>

              <div
                class="flex items-center gap-6 mt-auto border-t border-slate-700/50 pt-5"
              >
                <a
                  :href="project.demoLink"
                  target="_blank"
                  class="text-sm font-bold text-white hover:text-cyan-400 transition-colors flex items-center gap-1"
                >
                  Live Demo
                  <span
                    class="text-lg leading-none transition-transform group-hover:translate-x-1"
                    >→</span
                  >
                </a>

                <a
                  :href="project.githubLink"
                  target="_blank"
                  class="text-sm font-bold text-slate-400 hover:text-white transition-colors"
                >
                  Source Code
                </a>
              </div>
            </div>
          </div>
        </RevealOnScroll>
      </div>
    </div>
  </section>
</template>
