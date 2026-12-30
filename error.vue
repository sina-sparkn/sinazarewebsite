<template>
  <div
    ref="stageEl"
    class="error-stage relative h-[100svh] w-full overflow-hidden select-none flex flex-col justify-between px-6 md:px-10 py-6 md:py-10"
    @pointermove="onStagePointerMove"
    @pointerleave="onStagePointerLeave"
    @pointerdown="onStagePointerDown"
    @dblclick="snapBack"
  >
    <!-- Live difference-blend portal lens following cursor / touch -->
    <div
      v-if="lensSupported"
      ref="lensEl"
      aria-hidden="true"
      class="portal-lens fixed top-0 left-0 z-40 pointer-events-none rounded-full bg-white"
      :style="lensStyle"
    />

    <!-- Minimal top bar matching site chrome -->
    <header class="relative z-20 flex items-center justify-between h-5 md:h-6">
      <button
        type="button"
        @click="goHome"
        class="text-base md:text-lg font-medium tracking-[-0.02em] hover:opacity-65 transition-opacity duration-150"
      >
        Sina Zare
      </button>
    </header>

    <!-- Monumental kinetic & flingable centerpiece -->
    <main class="relative flex-1 flex items-center justify-center min-h-0">
      <!-- Rest layout (pure responsive flexbox) -->
      <h1
        ref="headingEl"
        class="error-digits flex items-center justify-center font-medium cursor-default"
        :class="engaged ? 'opacity-0 pointer-events-none' : 'digits-enter'"
        :aria-label="`${statusCode} — ${headline}`"
      >
        <span
          v-for="(ch, i) in digits"
          :key="`rest-${i}`"
          :ref="(el) => setDigitEl(el, i)"
          class="error-digit inline-block will-change-transform touch-none"
          :class="interactive ? 'cursor-grab active:cursor-grabbing' : ''"
          :style="restDigitStyle(i)"
          @pointerdown.stop="(e) => onGrab(i, e)"
          @pointerenter="hoveringHero = true"
          @pointerleave="hoveringHero = false"
        >{{ ch }}</span>
      </h1>

      <!-- Active physics layer once a digit is grabbed -->
      <template v-if="engaged">
        <span
          v-for="(b, i) in physicsView"
          :key="`phys-${i}`"
          aria-hidden="true"
          class="error-digit fixed top-0 left-0 z-10 inline-block font-medium will-change-transform touch-none cursor-grab active:cursor-grabbing"
          :class="i === draggingIdx ? 'z-30' : 'z-10'"
          :style="{
            fontSize: `${b.fontSize}px`,
            transform: `translate3d(${b.x - b.w / 2}px, ${b.y - b.h / 2}px, 0) rotate(${b.angle}rad)`,
          }"
          @pointerdown.stop="(e) => onGrab(i, e)"
          @pointerenter="hoveringHero = true"
          @pointerleave="hoveringHero = false"
        >{{ b.label }}</span>
      </template>

      <!-- Subtle inline cue once digits are knocked loose -->
      <Transition name="cue-fade">
        <button
          v-if="engaged"
          type="button"
          @click.stop="snapBack"
          class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 text-sm text-[var(--muted)] hover:text-[var(--fg)] transition-colors duration-150"
        >
          Reset digits
        </button>
      </Transition>
    </main>

    <!-- Bottom direction bar: crisp, plain, magnetic CTA -->
    <footer class="relative z-20 flex flex-col sm:flex-row sm:items-end justify-between gap-6 border-t border-[var(--rule)] pt-5 md:pt-6">
      <div class="min-w-0">
        <p class="text-base md:text-lg font-medium tracking-[-0.015em]">
          {{ headline }}
        </p>
        <p
          v-if="is404 && requestedPath"
          class="text-sm text-[var(--muted)] mt-1 truncate max-w-[52ch]"
        >
          {{ requestedPath }}
        </p>
        <p
          v-else-if="!is404 && errorDetail"
          class="text-sm text-[var(--muted)] mt-1 truncate max-w-[52ch]"
        >
          {{ errorDetail }}
        </p>
      </div>

      <button
        ref="ctaEl"
        type="button"
        @click.stop="goHome"
        @pointermove="onCtaMove"
        @pointerenter="hoveringCta = true"
        @pointerleave="onCtaLeave"
        class="home-cta relative self-start sm:self-auto shrink-0 overflow-hidden rounded-full border border-[var(--fg)] px-7 py-3 text-base font-medium tracking-[-0.015em] transition-colors duration-300"
        :style="ctaStyle"
      >
        <span class="home-cta-fill" aria-hidden="true" />
        <span class="relative z-10">Go home</span>
      </button>
    </footer>
  </div>
