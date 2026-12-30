<template>
  <div
    ref="arena"
    class="relative w-full md:h-full select-none"
    @dblclick="reset"
  >
    <!-- Supple chain SVG connecting adjacent letters -->
    <svg
      v-if="engaged"
      class="hidden md:block pointer-events-none absolute inset-0 w-full h-full overflow-visible"
      aria-hidden="true"
    >
      <path
        v-for="(d, i) in view.paths"
        :key="i"
        :d="d"
        fill="none"
        stroke="currentColor"
        stroke-width="1.35"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="opacity-40"
      />
      <circle
        v-for="(p, i) in view.dots"
        :key="`p-${i}`"
        :cx="p.x"
        :cy="p.y"
        r="1.9"
        fill="currentColor"
        class="opacity-50"
      />
    </svg>

    <!-- Accessible static heading (rest state & mobile/reduced-motion fallback) -->
    <h1
      class="display-name whitespace-nowrap"
      :class="engaged ? 'opacity-0 pointer-events-none' : ''"
    >
      <span
        v-for="(ch, i) in LETTERS"
        :key="i"
        :ref="(el) => setLetterEl(el, i)"
        class="inline-block will-change-transform"
        :class="[
          interactive ? 'cursor-grab active:cursor-grabbing touch-none' : 'cursor-default',
          i === SPACE_AFTER ? 'mr-[0.22em]' : '',
        ]"
        @pointerdown="(e) => onGrab(i, e)"
      >{{ ch }}</span>
    </h1>

    <div class="flex items-start gap-4 mt-4">
      <p
        ref="shelfEl"
        class="inline-block text-base md:text-lg text-[var(--muted)] cursor-default relative shrink-0"
        :class="engaged ? 'shelf-ledge' : ''"
      >
        can work with code!
      </p>

      <Transition name="grab-hint">
        <span
          v-if="showHint && interactive"
          aria-hidden="true"
          class="pointer-events-none hidden md:flex items-center gap-1 mt-1 whitespace-nowrap text-sm font-normal tracking-normal text-[var(--muted)]"
        >
          <svg
            class="w-6 h-6 -mt-2 shrink-0 hint-arrow"
            viewBox="0 0 28 28"
            fill="none"
            stroke="currentColor"
            stroke-width="1.4"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M22 20 C 12 20, 8 13, 10 4" />
            <path d="M5.5 8.5 L 10 3.5 L 14.5 9" />
          </svg>
          <span class="hint-text">grab me :)</span>
        </span>
      </Transition>
    </div>

    <!-- Active physics layer on desktop -->
    <template v-if="engaged">
      <span
        v-for="(b, i) in view.letters"
        :key="i"
        aria-hidden="true"
        class="display-name !m-0 !p-0 absolute top-0 left-0 inline-block whitespace-nowrap will-change-transform cursor-grab active:cursor-grabbing touch-none"
        :class="i === draggingIdx ? 'z-20' : 'z-10'"
        :style="b.style"
        @pointerdown="(e) => onGrab(i, e)"
      >{{ b.label }}</span>
    </template>
  </div>
</template>

<script setup>
// XPBD rigid bodies + particle rope. Many small substeps: stable, no jitter.
const LETTERS = ["S", "i", "n", "a", "Z", "a", "r", "e"];
const SPACE_AFTER = 3;

const GRAVITY = 4200; // px/s² (real 9.81 m/s² at 96 dpi is about 3780)
const STEP = 1 / 720; // max substep, s
const ITERATIONS = 6; // rope stiffness
const RESTITUTION = 0.22; // bounciness, 0 = none
const BOUNCE_MIN = 140; // impacts slower than this do not bounce, px/s
const MU_STATIC = 0.75;
const MU_KINETIC = 0.55;
const ROPE_NODES = 3;
const MAX_PUSH = 6; // max overlap removed per substep, px
const MAX_SPEED = 5000;
const WALL = 2000; // half thickness of the invisible walls

function createBody(x, y, mass, hw = 0, hh = 0) {
  return {
    x, y, a: 0,
    vx: 0, vy: 0, w: 0,
    px: x, py: y, pa: 0, // pose before the substep
    ux: 0, uy: 0, uw: 0, // velocity before contact solving
    hw, hh,
    invM: mass ? 1 / mass : 0,
    invI: mass && hw ? 3 / (mass * (hw * hw + hh * hh)) : 0,
  };
}

