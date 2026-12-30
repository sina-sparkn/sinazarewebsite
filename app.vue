<template>
  <div class="fixed right-6 top-6 md:right-10 md:top-10 z-50">
    <button
      ref="toggleBtn"
      type="button"
      @click="changeTheme"
      :aria-label="colorMode.value === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'"
      class="theme-toggle relative block w-6 h-6 rounded-full transition-transform duration-150 hover:scale-110 active:scale-95"
    >
      <span class="theme-toggle-core" aria-hidden="true" />
    </button>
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

  if (activeTransition) {
    activeTransition.skipTransition();
    activeTransition = null;
  }

  const rect = (toggleBtn.value || event.currentTarget).getBoundingClientRect();
  const x = rect.left + rect.width / 2;
  const y = rect.top + rect.height / 2;
  const vw = Math.max(window.innerWidth, document.documentElement.clientWidth);
  const vh = Math.max(window.innerHeight, document.documentElement.clientHeight);
  const endRadius = Math.hypot(Math.max(x, vw - x), Math.max(y, vh - y));

  // Solid core ends at 84% of the radial gradient mask, so scale past the farthest corner
  const endDiameter = Math.ceil((endRadius / 0.84) * 2);

  root.classList.add("theme-transitioning");

  const transition = document.startViewTransition(() => {
    applyThemeClass(next);
  });
  activeTransition = transition;

  transition.ready
    .then(() => {
      if (activeTransition !== transition) return;
      document.documentElement.animate(
        {
          maskSize: ["0px 0px", `${endDiameter}px ${endDiameter}px`],
          maskPosition: [
            `${x}px ${y}px`,
            `${x - endDiameter / 2}px ${y - endDiameter / 2}px`,
          ],
        },
        {
          duration: 550,
          easing: "cubic-bezier(0.4, 0, 0.2, 1)",
          fill: "forwards",
          pseudoElement: "::view-transition-new(root)",
        }
      );
    })
    .catch(() => {
      // Skipped by a rapid subsequent click
    });

  try {
    await transition.finished;
  } catch {
    // Skipped by a rapid subsequent click
  } finally {
    if (activeTransition === transition) {
      root.classList.remove("theme-transitioning");
      activeTransition = null;
    }
  }
}
</script>

<style>
.theme-toggle-core {
  position: absolute;
  inset: 0;
  border-radius: 9999px;
  pointer-events: none;
  background-color: var(--fg);
  will-change: transform;
  animation: theme-breathe-core 3.8s cubic-bezier(0.37, 0, 0.63, 1) infinite;
}

@keyframes theme-breathe-core {
  0%, 100% {
    transform: scale(0.9);
  }
  50% {
    transform: scale(1.06);
  }
}

@media (prefers-reduced-motion: reduce) {
  .theme-toggle-core {
    animation: none;
  }
}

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