</template>

<script setup>
const props = defineProps({
  error: {
    type: Object,
    required: true,
  },
});

const statusCode = computed(() => Number(props.error?.statusCode) || 500);
const is404 = computed(() => statusCode.value === 404);
const digits = computed(() => String(statusCode.value).split(""));
const headline = computed(() =>
  is404.value ? "This page does not exist." : "Something went wrong."
);
const errorDetail = computed(
  () => props.error?.statusMessage || props.error?.message || ""
);
const requestedPath = computed(() => {
  const raw = props.error?.url;
  if (!raw || typeof raw !== "string") return "";
  try {
    return new URL(raw, "http://localhost").pathname;
  } catch {
    return raw;
  }
});

useHead(() => ({
  title: is404.value ? "404 — Sina Zare" : `${statusCode.value} — Sina Zare`,
  meta: [
    { name: "robots", content: "noindex" },
    { name: "theme-color", content: "#101010" },
  ],
  script: [
    {
      key: "custom-theme-init",
      tagPosition: "head",
      innerHTML: `try{var t=JSON.parse(localStorage.getItem("custom-theme")||"null");if(t&&t.bg&&t.fg){var r=document.documentElement;r.style.setProperty("--bg",t.bg);r.style.setProperty("--fg",t.fg);r.style.setProperty("--muted",t.muted);r.style.setProperty("--rule",t.rule);r.style.setProperty("--hover-bg",t.hoverBg);r.style.colorScheme=t.scheme||"dark";r.classList.add("custom-theme");}}catch(e){}`,
    },
  ],
}));

const stageEl = ref(null);
const headingEl = ref(null);
const ctaEl = ref(null);
const lensEl = ref(null);
const digitEls = [];
function setDigitEl(el, i) {
  if (el) digitEls[i] = el;
}

const interactive = ref(true);
const lensSupported = ref(true);
const lensActive = ref(false);
const hoveringHero = ref(false);
const hoveringCta = ref(false);
const engaged = ref(false);
const draggingIdx = ref(-1);

// Cursor + parallax state
const pointerTarget = { x: 0, y: 0 };
const lensPos = reactive({ x: 0, y: 0, scale: 0 });
const parallax = reactive({ x: 0, y: 0 });
const ctaOffset = reactive({ x: 0, y: 0 });

// Physics state for flung digits
const physicsView = reactive([]);
let bodies = [];
let dragIdx = -1;
let grabOffX = 0;
let grabOffY = 0;
let ptrHistory = [];
let physRaf = 0;
let lensRaf = 0;
let lastPhysTime = 0;
let sleepFrames = 0;

const GRAVITY = 2400;
const RESTITUTION = 0.56;
const AIR_DRAG = 0.996;
const ANG_DRAG = 0.985;
const FLOOR_FRICTION = 0.88;
const MAX_SPEED = 2800;

const lensStyle = computed(() => {
  const size = 220;
  return {
    width: `${size}px`,
    height: `${size}px`,
    opacity: lensActive.value ? 1 : 0,
    transform: `translate3d(${lensPos.x - size / 2}px, ${lensPos.y - size / 2}px, 0) scale(${lensPos.scale})`,
  };
});

const ctaStyle = computed(() => ({
  transform: `translate3d(${ctaOffset.x}px, ${ctaOffset.y}px, 0)`,
}));

function restDigitStyle(i) {
  if (!interactive.value) return {};
  const depth = i === 1 ? 1.55 : 0.9;
  const tx = parallax.x * 18 * depth;
  const ty = parallax.y * 14 * depth;
  const rot = parallax.x * (i === 0 ? -3.5 : i === 2 ? 3.5 : 1.8);
  return {
    transform: `translate3d(${tx}px, ${ty}px, 0) rotate(${rot}deg)`,
    transition: "transform 180ms cubic-bezier(0.22, 1, 0.36, 1)",
  };
}

function clamp(v, min, max) {
  return v < min ? min : v > max ? max : v;
}