function rotate(x, y, a) {
  const c = Math.cos(a);
  const s = Math.sin(a);
  return { x: x * c - y * s, y: x * s + y * c };
}

// Generalized inverse mass of a body at offset r along unit normal n
function weight(body, r, nx, ny) {
  const rn = r.x * ny - r.y * nx;
  return body.invM + body.invI * rn * rn;
}

// Move point A by (dx, dy) relative to point B, shared by mass and inertia
function correct(A, ra, B, rb, dx, dy) {
  const len = Math.hypot(dx, dy);
  if (len < 1e-9) return;
  const nx = dx / len;
  const ny = dy / len;
  const sum = weight(A, ra, nx, ny) + weight(B, rb, nx, ny);
  if (!sum) return;
  const ix = (nx * len) / sum;
  const iy = (ny * len) / sum;
  A.x += ix * A.invM;
  A.y += iy * A.invM;
  A.a += (ra.x * iy - ra.y * ix) * A.invI;
  B.x -= ix * B.invM;
  B.y -= iy * B.invM;
  B.a -= (rb.x * iy - rb.y * ix) * B.invI;
}

// Same as correct(), applied to velocities
function impulse(A, ra, B, rb, dvx, dvy) {
  const len = Math.hypot(dvx, dvy);
  if (len < 1e-9) return;
  const nx = dvx / len;
  const ny = dvy / len;
  const sum = weight(A, ra, nx, ny) + weight(B, rb, nx, ny);
  if (!sum) return;
  const ix = dvx / sum;
  const iy = dvy / sum;
  A.vx += ix * A.invM;
  A.vy += iy * A.invM;
  A.w += (ra.x * iy - ra.y * ix) * A.invI;
  B.vx -= ix * B.invM;
  B.vy -= iy * B.invM;
  B.w -= (rb.x * iy - rb.y * ix) * B.invI;
}

// Corners (or the center of a rope node) of A against box B
function collide(A, B, contacts) {
  const reach = Math.hypot(A.hw, A.hh) + Math.hypot(B.hw, B.hh);
  if (Math.abs(A.x - B.x) > reach || Math.abs(A.y - B.y) > reach) return;

  const corners = A.hw ? CORNERS : CENTER;
  for (const [sx, sy] of corners) {
    const ax = sx * A.hw;
    const ay = sy * A.hh;
    const ra = rotate(ax, ay, A.a);
    const wx = A.x + ra.x;
    const wy = A.y + ra.y;
    const local = rotate(wx - B.x, wy - B.y, -B.a);
    const ox = B.hw - Math.abs(local.x);
    const oy = B.hh - Math.abs(local.y);
    if (ox <= 0 || oy <= 0) continue;

    const n =
      ox < oy
        ? rotate(Math.sign(local.x) || 1, 0, B.a)
        : rotate(0, Math.sign(local.y) || -1, B.a);
    const depth = Math.min(ox, oy, MAX_PUSH);
    const rb = { x: wx - B.x, y: wy - B.y };
    const bLocal = rotate(rb.x, rb.y, -B.a);

    // Closing speed before the solve, used for restitution
    const vn =
      (A.ux - A.uw * ra.y - (B.ux - B.uw * rb.y)) * n.x +
      (A.uy + A.uw * ra.x - (B.uy + B.uw * rb.x)) * n.y;

    correct(A, ra, B, rb, n.x * depth, n.y * depth);

    // Static friction: undo sideways slip of the contact point
    const a1 = rotate(ax, ay, A.a);
    const a0 = rotate(ax, ay, A.pa);
    const b1 = rotate(bLocal.x, bLocal.y, B.a);
    const b0 = rotate(bLocal.x, bLocal.y, B.pa);
    const sxp = A.x + a1.x - (A.px + a0.x) - (B.x + b1.x - (B.px + b0.x));
    const syp = A.y + a1.y - (A.py + a0.y) - (B.y + b1.y - (B.py + b0.y));
    const along = sxp * n.x + syp * n.y;
    const tx = sxp - along * n.x;
    const ty = syp - along * n.y;
    if (Math.hypot(tx, ty) < MU_STATIC * depth) correct(A, a1, B, b1, -tx, -ty);

    contacts.push({ A, B, ax, ay, bx: bLocal.x, by: bLocal.y, n, depth, vn });
  }
}

