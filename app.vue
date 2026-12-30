<template>
  <div class="fixed right-6 top-6 md:right-10 md:top-10 z-50 mix-blend-difference">
    <svg
      class="hold-ring pointer-events-none absolute -inset-2 w-10 h-10 text-white"
      :class="isHolding ? 'is-holding' : ''"
      viewBox="0 0 40 40"
      aria-hidden="true"
    >
      <circle
        cx="20"
        cy="20"
        r="17"
        fill="none"
        stroke="currentColor"
        stroke-opacity="0.22"
        stroke-width="2"
      />
      <circle
        class="hold-ring-progress"
        cx="20"
        cy="20"
        r="17"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        transform="rotate(-90 20 20)"
      />
    </svg>
    <button
      ref="toggleBtn"
      type="button"
      @pointerdown="onPointerDown"
      @pointerup="onPointerUp"
      @pointercancel="cancelHold"
      @pointerleave="cancelHold"
      @click="onClick"
      @contextmenu.prevent
      aria-label="Toggle color theme (hold 1s for random color theme)"
      class="theme-toggle relative block w-6 h-6 rounded-full text-white touch-none select-none transition-transform duration-150 hover:scale-110 active:scale-95"
      :class="isHolding ? '!scale-75' : ''"
    >
      <span class="theme-toggle-core" aria-hidden="true" />
    </button>
  </div>

  <Transition name="hold-hint">
    <span
      v-if="showHoldHint"
      aria-hidden="true"
      class="pointer-events-none fixed right-6 top-14 md:right-[4.75rem] md:top-10 md:h-6 z-40 flex items-center gap-1 whitespace-nowrap text-sm font-normal tracking-normal text-[var(--muted)]"
    >
      <span class="hold-hint-text">hold me :)</span>
      <svg
        class="w-6 h-6 -mt-2 md:mt-0 shrink-0 hold-hint-arrow"
        viewBox="0 0 28 28"
        fill="none"
        stroke="currentColor"
        stroke-width="1.4"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path class="md:hidden" d="M6 20 C 16 20, 20 13, 18 4" />
        <path class="md:hidden" d="M13.5 9 L 18 3.5 L 22.5 8.5" />
        <path class="hidden md:block" d="M4 18 C 10 12, 18 12, 24 14" />
        <path class="hidden md:block" d="M19.5 9.5 L 24.5 14 L 18.5 17.5" />
      </svg>
    </span>
  </Transition>

  <div class="max-w-[1440px] mx-auto px-6 md:px-10">
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<script setup>
const colorMode = useColorMode();
const toggleBtn = ref(null);
const isHolding = ref(false);
const showHoldHint = ref(false);

let activeTransition = null;
let holdTimer = 0;
let holdShowTimer = 0;
let holdHintTimer = 0;
let hasHeld = false;
let holdTriggered = false;

const CUSTOM_THEME_KEY = "custom-theme";
const LAST_HUE_KEY = "last-custom-hue";
const HOLD_SHOW_DELAY_MS = 160;
const HOLD_DELAY_MS = 1000;
const HOLD_HINT_DELAY_MS = 5000;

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
  script: [
    {
      key: "custom-theme-init",
      tagPosition: "head",
      innerHTML: `try{var t=JSON.parse(localStorage.getItem("${CUSTOM_THEME_KEY}")||"null");if(t&&t.bg&&t.fg){var r=document.documentElement;r.style.setProperty("--bg",t.bg);r.style.setProperty("--fg",t.fg);r.style.setProperty("--muted",t.muted);r.style.setProperty("--rule",t.rule);r.style.setProperty("--hover-bg",t.hoverBg);r.style.colorScheme=t.scheme||"dark";r.classList.add("custom-theme");}}catch(e){}`,
    },
  ],
});

