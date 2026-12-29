<template>
  <div class="fixed right-6 top-6 md:right-10 md:top-10 z-50">
    <button
      ref="toggleBtn"
      type="button"
      @click="changeTheme"
      :aria-label="colorMode.value === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'"
      class="w-6 h-6 rounded-full bg-[var(--fg)] transition-transform duration-150 hover:scale-110 active:scale-95"
    />
  </div>

  <div class="max-w-[1440px] mx-auto px-6 md:px-10">
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<script setup>
const colorMode = useColorMode();
const toggleBtn = ref(null);
let activeTransition = null;

useHead({
  meta: [
    { name: "theme-color", content: "#101010" },
    { name: "msapplication-TileColor", content: "#101010" },
    { name: "apple-mobile-web-app-capable", content: "yes" },
    { name: "apple-mobile-web-app-status-bar-style", content: "black" },
  ],
  link: [
    { rel: "manifest", href: "/manifest.json" },
    { rel: "apple-touch-icon", href: "/favicon.ico" },
  ],
});

function applyThemeClass(next) {
  const root = document.documentElement;
  root.classList.remove("dark-mode", "light-mode");
  root.classList.add(`${next}-mode`);
  colorMode.preference = next;
}

async function changeTheme(event) {
  const root = document.documentElement;
  const isDark = root.classList.contains("dark-mode") || colorMode.value === "dark";
  const next = isDark ? "light" : "dark";
  const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  if (!document.startViewTransition || reducedMotion) {
    applyThemeClass(next);
    return;
  }

  const rect = (toggleBtn.value || event.currentTarget).getBoundingClientRect();
  const x = rect.left + rect.width / 2;
  const y = rect.top + rect.height / 2;
  const endRadius = Math.hypot(
    Math.max(x, window.innerWidth - x),
    Math.max(y, window.innerHeight - y)
  );

  root.style.setProperty("--vt-x", `${x}px`);
  root.style.setProperty("--vt-y", `${y}px`);
  root.style.setProperty("--vt-r", `${endRadius}px`);

  const dirClass = next === "dark" ? "theme-to-dark" : "theme-to-light";
  root.classList.remove("theme-to-dark", "theme-to-light");
  root.classList.add("theme-transitioning", dirClass);

  const transition = document.startViewTransition(() => {
    applyThemeClass(next);
  });
  activeTransition = transition;

  try {
    await transition.finished;
  } catch {
    // Skipped by a rapid subsequent click
  } finally {
    if (activeTransition === transition) {
      root.classList.remove("theme-transitioning", dirClass);
      activeTransition = null;
    }
  }
}
</script>

<style>
.page-enter-active,
.page-leave-active {
  transition: opacity 220ms ease, filter 220ms ease;
}
.page-enter-from,
.page-leave-to {
  opacity: 0;
  filter: blur(0.4rem);
}
</style>