const CORNERS = [[-1, -1], [1, -1], [1, 1], [-1, 1]];
const CENTER = [[0, 0]];

function solveContactVelocity(c, h) {
  const { A, B, n } = c;
  const ra = rotate(c.ax, c.ay, A.a);
  const rb = rotate(c.bx, c.by, B.a);
  const rvx = A.vx - A.w * ra.y - (B.vx - B.w * rb.y);
  const rvy = A.vy + A.w * ra.x - (B.vy + B.w * rb.x);
  const vn = rvx * n.x + rvy * n.y;
  const tx = rvx - vn * n.x;
  const ty = rvy - vn * n.y;
  const vt = Math.hypot(tx, ty);

  // Kinetic friction
  if (vt > 1e-6) {
    const k = Math.min((MU_KINETIC * c.depth) / h, vt) / vt;
    impulse(A, ra, B, rb, -tx * k, -ty * k);
  }

  // Set the separation speed: removes pop-out bouncing, keeps real impacts
  const target = c.vn < -BOUNCE_MIN ? -c.vn * RESTITUTION : 0;
  const dv = target - vn;
  impulse(A, ra, B, rb, n.x * dv, n.y * dv);
}

// Rope segment: pulls only, never pushes
function solveRope({ A, B, la, lb, length }) {
  const ra = rotate(la.x, la.y, A.a);
  const rb = rotate(lb.x, lb.y, B.a);
  const dx = B.x + rb.x - (A.x + ra.x);
  const dy = B.y + rb.y - (A.y + ra.y);
  const dist = Math.hypot(dx, dy);
  if (dist <= length) return;
  const k = (dist - length) / dist;
  correct(A, ra, B, rb, dx * k, dy * k);
}

function substep(world, h) {
  const { bodies, nodes, ropes, tethers, statics, grab } = world;
  const held = grab ? bodies.indexOf(grab.body) : 0;
  const moving = [...bodies, ...nodes];

  for (const b of moving) {
    b.px = b.x;
    b.py = b.y;
    b.pa = b.a;
    const drag = Math.exp(-(b.hw ? 0.12 : 1.5) * h); // air
    b.vx *= drag;
    b.vy = b.vy * drag + GRAVITY * h;
    b.w *= Math.exp(-(grab && b === grab.body ? 3 : 0.6) * h);
    b.x += b.vx * h;
    b.y += b.vy * h;
    b.a += b.w * h;
    b.ux = b.vx;
    b.uy = b.vy;
    b.uw = b.w;
  }

  if (grab) {
    // Smooth the pointer so a release keeps the throw speed
    const t = 1 - Math.exp(-h / 0.012);
    grab.target.x += (grab.pointer.x - grab.target.x) * t;
    grab.target.y += (grab.pointer.y - grab.target.y) * t;
  }

  // Solve pull from the held letter outward, so tension reaches the tail at once
  const distance = (i) => (i >= held ? i - held : held - i - 1);
  const outward = tethers.map((_, i) => i).sort((a, b) => distance(a) - distance(b));

  for (let it = 0; it < ITERATIONS; it++) {
    for (const i of outward) solveRope(tethers[i]);
    for (let k = 0; k < ropes.length; k++) {
      solveRope(ropes[it % 2 ? ropes.length - 1 - k : k]);
    }
    if (grab) {
      // Pin the grabbed spot to the cursor; the letter swings around it
      const r = rotate(grab.local.x, grab.local.y, grab.body.a);
      const g = grab.body;
      correct(g, r, grab.target, ZERO, grab.target.x - g.x - r.x, grab.target.y - g.y - r.y);
    }
  }

  const contacts = [];
  for (let i = 0; i < bodies.length; i++) {
    for (let j = i + 1; j < bodies.length; j++) {
      collide(bodies[i], bodies[j], contacts);
      collide(bodies[j], bodies[i], contacts);
    }
    for (const s of statics) {
      collide(bodies[i], s, contacts);
      if (s.isShelf) collide(s, bodies[i], contacts);
    }
  }
  for (const n of nodes) {
    for (const s of statics) collide(n, s, contacts);
  }

  for (const b of moving) {
    b.vx = (b.x - b.px) / h;
    b.vy = (b.y - b.py) / h;
    b.w = (b.a - b.pa) / h;
  }
  for (const c of contacts) solveContactVelocity(c, h);

  // Rolling resistance: slow letters in contact come to a true stop
  for (const b of new Set(contacts.map((c) => c.A))) {
    if (b.invM && Math.hypot(b.vx, b.vy) < 25 && Math.abs(b.w) < 1) {
      const k = Math.exp(-10 * h);
      b.vx *= k;
      b.vy *= k;
      b.w *= k;
    }
  }

  for (const b of moving) {
    const speed = Math.hypot(b.vx, b.vy);
    if (speed > MAX_SPEED) {
      b.vx *= MAX_SPEED / speed;
      b.vy *= MAX_SPEED / speed;
    }
    b.w = Math.max(-30, Math.min(30, b.w));
  }
}