onMounted(() => {
  try {
    if (
      localStorage.getItem(CUSTOM_THEME_KEY) ||
      document.documentElement.classList.contains("custom-theme")
    ) {
      hasHeld = true;
      return;
    }
  } catch {}

  holdHintTimer = window.setTimeout(() => {
    if (!hasHeld) showHoldHint.value = true;
  }, HOLD_HINT_DELAY_MS);
});

onBeforeUnmount(() => {
  clearTimeout(holdTimer);
  clearTimeout(holdShowTimer);
  clearTimeout(holdHintTimer);
});

function hueDistance(a, b) {
  const d = Math.abs(a - b) % 360;
  return d > 180 ? 360 - d : d;
}

function generateRandomTheme() {
  let lastHue = null;
  try {
    const raw = localStorage.getItem(LAST_HUE_KEY);
    if (raw !== null) lastHue = Number(raw);
  } catch {}

  let h = Math.floor(Math.random() * 360);
  if (Number.isFinite(lastHue)) {
    for (let i = 0; i < 20 && hueDistance(h, lastHue) < 48; i++) {
      h = Math.floor(Math.random() * 360);
    }
    if (hueDistance(h, lastHue) < 48) {
      h = (lastHue + 90 + Math.floor(Math.random() * 180)) % 360;
    }
  }

  const shifts = [0, 26, -26, 150, 180, 210];
  const shift = shifts[Math.floor(Math.random() * shifts.length)];
  const fgH = (h + shift + 360) % 360;
  const isDarkPalette = Math.random() < 0.5;

  const theme = isDarkPalette
    ? {
        bg: `hsl(${h}, ${32 + Math.floor(Math.random() * 26)}%, ${8 + Math.floor(Math.random() * 6)}%)`,
        fg: `hsl(${fgH}, ${40 + Math.floor(Math.random() * 38)}%, ${89 + Math.floor(Math.random() * 6)}%)`,
        muted: `hsl(${fgH}, ${18 + Math.floor(Math.random() * 18)}%, ${60 + Math.floor(Math.random() * 10)}%)`,
        rule: `hsla(${fgH}, 30%, 78%, 0.16)`,
        hoverBg: `hsla(${fgH}, 40%, 80%, 0.08)`,
        scheme: "dark",
        hue: h,
      }
    : {
        bg: `hsl(${h}, ${38 + Math.floor(Math.random() * 36)}%, ${88 + Math.floor(Math.random() * 7)}%)`,
        fg: `hsl(${fgH}, ${48 + Math.floor(Math.random() * 32)}%, ${12 + Math.floor(Math.random() * 9)}%)`,
        muted: `hsl(${fgH}, ${24 + Math.floor(Math.random() * 18)}%, ${34 + Math.floor(Math.random() * 10)}%)`,
        rule: `hsla(${fgH}, 30%, 20%, 0.15)`,
        hoverBg: `hsla(${fgH}, 35%, 20%, 0.06)`,
        scheme: "light",
        hue: h,
      };

  try {
    localStorage.setItem(LAST_HUE_KEY, String(h));
  } catch {}

  return theme;
}

function applyCustomTheme(theme) {
  const root = document.documentElement;
  root.style.setProperty("--bg", theme.bg);
  root.style.setProperty("--fg", theme.fg);
  root.style.setProperty("--muted", theme.muted);
  root.style.setProperty("--rule", theme.rule);
  root.style.setProperty("--hover-bg", theme.hoverBg);
  root.style.colorScheme = theme.scheme;
  root.classList.add("custom-theme");
  try {
    localStorage.setItem(CUSTOM_THEME_KEY, JSON.stringify(theme));
  } catch {}
}

function clearCustomTheme() {
  const root = document.documentElement;
  root.style.removeProperty("--bg");
  root.style.removeProperty("--fg");
  root.style.removeProperty("--muted");
  root.style.removeProperty("--rule");
  root.style.removeProperty("--hover-bg");
  root.style.removeProperty("color-scheme");
  root.classList.remove("custom-theme");
  try {
    localStorage.removeItem(CUSTOM_THEME_KEY);
  } catch {}
}

