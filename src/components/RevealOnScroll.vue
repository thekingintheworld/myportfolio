<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const el = ref(null);
const visible = ref(false);

let observer;

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        visible.value = entry.isIntersecting;
      });
    },
    {
      threshold: 0.2,
    },
  );

  if (el.value) observer.observe(el.value);
});

onBeforeUnmount(() => {
  if (observer && el.value) observer.unobserve(el.value);
});
</script>

<template>
  <div
    ref="el"
    :class="
      visible
        ? 'opacity-100 translate-y-0 blur-0'
        : 'opacity-0 translate-y-10 blur-sm'
    "
    class="transition-all duration-1000 ease-out"
  >
    <slot />
  </div>
</template>