const ZERO = { x: 0, y: 0 };

// ---------- component state ----------
const arena = ref(null);
const shelfEl = ref(null);
const letterEls = [];
function setLetterEl(el, i) {
  if (el) letterEls[i] = el;
}

const interactive = ref(false);
const engaged = ref(false);
const draggingIdx = ref(-1);
const showHint = ref(false);
const view = shallowRef({ letters: [], paths: [], dots: [] });

const world = { bodies: [], nodes: [], ropes: [], tethers: [], statics: [], grab: null };
let glyphs = []; // { cx, cy } ink center inside each span
let rafId = 0;
let lastTime = 0;
let calmTime = 0;
let rest = []; // poses used to detect stillness
let hintTimer = 0;
let hasGrabbed = false;

// Collision boxes follow the visible ink, not the CSS line box
function measureGlyph(el, ch, ctx) {
  const cs = getComputedStyle(el);
  ctx.font = `${cs.fontStyle} ${cs.fontWeight} ${cs.fontSize} ${cs.fontFamily}`;
  const m = ctx.measureText(cs.textTransform === "uppercase" ? ch.toUpperCase() : ch);
  const fa = m.fontBoundingBoxAscent ?? parseFloat(cs.fontSize) * 0.8;
  const fd = m.fontBoundingBoxDescent ?? parseFloat(cs.fontSize) * 0.2;
  const baseline = (el.offsetHeight - fa - fd) / 2 + fa;
  return {
    cx: (m.actualBoundingBoxRight - m.actualBoundingBoxLeft) / 2,
    cy: baseline + (m.actualBoundingBoxDescent - m.actualBoundingBoxAscent) / 2,
    hw: Math.max(4, (m.actualBoundingBoxRight + m.actualBoundingBoxLeft) / 2),
    hh: Math.max(4, (m.actualBoundingBoxAscent + m.actualBoundingBoxDescent) / 2),
  };
}

// Screen edges and the text ledge, in arena coordinates
function measureStatics() {
  const r = arena.value.getBoundingClientRect();
  const main = document.getElementById("main-content")?.getBoundingClientRect();
  const minX = -r.left;
  const maxX = main ? Math.max(r.width, main.left - r.left - 12) : r.width;
  const minY = -r.top;
  const maxY = window.innerHeight - r.top;
  const midX = (minX + maxX) / 2;
  const midY = (minY + maxY) / 2;
  const box = (x, y, hw, hh) => createBody(x, y, 0, hw, hh);

  world.statics = [
    box(midX, maxY + WALL, 10000, WALL), // floor
    box(midX, minY - WALL, 10000, WALL), // ceiling
    box(minX - WALL, midY, WALL, 10000), // left
    box(maxX + WALL, midY, WALL, 10000), // right
  ];

  if (shelfEl.value) {
    const s = shelfEl.value.getBoundingClientRect();
    const top = s.top - r.top - 2;
    const shelf = box(
      s.left - r.left + s.width / 2,
      (top + s.bottom - r.top) / 2,
      s.width / 2 + 4,
      (s.bottom - r.top - top) / 2
    );
    shelf.isShelf = true;
    world.statics.push(shelf);
  }
}