function buildSplatterMaskDataUri() {
  const cx = 500;
  const cy = 500;
  const points = 26;
  const verts = [];

  for (let i = 0; i < points; i++) {
    const angle = (i / points) * Math.PI * 2 + (Math.random() - 0.5) * 0.12;
    // Deep valleys (~240-275) + bold splash fingers (~360-455); coreFraction=0.47 guarantees full corner fill
    const isFinger = i % 2 === 0;
    const r = isFinger ? 355 + Math.random() * 100 : 240 + Math.random() * 35;
    verts.push({
      x: cx + Math.cos(angle) * r,
      y: cy + Math.sin(angle) * r,
    });
  }

  let d = "";
  for (let i = 0; i < points; i++) {
    const p0 = verts[i];
    const p1 = verts[(i + 1) % points];
    const mx = ((p0.x + p1.x) / 2).toFixed(1);
    const my = ((p0.y + p1.y) / 2).toFixed(1);
    if (i === 0) {
      const prev = verts[points - 1];
      d += `M ${((prev.x + p0.x) / 2).toFixed(1)} ${((prev.y + p0.y) / 2).toFixed(1)}`;
    }
    d += ` Q ${p0.x.toFixed(1)} ${p0.y.toFixed(1)} ${mx} ${my}`;
  }
  d += " Z";

  // Flying paint droplets and radial teardrop splashes ahead of the main blob
  const dropCount = 16 + Math.floor(Math.random() * 8);
  let drops = "";
  for (let i = 0; i < dropCount; i++) {
    const angle = (i / dropCount) * Math.PI * 2 + (Math.random() - 0.5) * 0.35;
    const dist = 365 + Math.random() * 115;
    const dx = (cx + Math.cos(angle) * dist).toFixed(1);
    const dy = (cy + Math.sin(angle) * dist).toFixed(1);
    const isStreak = Math.random() < 0.55;
    const rx = (isStreak ? 18 + Math.random() * 24 : 9 + Math.random() * 16).toFixed(1);
    const ry = (isStreak ? 7 + Math.random() * 10 : 9 + Math.random() * 14).toFixed(1);
    const rot = ((angle * 180) / Math.PI).toFixed(1);
    drops += `<ellipse cx="${dx}" cy="${dy}" rx="${rx}" ry="${ry}" transform="rotate(${rot} ${dx} ${dy})" fill="#000"/>`;
  }

  const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 1000"><path d="${d}" fill="#000"/>${drops}</svg>`;
  return `url("data:image/svg+xml,${encodeURIComponent(svg)}")`;
}

function applyThemeClass(next) {
  const root = document.documentElement;
  root.classList.remove("dark-mode", "light-mode");
  root.classList.add(`${next}-mode`);
  colorMode.preference = next;
}

async function runThemeTransition(mutateDom, options = {}) {
  const root = document.documentElement;
  const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  const { splatter = false, event = null } = options;

  if (!document.startViewTransition || reducedMotion) {
    mutateDom();
    return;
  }

  if (activeTransition) {
    activeTransition.skipTransition();
    activeTransition = null;
  }

  const btn = toggleBtn.value || event?.currentTarget;
  const rect = btn.getBoundingClientRect();
  const x = rect.left + rect.width / 2;
  const y = rect.top + rect.height / 2;
  const vw = Math.max(window.innerWidth, document.documentElement.clientWidth);
  const vh = Math.max(window.innerHeight, document.documentElement.clientHeight);
  const endRadius = Math.hypot(Math.max(x, vw - x), Math.max(y, vh - y));

  // Core covers ~84% for feathered circle, ~47% (valley >= 240/500) for dramatic splatter
  const coreFraction = splatter ? 0.47 : 0.84;
  const endDiameter = Math.ceil((endRadius / coreFraction) * 2);

  if (splatter) {
    root.style.setProperty("--vt-splatter-mask", buildSplatterMaskDataUri());
    root.classList.add("theme-splatter");
  } else {
    root.classList.remove("theme-splatter");
  }

  root.classList.add("theme-transitioning");

  const transition = document.startViewTransition(() => {
    mutateDom();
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
          duration: splatter ? 780 : 550,
          easing: splatter ? "cubic-bezier(0.32, 0, 0.16, 1)" : "cubic-bezier(0.4, 0, 0.2, 1)",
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
      root.classList.remove("theme-transitioning", "theme-splatter");
      root.style.removeProperty("--vt-splatter-mask");
      activeTransition = null;
    }
  }
}

