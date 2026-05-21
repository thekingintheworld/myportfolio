<template>
  <section
    id="about"
    class="min-h-screen relative bg-slate-900 py-12 md:py-24 overflow-hidden font-sans"
  >
    <!-- background glow -->
    <div
      class="absolute top-[-10%] left-[-10%] w-64 h-64 md:w-96 md:h-96 bg-cyan-600 rounded-full mix-blend-multiply filter blur-[90px] md:blur-[128px] opacity-50 animate-pulse"
    ></div>
    <div
      class="absolute bottom-[-10%] right-[-10%] w-64 h-64 md:w-96 md:h-96 bg-blue-600 rounded-full mix-blend-multiply filter blur-[90px] md:blur-[128px] opacity-50 animate-pulse"
      style="animation-delay: 2s"
    ></div>

    <div class="max-w-6xl mx-auto px-5 md:px-6 relative z-10">
      <!-- title -->
      <div class="text-center mb-10 md:mb-16">
        <h2
          class="text-3xl font-serif md:text-4xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500 mb-3 md:mb-4"
        >
          About Me
        </h2>
        <p class="text-white font-serif text-sm md:text-lg max-w-2xl mx-auto">
          Information and Communication Engineering student passionate about
          building practical, user-friendly web and mobile applications.
        </p>
      </div>

      <!-- profile -->
      <div
        class="flex flex-col lg:flex-row gap-8 lg:gap-12 items-center mb-16 md:mb-20"
      >
        <div
          class="relative w-40 h-40 sm:w-48 sm:h-48 lg:w-64 lg:h-64 shrink-0 animate-float"
        >
          <div
            class="absolute inset-0 bg-gradient-to-tr from-cyan-400 to-blue-500 rounded-full blur-md md:blur-lg opacity-60"
          ></div>
          <img
            src="../assets/images/pfnobg.png"
            alt="Soeun Sereyvath"
            class="relative w-full h-full object-cover rounded-full shadow-xl md:shadow-2xl running_color"
          />
        </div>

        <div class="max-w-2xl text-center lg:text-left">
          <h3 class="text-2xl md:text-3xl font-bold text-white mb-3 md:mb-4">
            Hi, I'm Sereyvath
          </h3>

          <p class="text-cyan-400 text-sm md:text-base font-semibold mb-2">
            Junior Full-Stack & Mobile Developer | Vue.js • Laravel • Flutter
          </p>

          <p
            class="text-slate-300 text-sm md:text-base lg:text-md leading-relaxed mb-3 md:mb-4"
          >
            I am a motivated junior developer who enjoys building complete
            applications from frontend interfaces to backend systems. I have
            hands-on experience creating responsive web applications with
            Vue.js, Tailwind CSS, and JavaScript, as well as developing backend
            APIs using Laravel.
          </p>

          <p
            class="text-slate-300 text-sm md:text-base lg:text-md leading-relaxed mb-3 md:mb-4"
          >
            I also work with Flutter for mobile application development, which
            helps me build clean and user-friendly mobile interfaces. Through
            academic and personal projects, I have practiced API integration,
            authentication, database handling, admin dashboards, and application
            structure.
          </p>

          <p
            class="text-slate-300 text-sm md:text-base lg:text-md leading-relaxed"
          >
            My goal is to keep improving my technical skills, gain real-world
            internship experience, and grow into a professional software
            developer who can build useful and reliable digital solutions.
          </p>
        </div>
      </div>

      <!-- tabs -->
      <div class="flex flex-wrap justify-center gap-3 md:gap-4 mb-10 md:mb-12">
        <button
          @click="activeTab = 'skills'"
          :class="[
            'px-4 py-2 md:px-6 md:py-3 text-sm md:text-base rounded-full font-bold transition-all duration-300',
            activeTab === 'skills'
              ? 'bg-cyan-500 text-white shadow-[0_0_15px_rgba(6,182,212,0.5)]'
              : 'bg-slate-800 text-slate-400 hover:bg-slate-700',
          ]"
        >
          My Skills
        </button>

        <button
          @click="activeTab = 'journey'"
          :class="[
            'px-4 py-2 md:px-6 md:py-3 text-sm md:text-base rounded-full font-bold transition-all duration-300',
            activeTab === 'journey'
              ? 'bg-cyan-500 text-white shadow-[0_0_15px_rgba(6,182,212,0.5)]'
              : 'bg-slate-800 text-slate-400 hover:bg-slate-700',
          ]"
        >
          My Journey
        </button>
      </div>

      <!-- content -->
      <div class="min-h-[580px] md:min-h-[420px]">
        <Transition name="fade-slide" mode="out-in">
          <!-- skills -->
          <div
            v-if="activeTab === 'skills'"
            class="max-w-5xl mx-auto grid grid-cols-2 md:grid-cols-2 lg:grid-cols-3 gap-3 md:gap-5"
          >
            <div
              v-for="(skill, index) in skillsData"
              :key="index"
              class="skill-card"
            >
              <div class="skill-inner">
                <h4
                  class="text-sm md:text-lg font-bold text-white mb-1 md:mb-2"
                >
                  {{ skill.name }}
                </h4>

                <p
                  class="text-[11px] md:text-sm text-slate-400 leading-5 md:leading-6"
                >
                  {{ skill.description }}
                </p>
              </div>
            </div>
          </div>

          <!-- journey -->
          <div
            v-else-if="activeTab === 'journey'"
            class="max-w-3xl mx-auto space-y-6 md:space-y-8"
          >
            <div
              v-for="(step, index) in journeyData"
              :key="index"
              class="relative pl-6 md:pl-8 border-l-2 border-cyan-500/30 hover:border-cyan-400 transition-colors"
            >
              <div
                class="absolute w-3 h-3 md:w-4 md:h-4 bg-cyan-500 rounded-full -left-[7px] md:-left-[9px] top-1.5 md:top-1 shadow-[0_0_10px_rgba(6,182,212,0.8)] animate-pulse"
              ></div>

              <h4 class="text-lg md:text-2xl font-bold text-white">
                {{ step.title }}
              </h4>
              <p class="text-cyan-400 text-sm md:text-base font-semibold mb-2">
                {{ step.subtitle }}
              </p>
              <p
                class="text-slate-300 text-sm md:text-base bg-slate-800/50 backdrop-blur-sm p-4 rounded-xl border border-slate-700 leading-relaxed"
              >
                {{ step.description }}
              </p>
            </div>
          </div>
        </Transition>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