function runLensLoop() {
  const targetScale = !lensActive.value
    ? 0
    : draggingIdx.value !== -1
      ? 1.2
      : hoveringCta.value
        ? 0.28
        : hoveringHero.value
          ? 1.0
          : 0.14;

  lensPos.x += (pointerTarget.x - lensPos.x) * 0.16;
  lensPos.y += (pointerTarget.y - lensPos.y) * 0.16;
  lensPos.scale += (targetScale - lensPos.scale) * 0.14;

  const moving =
    Math.abs(pointerTarget.x - lensPos.x) > 0.2 ||
    Math.abs(pointerTarget.y - lensPos.y) > 0.2 ||
    Math.abs(targetScale - lensPos.scale) > 0.005;

  if (moving) {
    lensRaf = requestAnimationFrame(runLensLoop);
  } else {
    lensRaf = 0;
  }
}

function wakeLens() {
  if (!lensSupported.value) return;
  if (!lensRaf) lensRaf = requestAnimationFrame(runLensLoop);
}

function onStagePointerMove(event) {
  if (!interactive.value) return;
  const x = event.clientX;
  const y = event.clientY;
  if (!lensActive.value) {
    lensPos.x = x;
    lensPos.y = y;
  }
  lensActive.value = true;
  pointerTarget.x = x;
  pointerTarget.y = y;

  const vw = window.innerWidth || 1;
  const vh = window.innerHeight || 1;
  parallax.x = (x / vw - 0.5) * 2;
  parallax.y = (y / vh - 0.5) * 2;

  wakeLens();
}

function onStagePointerDown(event) {
  if (event.pointerType === "touch") {
    lensPos.x = event.clientX;
    lensPos.y = event.clientY;
    pointerTarget.x = event.clientX;
    pointerTarget.y = event.clientY;
    lensActive.value = true;
    wakeLens();
  }
}

function onStagePointerLeave() {
  lensActive.value = false;
  hoveringHero.value = false;
  parallax.x = 0;
  parallax.y = 0;
  wakeLens();
}

function onCtaMove(event) {
  if (!ctaEl.value || !interactive.value) return;
  const r = ctaEl.value.getBoundingClientRect();
  ctaOffset.x = clamp((event.clientX - (r.left + r.width / 2)) * 0.24, -14, 14);
  ctaOffset.y = clamp((event.clientY - (r.top + r.height / 2)) * 0.28, -10, 10);
}

function onCtaLeave() {
  hoveringCta.value = false;
  ctaOffset.x = 0;
  ctaOffset.y = 0;
  wakeLens();
}

function initBodies() {
  bodies = digits.value.map((label, i) => {
    const el = digitEls[i];
    const r = el.getBoundingClientRect();
    const fs = parseFloat(getComputedStyle(el).fontSize) || 180;
    const radius = Math.min(r.width, r.height) * 0.39;
    return {
      label,
      x: r.left + r.width / 2,
      y: r.top + r.height / 2,
      vx: 0,
      vy: 0,
      w: r.width,
      h: r.height,
      radius,
      fontSize: fs,
      angle: 0,
      omega: 0,
    };
  });

  physicsView.splice(
    0,
    physicsView.length,
    ...bodies.map((b) => ({
      label: b.label,
      x: b.x,
      y: b.y,
      w: b.w,
      h: b.h,
      fontSize: b.fontSize,
      angle: b.angle,
    }))
  );
}

function syncPhysicsView() {
  for (let i = 0; i < bodies.length; i++) {
    const v = physicsView[i];
    const b = bodies[i];
    v.x = b.x;
    v.y = b.y;
    v.angle = b.angle;
  }
}