function initPhysics() {
  const ar = arena.value.getBoundingClientRect();
  const ctx = document.createElement("canvas").getContext("2d");
  glyphs = LETTERS.map((ch, i) => measureGlyph(letterEls[i], ch, ctx));
  const area = glyphs.reduce((sum, g) => sum + g.hw * g.hh, 0) / glyphs.length;

  world.bodies = glyphs.map((g, i) => {
    const r = letterEls[i].getBoundingClientRect();
    const mass = Math.max(0.6, (g.hw * g.hh) / area);
    return createBody(r.left - ar.left + g.cx, r.top - ar.top + g.cy, mass, g.hw, g.hh);
  });
  world.nodes = [];
  world.ropes = [];
  world.tethers = [];

  for (let i = 0; i < world.bodies.length - 1; i++) {
    const A = world.bodies[i];
    const B = world.bodies[i + 1];
    // Pins sit above the center of mass so hanging letters stay upright
    const la = { x: A.hw, y: -A.hh * 0.6 };
    const lb = { x: -B.hw, y: -B.hh * 0.6 };
    const ax = A.x + la.x;
    const ay = A.y + la.y;
    const bx = B.x + lb.x;
    const by = B.y + lb.y;
    const total = Math.hypot(bx - ax, by - ay) + (i === SPACE_AFTER ? 26 : 18);
    const length = total / (ROPE_NODES + 1);
    world.tethers.push({ A, B, la, lb, length: total });

    let prev = A;
    let prevLocal = la;
    for (let k = 1; k <= ROPE_NODES; k++) {
      const t = k / (ROPE_NODES + 1);
      const node = createBody(ax + (bx - ax) * t, ay + (by - ay) * t, 0.12);
      world.nodes.push(node);
      world.ropes.push({ A: prev, B: node, la: prevLocal, lb: ZERO, length });
      prev = node;
      prevLocal = ZERO;
    }
    world.ropes.push({ A: prev, B, la: prevLocal, lb, length });
  }

  measureStatics();
  render();
}

function render() {
  const paths = [];
  const dots = [];
  const perLink = ROPE_NODES + 1;

  for (let i = 0; i < world.ropes.length; i += perLink) {
    const first = world.ropes[i];
    const last = world.ropes[i + perLink - 1];
    const ra = rotate(first.la.x, first.la.y, first.A.a);
    const rb = rotate(last.lb.x, last.lb.y, last.B.a);
    const a = { x: first.A.x + ra.x, y: first.A.y + ra.y };
    const b = { x: last.B.x + rb.x, y: last.B.y + rb.y };
    const mid = world.ropes.slice(i, i + ROPE_NODES).map((s) => s.B);

    let d = `M ${a.x} ${a.y}`;
    for (let k = 0; k < mid.length; k++) {
      const next = k === mid.length - 1 ? b : mid[k + 1];
      const end = k === mid.length - 1 ? b : { x: (mid[k].x + next.x) / 2, y: (mid[k].y + next.y) / 2 };
      d += ` Q ${mid[k].x} ${mid[k].y} ${end.x} ${end.y}`;
    }
    paths.push(d);
    dots.push(a, b);
  }

  view.value = {
    letters: world.bodies.map((b, i) => {
      const g = glyphs[i];
      return {
        label: LETTERS[i],
        style: {
          transformOrigin: `${g.cx}px ${g.cy}px`,
          transform: `translate3d(${b.x - g.cx}px, ${b.y - g.cy}px, 0) rotate(${b.a}rad)`,
        },
      };
    }),
    paths,
    dots,
  };
}

function loop(now) {
  // Real frame time, split into substeps: same speed at 60, 120 or 144 Hz
  const frame = lastTime ? Math.min((now - lastTime) / 1000, 1 / 30) : 1 / 60;
  lastTime = now;
  if (frame > 0) {
    const count = Math.ceil(frame / STEP);
    for (let i = 0; i < count; i++) substep(world, frame / count);
  }
  render();

  // Sleep only when nothing has visibly moved for 1.5 s (by position, not speed)
  const all = [...world.bodies, ...world.nodes];
  const moved = all.some((b, i) => {
    const r = rest[i];
    return !r || Math.abs(b.x - r.x) > 4 || Math.abs(b.y - r.y) > 4 || Math.abs(b.a - r.a) > 0.1;
  });
  if (world.grab || moved) {
    rest = all.map((b) => ({ x: b.x, y: b.y, a: b.a }));
    calmTime = 0;
  } else {
    calmTime += frame;
  }
  rafId = calmTime < 1.5 ? requestAnimationFrame(loop) : 0;
}