const activeTab = ref("skills");

const skillsData = [
  {
    name: "Frontend Development",
    description:
      "Building responsive and user-friendly web interfaces using HTML, CSS, JavaScript, Vue.js, and Tailwind CSS.",
  },
  {
    name: "Mobile App Development",
    description:
      "Creating cross-platform mobile applications using Flutter with a focus on clean UI, navigation, and smooth user experience.",
  },
  {
    name: "Backend Development",
    description:
      "Developing backend systems and RESTful APIs using Laravel, including routing, authentication, and application logic.",
  },
  {
    name: "Full-Stack Integration",
    description:
      "Connecting frontend, backend, APIs, and databases to build complete and functional application systems.",
  },
  {
    name: "Database & Data Handling",
    description:
      "Working with MySQL, designing database structures, managing records, and handling application data efficiently.",
  },
  {
    name: "Component-Based Design",
    description:
      "Creating reusable components in Vue.js and Flutter to improve code structure, scalability, and maintainability.",
  },
  {
    name: "Project Development",
    description:
      "Practicing real-world development through academic and personal projects, including web apps, mobile apps, and admin dashboards.",
  },
  {
    name: "Problem Solving",
    description:
      "Breaking down problems into clear steps and building structured solutions through coding and system design.",
  },
];

const journeyData = [
  {
    title: "The Beginning",
    subtitle: "Programming Fundamentals",
    description:
      "My journey started at the Institute of Technology of Cambodia, where I built a foundation in programming, logic, and problem-solving through languages such as C, C++, and Java.",
  },
  {
    title: "Learning Web Development",
    subtitle: "HTML, CSS & JavaScript",
    description:
      "I started learning web development by building basic web pages with HTML, CSS, and JavaScript. This helped me understand how websites are structured and how users interact with interfaces.",
  },
  {
    title: "Modern Frontend Development",
    subtitle: "Vue.js & Tailwind CSS",
    description:
      "After learning the basics, I improved my frontend skills with Vue.js and Tailwind CSS. I practiced building responsive layouts, reusable components, dynamic pages, and clean user interfaces.",
  },
  {
    title: "Expanding to Mobile",
    subtitle: "Flutter Development",
    description:
      "I expanded my skills into mobile development using Flutter. I practiced building mobile screens, navigation flows, data handling, and user-friendly mobile application interfaces.",
  },
  {
    title: "Backend & Full-Stack Development",
    subtitle: "Laravel, APIs & Databases",
    description:
      "I continued learning backend development with Laravel and MySQL. I practiced building RESTful APIs, handling authentication, managing databases, and connecting frontend applications with backend systems.",
  },
  {
    title: "Project Practice",
    subtitle: "Academic & Personal Projects",
    description:
      "Through academic and personal projects, I gained hands-on experience building web applications, mobile applications, admin dashboards, and database-driven systems. These projects helped me understand real application workflow.",
  },
  {
    title: "Where I Am Now",
    subtitle: "Growing as a Junior Developer",
    description:
      "I am currently improving as a junior full-stack and mobile developer. I am seeking an internship opportunity where I can contribute to real-world software projects, learn from experienced developers, and continue growing professionally.",
  },
];
</script>

<style scoped>
@keyframes float {
  0% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
  100% {
    transform: translateY(0px);
  }
}

.animate-float {
  animation: float 4s ease-in-out infinite;
}

.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.4s ease;
}

.fade-slide-enter-from,
.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(15px);
}

/* skill card */
.skill-card {
  position: relative;
  border-radius: 14px;
  padding: 1.5px;
  overflow: hidden;
}

/* this is the real running border */
.skill-card::before {
  content: "";
  position: absolute;
  inset: -120%;
  background: conic-gradient(
    from 0deg,
    transparent 0deg,
    transparent 220deg,
    #01c1fc 260deg,
    #3b82f6 300deg,
    #d306ee 340deg,
    transparent 360deg
  );
  animation: spinBorder 3s linear infinite;
}

/* inner content */
.skill-inner {
  position: relative;
  z-index: 1;
  height: 100%;
  background: rgba(30, 41, 59, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 13px;
  padding: 12px;
}

@media (min-width: 768px) {
  .skill-inner {
    padding: 20px;
  }
}

@keyframes spinBorder {
  0% {
    transform: rotate(0deg);
  }

  100% {
    transform: rotate(360deg);
  }
}
@keyframes spinBorderReverse {
  0% {
    transform: rotate(360deg);
  }

  100% {
    transform: rotate(0deg);
  }
}
</style>