function stepPhysics(now) {
  if (!lastPhysTime) lastPhysTime = now;
  const dt = Math.min((now - lastPhysTime) / 1000, 0.032);
  lastPhysTime = now;

  const vw = window.innerWidth;
  const vh = window.innerHeight;
  let energy = 0;

  for (let i = 0; i < bodies.length; i++) {
    const b = bodies[i];
    if (i === dragIdx) {
      const tx = pointerTarget.x + grabOffX;
      const ty = pointerTarget.y + grabOffY;
      b.vx = clamp((tx - b.x) / Math.max(dt, 0.016), -MAX_SPEED, MAX_SPEED);
      b.vy = clamp((ty - b.y) / Math.max(dt, 0.016), -MAX_SPEED, MAX_SPEED);
      b.x += (tx - b.x) * 0.65;
      b.y += (ty - b.y) * 0.65;
      b.omega = clamp(b.omega * 0.85 + b.vx * 0.0005, -10, 10);
      b.angle += b.omega * dt;
      energy = 999;
      continue;
    }

    b.vy += GRAVITY * dt;
    b.vx *= Math.pow(AIR_DRAG, dt * 60);
    b.vy *= Math.pow(AIR_DRAG, dt * 60);
    b.omega *= Math.pow(ANG_DRAG, dt * 60);
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.angle += b.omega * dt;

    const r = b.radius;
    if (b.x - r < 0) {
      b.x = r;
      b.omega += b.vy * 0.002;
      b.vx = Math.abs(b.vx) * RESTITUTION;
    } else if (b.x + r > vw) {
      b.x = vw - r;
      b.omega -= b.vy * 0.002;
      b.vx = -Math.abs(b.vx) * RESTITUTION;
    }

    if (b.y - r < 0) {
      b.y = r;
      b.vy = Math.abs(b.vy) * RESTITUTION;
    } else if (b.y + r > vh) {
      b.y = vh - r;
      b.omega += b.vx * 0.0018 - b.omega * 0.25;
      b.vy = Math.abs(b.vy) > 95 ? -Math.abs(b.vy) * RESTITUTION : 0;
      b.vx *= Math.pow(FLOOR_FRICTION, dt * 60);
      if (Math.abs(b.vy) === 0 && Math.abs(b.vx) < 22) b.vx = 0;
      if (Math.abs(b.vy) === 0 && Math.abs(b.omega) < 0.2) b.omega = 0;
    }

    energy = Math.max(energy, Math.abs(b.vx), Math.abs(b.vy), Math.abs(b.omega) * 40);
  }

  // Elastic digit-to-digit collisions
  for (let i = 0; i < bodies.length; i++) {
    for (let j = i + 1; j < bodies.length; j++) {
      const a = bodies[i];
      const b = bodies[j];
      const dx = b.x - a.x;
      const dy = b.y - a.y;
      const dist = Math.hypot(dx, dy);
      const minDist = (a.radius + b.radius) * 0.92;
      if (dist >= minDist || dist === 0) continue;

      const nx = dx / dist;
      const ny = dy / dist;
      const overlap = minDist - dist;
      const aFixed = i === dragIdx;
      const bFixed = j === dragIdx;
      const wa = aFixed ? 0 : bFixed ? 1 : 0.5;
      const wb = bFixed ? 0 : aFixed ? 1 : 0.5;

      a.x -= nx * overlap * wa;
      a.y -= ny * overlap * wa;
      b.x += nx * overlap * wb;
      b.y += ny * overlap * wb;

      const rvx = b.vx - a.vx;
      const rvy = b.vy - a.vy;
      const relN = rvx * nx + rvy * ny;
      if (relN < 0) {
        const imp = -(1 + RESTITUTION) * relN * 0.5;
        if (!aFixed) {
          a.vx -= imp * nx;
          a.vy -= imp * ny;
          a.omega -= imp * 0.003;
        }
        if (!bFixed) {
          b.vx += imp * nx;
          b.vy += imp * ny;
          b.omega += imp * 0.003;
        }
      }
      energy = Math.max(energy, 100);
    }
  }

  syncPhysicsView();

  if (dragIdx !== -1 || energy > 18) {
    sleepFrames = 0;
    physRaf = requestAnimationFrame(stepPhysics);
  } else if (sleepFrames < 20) {
    sleepFrames++;
    physRaf = requestAnimationFrame(stepPhysics);
  } else {
    physRaf = 0;
    lastPhysTime = 0;
  }
}

function wakePhysics() {
  sleepFrames = 0;
  if (!physRaf) {
    lastPhysTime = 0;
    physRaf = requestAnimationFrame(stepPhysics);
  }
}

function onGrab(idx, event) {
  if (!interactive.value) return;
  if (event.pointerType === "mouse" && event.button !== 0) return;
  event.preventDefault();

  if (!engaged.value) {
    initBodies();
    engaged.value = true;
  }

  const b = bodies[idx];
  pointerTarget.x = event.clientX;
  pointerTarget.y = event.clientY;
  lensPos.x = event.clientX;
  lensPos.y = event.clientY;
  lensActive.value = true;
  grabOffX = b.x - event.clientX;
  grabOffY = b.y - event.clientY;
  dragIdx = idx;
  draggingIdx.value = idx;
  ptrHistory = [{ x: event.clientX, y: event.clientY, t: performance.now() }];

  window.addEventListener("pointermove", onDragMove);
  window.addEventListener("pointerup", onDragEnd);
  window.addEventListener("pointercancel", onDragEnd);
  wakePhysics();
  wakeLens();
}