function wake() {
  calmTime = 0;
  rest = [];
  if (!rafId) {
    lastTime = 0;
    rafId = requestAnimationFrame(loop);
  }
}

function pointerPosition(event) {
  const r = arena.value.getBoundingClientRect();
  const clamp = (v, lo, hi) => Math.min(hi, Math.max(lo, v));
  return {
    x: clamp(event.clientX, 2, window.innerWidth - 2) - r.left,
    y: clamp(event.clientY, 2, window.innerHeight - 2) - r.top,
  };
}

function onGrab(i, event) {
  if (!interactive.value || event.button !== 0 || event.pointerType === "touch") return;
  event.preventDefault();
  hasGrabbed = true;
  clearTimeout(hintTimer);
  showHint.value = false;

  if (!engaged.value) {
    initPhysics();
    engaged.value = true;
  } else {
    measureStatics();
  }

  const body = world.bodies[i];
  const p = pointerPosition(event);
  world.grab = {
    body,
    local: rotate(p.x - body.x, p.y - body.y, -body.a),
    pointer: p,
    target: createBody(p.x, p.y, 0),
  };
  draggingIdx.value = i;

  window.addEventListener("pointermove", onMove);
  window.addEventListener("pointerup", onRelease);
  window.addEventListener("pointercancel", onRelease);
  window.addEventListener("blur", onRelease);
  wake();
}

function onMove(event) {
  if (world.grab) world.grab.pointer = pointerPosition(event);
}

function onRelease() {
  world.grab = null;
  draggingIdx.value = -1;
  window.removeEventListener("pointermove", onMove);
  window.removeEventListener("pointerup", onRelease);
  window.removeEventListener("pointercancel", onRelease);
  window.removeEventListener("blur", onRelease);
}

function reset() {
  onRelease();
  cancelAnimationFrame(rafId);
  rafId = 0;
  engaged.value = false;
}

function onViewportChange() {
  if (!engaged.value) return;
  measureStatics();
  wake();
}

function onResize() {
  const desktop = window.matchMedia("(min-width: 768px)").matches;
  const reduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  interactive.value = desktop && !reduced;
  if (!interactive.value) {
    clearTimeout(hintTimer);
    showHint.value = false;
    reset();
    return;
  }
  clearTimeout(hintTimer);
  if (!hasGrabbed) {
    hintTimer = window.setTimeout(() => {
      if (!hasGrabbed && !engaged.value) showHint.value = true;
    }, 10000);
  }
  onViewportChange();
}

onMounted(() => {
  onResize();
  window.addEventListener("resize", onResize);
  window.addEventListener("scroll", onViewportChange, { passive: true, capture: true });
});

onBeforeUnmount(() => {
  clearTimeout(hintTimer);
  reset();
  window.removeEventListener("resize", onResize);
  window.removeEventListener("scroll", onViewportChange, { capture: true });
});
</script>

<style scoped>
.shelf-ledge::before {
  content: "";
  position: absolute;
  left: -4px;
  right: -4px;
  top: -3px;
  height: 1.5px;
  background-color: var(--fg);
  opacity: 0.3;
  border-radius: 9999px;
}

.grab-hint-enter-active {
  transition: opacity 480ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 480ms cubic-bezier(0.22, 1, 0.36, 1);
}
.grab-hint-leave-active {
  transition: opacity 320ms ease, transform 320ms ease;
}
.grab-hint-enter-from {
  opacity: 0;
  transform: translate(4px, 6px) rotate(4deg);
}
.grab-hint-leave-to {
  opacity: 0;
  transform: translate(10px, -6px) scale(0.92);
}

.hint-arrow {
  animation: hint-nudge 1.8s ease-in-out infinite;
}

.hint-text {
  animation: hint-bob 1.8s ease-in-out infinite;
  animation-delay: 120ms;
}

@keyframes hint-nudge {
  0%, 100% {
    transform: translate(0, 0) rotate(0deg);
  }
  50% {
    transform: translate(0, -3px) rotate(-5deg);
  }
}

@keyframes hint-bob {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-2.5px);
  }
}
</style>