function triggerHoldToggle() {
  hasHeld = true;
  clearTimeout(holdHintTimer);
  showHoldHint.value = false;
  const nextTheme = generateRandomTheme();
  runThemeTransition(() => applyCustomTheme(nextTheme), { splatter: true });
}

function clearHoldTimers() {
  clearTimeout(holdTimer);
  clearTimeout(holdShowTimer);
}

function onPointerDown(event) {
  if (event.button !== 0 && event.pointerType === "mouse") return;
  holdTriggered = false;
  clearHoldTimers();
  holdShowTimer = window.setTimeout(() => {
    isHolding.value = true;
  }, HOLD_SHOW_DELAY_MS);
  holdTimer = window.setTimeout(() => {
    holdTriggered = true;
    isHolding.value = false;
    triggerHoldToggle();
  }, HOLD_DELAY_MS);
}

function onPointerUp() {
  clearHoldTimers();
  isHolding.value = false;
}

function cancelHold() {
  clearHoldTimers();
  isHolding.value = false;
}

function onClick(event) {
  if (holdTriggered) {
    holdTriggered = false;
    return;
  }
  const root = document.documentElement;
  const isDark = root.classList.contains("dark-mode") || colorMode.value === "dark";
  const next = isDark ? "light" : "dark";
  runThemeTransition(
    () => {
      if (root.classList.contains("custom-theme")) {
        clearCustomTheme();
      }
      applyThemeClass(next);
    },
    { splatter: false, event }
  );
}
</script>

<style>
.hold-ring {
  opacity: 0;
  transition: opacity 150ms ease;
}

.hold-ring.is-holding {
  opacity: 1;
}

.hold-ring-progress {
  stroke-dasharray: 106.814;
  stroke-dashoffset: 106.814;
}

.hold-ring.is-holding .hold-ring-progress {
  animation: hold-ring-fill 840ms linear forwards;
}

@keyframes hold-ring-fill {
  from {
    stroke-dashoffset: 106.814;
  }
  to {
    stroke-dashoffset: 0;
  }
}

.theme-toggle-core {
  position: absolute;
  inset: 0;
  border-radius: 9999px;
  pointer-events: none;
  background-color: #ffffff;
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

.hold-hint-enter-active {
  transition: opacity 480ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 480ms cubic-bezier(0.22, 1, 0.36, 1);
}
.hold-hint-leave-active {
  transition: opacity 320ms ease, transform 320ms ease;
}
.hold-hint-enter-from {
  opacity: 0;
  transform: translate(-4px, 6px) rotate(-4deg);
}
.hold-hint-leave-to {
  opacity: 0;
  transform: translate(-10px, -6px) scale(0.92);
}

.hold-hint-arrow {
  animation: hold-hint-nudge 1.8s ease-in-out infinite;
}

.hold-hint-text {
  animation: hold-hint-bob 1.8s ease-in-out infinite;
  animation-delay: 120ms;
}

@keyframes hold-hint-nudge {
  0%, 100% {
    transform: translate(0, 0) rotate(0deg);
  }
  50% {
    transform: translate(2.5px, -2px) rotate(5deg);
  }
}

@keyframes hold-hint-bob {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-2.5px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .theme-toggle-core,
  .hold-hint-arrow,
  .hold-hint-text {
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