function onDragMove(event) {
  if (dragIdx === -1) return;
  pointerTarget.x = event.clientX;
  pointerTarget.y = event.clientY;
  const now = performance.now();
  ptrHistory.push({ x: event.clientX, y: event.clientY, t: now });
  while (ptrHistory.length > 6 || (ptrHistory.length > 2 && now - ptrHistory[0].t > 90)) {
    ptrHistory.shift();
  }
  wakePhysics();
  wakeLens();
}

function onDragEnd() {
  if (dragIdx !== -1) {
    const b = bodies[dragIdx];
    const now = performance.now();
    const recent = ptrHistory.filter((p) => now - p.t < 90);
    if (recent.length >= 2) {
      const first = recent[0];
      const last = recent[recent.length - 1];
      const dt = Math.max((last.t - first.t) / 1000, 0.016);
      b.vx = clamp(((last.x - first.x) / dt) * 0.95, -MAX_SPEED, MAX_SPEED);
      b.vy = clamp(((last.y - first.y) / dt) * 0.95, -MAX_SPEED, MAX_SPEED);
      b.omega = clamp(b.vx * 0.004, -12, 12);
    }
    dragIdx = -1;
    draggingIdx.value = -1;
    ptrHistory = [];
  }
  window.removeEventListener("pointermove", onDragMove);
  window.removeEventListener("pointerup", onDragEnd);
  window.removeEventListener("pointercancel", onDragEnd);
  wakePhysics();
  wakeLens();
}

function snapBack() {
  if (!engaged.value) return;
  onDragEnd();
  cancelAnimationFrame(physRaf);
  physRaf = 0;
  engaged.value = false;
}

function goHome() {
  clearError({ redirect: "/" });
}

function onResize() {
  const reduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  interactive.value = !reduced;
  lensSupported.value = !reduced;
  if (reduced) {
    snapBack();
    return;
  }
  if (engaged.value) {
    const vw = window.innerWidth;
    const vh = window.innerHeight;
    for (const b of bodies) {
      b.x = clamp(b.x, b.radius, Math.max(b.radius, vw - b.radius));
      b.y = clamp(b.y, b.radius, Math.max(b.radius, vh - b.radius));
    }
    syncPhysicsView();
  }
}

onMounted(() => {
  onResize();
  window.addEventListener("resize", onResize);
});

onBeforeUnmount(() => {
  cancelAnimationFrame(physRaf);
  cancelAnimationFrame(lensRaf);
  window.removeEventListener("resize", onResize);
  window.removeEventListener("pointermove", onDragMove);
  window.removeEventListener("pointerup", onDragEnd);
  window.removeEventListener("pointercancel", onDragEnd);
});
</script>

<style scoped>
.error-stage {
  background-color: var(--bg);
  color: var(--fg);
}

.error-digits {
  font-size: clamp(8.25rem, 32vw, 28rem);
  line-height: 0.84;
  letter-spacing: -0.06em;
  gap: 0.01em;
}

.error-digit {
  line-height: 0.84;
  letter-spacing: -0.06em;
}

.digits-enter .error-digit {
  animation: digit-rise 820ms cubic-bezier(0.16, 1, 0.3, 1) both;
}

.digits-enter .error-digit:nth-child(2) {
  animation-delay: 85ms;
}

.digits-enter .error-digit:nth-child(3) {
  animation-delay: 170ms;
}

@keyframes digit-rise {
  from {
    opacity: 0;
    transform: translate3d(0, 64px, 0) rotate(5deg) scale(0.92);
  }
  to {
    opacity: 1;
    transform: translate3d(0, 0, 0) rotate(0deg) scale(1);
  }
}

.portal-lens {
  mix-blend-mode: difference;
  transition: opacity 220ms ease;
  will-change: transform, opacity;
}

.home-cta {
  color: var(--fg);
  background-color: transparent;
  transition:
    transform 180ms cubic-bezier(0.22, 1, 0.36, 1),
    color 260ms ease;
}

.home-cta-fill {
  position: absolute;
  inset: 0;
  background-color: var(--fg);
  border-radius: 9999px;
  transform: scaleY(0);
  transform-origin: bottom center;
  transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1);
}

.home-cta:hover,
.home-cta:focus-visible {
  color: var(--bg);
}

.home-cta:hover .home-cta-fill,
.home-cta:focus-visible .home-cta-fill {
  transform: scaleY(1);
}

.cue-fade-enter-active,
.cue-fade-leave-active {
  transition: opacity 260ms ease;
}
.cue-fade-enter-from,
.cue-fade-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .digits-enter .error-digit {
    animation: none;
  }
  .portal-lens {
    display: none;
  }
}
</style>
