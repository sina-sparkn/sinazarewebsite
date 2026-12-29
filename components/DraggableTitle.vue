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
        v-for="(d, i) in linkPaths"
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
        v-for="(p, i) in pinDots"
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
        v-for="(b, i) in letterStates"
        :key="i"
        aria-hidden="true"
        class="display-name absolute top-0 left-0 inline-block whitespace-nowrap will-change-transform cursor-grab active:cursor-grabbing touch-none"
        :class="i === draggingIdx ? 'z-20' : 'z-10'"
        :style="letterStyle(b)"
        @pointerdown="(e) => onGrab(i, e)"
      >{{ b.label }}</span>
    </template>
  </div>
</template>

<script setup>
const LETTERS = ["S", "i", "n", "a", "Z", "a", "r", "e"];
const SPACE_AFTER = 3; // word gap between "a" (Sina) and "Z" (Zare)

// Fixed-timestep Verlet + rigid-body-inspired torque physics
const FIXED_DT = 1 / 60;
const SUBSTEPS = 2;
const GRAVITY = 3400; // px/s² — heavy, snappy real-world drop
const AIR_DRAG = 0.992;
const ANG_DRAG = 0.94;
const CORD_DRAG = 0.9;
const RESTITUTION = 0.36;
const FLOOR_FRICTION = 0.78;
const MAX_SPEED = 3200; // px/s safety clamp
const CONSTRAINT_ITERS = 14;
const CHAIN_INNER_NODES = 2; // supple 3-segment cord between each letter pair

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
const letterStates = reactive(
  LETTERS.map((label) => ({ label, x: 0, y: 0, w: 0, h: 0, angle: 0 }))
);
const linkPaths = ref([]);
const pinDots = ref([]);

let hintTimer = 0;
let hasGrabbed = false;

let bodies = [];
let links = []; // { segLen, nodes: [{ x, y, ox, oy }] }
let dragIdx = -1;
let grabLocalX = 0;
let grabLocalY = 0;
let ptrX = 0;
let ptrY = 0;
let ptrHistory = []; // [{ x, y, t }]
let bounds = { minX: 0, maxX: 400, minY: 0, maxY: 600 };
let shelf = null;
let rafId = 0;
let lastTime = 0;
let accumulator = 0;
let sleepCounter = 0;

function clamp(v, min, max) {
  return v < min ? min : v > max ? max : v;
}

function normalizeAngle(a) {
  while (a > Math.PI) a -= Math.PI * 2;
  while (a < -Math.PI) a += Math.PI * 2;
  return a;
}

function rotatedHalfExtents(b) {
  const c = Math.abs(Math.cos(b.angle));
  const s = Math.abs(Math.sin(b.angle));
  return {
    ehw: b.colW * c + b.colH * s,
    ehh: b.colW * s + b.colH * c,
  };
}

function localToWorld(b, lx, ly) {
  const c = Math.cos(b.angle);
  const s = Math.sin(b.angle);
  return {
    x: b.x + lx * c - ly * s,
    y: b.y + lx * s + ly * c,
  };
}

function worldToLocal(b, wx, wy) {
  const dx = wx - b.x;
  const dy = wy - b.y;
  const c = Math.cos(-b.angle);
  const s = Math.sin(-b.angle);
  return {
    x: dx * c - dy * s,
    y: dx * s + dy * c,
  };
}

function getPin(b, side) {
  // Pins sit slightly above center so letters swing upright like real charms on a chain
  const lx = side === "right" ? b.colW - 1 : -b.colW + 1;
  const ly = -b.colH * 0.2;
  return localToWorld(b, lx, ly);
}

function measureArena() {
  if (!arena.value) return;
  const r = arena.value.getBoundingClientRect();
  const rightCol = document.getElementById("main-content")?.getBoundingClientRect();
  bounds = {
    minX: -r.left,
    maxX: rightCol ? Math.max(r.width, rightCol.left - r.left - 12) : r.width,
    minY: -r.top,
    maxY: window.innerHeight - r.top,
  };
  if (shelfEl.value) {
    const sr = shelfEl.value.getBoundingClientRect();
    shelf = {
      left: sr.left - r.left,
      right: sr.right - r.left,
      top: sr.top - r.top - 2,
      bottom: sr.bottom - r.top,
    };
  } else {
    shelf = null;
  }
}

function letterStyle(b) {
  return {
    transform: `translate3d(${b.x - b.w / 2}px, ${b.y - b.h / 2}px, 0) rotate(${b.angle}rad)`,
  };
}

function initPhysics() {
  measureArena();
  const ar = arena.value.getBoundingClientRect();

  bodies = LETTERS.map((label, i) => {
    const r = letterEls[i].getBoundingClientRect();
    const cx = r.left - ar.left + r.width / 2;
    const cy = r.top - ar.top + r.height / 2;
    // Tight glyph collision box removes empty CSS line-height hover gaps
    const colW = r.width * 0.46;
    const colH = r.height * 0.37;
    const mass = Math.max(0.55, (r.width * r.height) / 3600);
    const invMass = 1 / mass;
    // Moment of inertia of a rectangle about its center
    const inertia = (mass * (colW * colW * 4 + colH * colH * 4)) / 12;
    const invInertia = 1 / Math.max(inertia, 80);
    return {
      label,
      x: cx,
      y: cy,
      vx: 0,
      vy: 0,
      w: r.width,
      h: r.height,
      colW,
      colH,
      angle: 0,
      omega: 0,
      mass,
      invMass,
      invInertia,
      grounded: false,
    };
  });

  links = [];
  for (let i = 0; i < bodies.length - 1; i++) {
    const a = getPin(bodies[i], "right");
    const b = getPin(bodies[i + 1], "left");
    const restDist = Math.hypot(b.x - a.x, b.y - a.y);
    const slack = i === SPACE_AFTER ? 26 : 16;
    const totalLen = Math.max(20, restDist + slack);
    const segLen = totalLen / (CHAIN_INNER_NODES + 1);
    const nodes = Array.from({ length: CHAIN_INNER_NODES }, (_, k) => {
      const t = (k + 1) / (CHAIN_INNER_NODES + 1);
      const nx = a.x + (b.x - a.x) * t;
      const ny = a.y + (b.y - a.y) * t;
      return { x: nx, y: ny, ox: nx, oy: ny };
    });
    links.push({ segLen, nodes });
  }

  syncView();
}

function syncView() {
  for (let i = 0; i < bodies.length; i++) {
    const s = letterStates[i];
    const b = bodies[i];
    s.x = b.x;
    s.y = b.y;
    s.w = b.w;
    s.h = b.h;
    s.angle = b.angle;
  }

  const paths = [];
  const dots = [];
  for (let i = 0; i < links.length; i++) {
    const a = getPin(bodies[i], "right");
    const b = getPin(bodies[i + 1], "left");
    const pts = [a, ...links[i].nodes, b];
    let d = `M ${pts[0].x.toFixed(1)} ${pts[0].y.toFixed(1)}`;
    for (let k = 1; k < pts.length - 1; k++) {
      const mx = ((pts[k].x + pts[k + 1].x) / 2).toFixed(1);
      const my = ((pts[k].y + pts[k + 1].y) / 2).toFixed(1);
      d += ` Q ${pts[k].x.toFixed(1)} ${pts[k].y.toFixed(1)} ${mx} ${my}`;
    }
    const last = pts[pts.length - 1];
    d += ` L ${last.x.toFixed(1)} ${last.y.toFixed(1)}`;
    paths.push(d);
    dots.push(a, b);
  }
  linkPaths.value = paths;
  pinDots.value = dots;
}

// Apply a positional correction at a world-space point on a body (creates real torque!)
function applyBodyCorrection(b, px, py, cx, cy, stiffness = 1) {
  const rx = px - b.x;
  const ry = py - b.y;
  const dx = cx * stiffness;
  const dy = cy * stiffness;
  b.x += dx;
  b.y += dy;
  // Cross product r × Δp drives damped realistic rotational swing
  const torque = rx * dy - ry * dx;
  const tScale = b.grounded ? 0.06 : 0.2;
  b.angle += clamp(torque * b.invInertia * tScale, -0.07, 0.07);
}

// Spring-pin the grabbed local point directly to the cursor (pendulum swing!)
function solveGrab(dt) {
  if (dragIdx === -1) return;
  const b = bodies[dragIdx];
  const worldGrab = localToWorld(b, grabLocalX, grabLocalY);
  const dx = ptrX - worldGrab.x;
  const dy = ptrY - worldGrab.y;

  // Stiff damped spring pulls the grabbed corner toward pointer
  const pullX = dx * 0.72;
  const pullY = dy * 0.72;
  b.x += pullX;
  b.y += pullY;
  b.vx = clamp((pullX / dt) * 0.5 + b.vx * 0.5, -MAX_SPEED, MAX_SPEED);
  b.vy = clamp((pullY / dt) * 0.5 + b.vy * 0.5, -MAX_SPEED, MAX_SPEED);

  const rx = worldGrab.x - b.x;
  const ry = worldGrab.y - b.y;
  const torque = rx * dy - ry * dx;
  b.omega = clamp(b.omega * 0.75 + torque * b.invInertia * 0.18, -14, 14);
  b.grounded = false;

  const { ehw, ehh } = rotatedHalfExtents(b);
  b.x = clamp(b.x, bounds.minX + ehw, Math.max(bounds.minX + ehw, bounds.maxX - ehw));
  b.y = clamp(b.y, bounds.minY + ehh, Math.max(bounds.minY + ehh, bounds.maxY - ehh));
}

function solveBoundsAndShelf(b, dt) {
  const { ehw, ehh } = rotatedHalfExtents(b);
  const left = bounds.minX + ehw;
  const right = bounds.maxX - ehw;
  const top = bounds.minY + ehh;
  const bottom = bounds.maxY - ehh;

  b.grounded = false;

  if (b.x < left) {
    b.x = left;
    if (b.vx < 0) {
      b.omega += b.vy * 0.004;
      b.vx = Math.abs(b.vx) * RESTITUTION;
    }
  } else if (b.x > right) {
    b.x = right;
    if (b.vx > 0) {
      b.omega -= b.vy * 0.004;
      b.vx = -Math.abs(b.vx) * RESTITUTION;
    }
  }

  if (b.y < top) {
    b.y = top;
    if (b.vy < 0) b.vy = Math.abs(b.vy) * RESTITUTION;
  } else if (b.y > bottom) {
    b.y = bottom;
    if (b.vy > 0) {
      // Spin gently on oblique floor bounce
      b.omega += (b.vx * 0.003 - b.omega * 0.35);
      b.vy = b.vy > 85 ? -b.vy * RESTITUTION : 0;
    }
    b.vx *= Math.pow(FLOOR_FRICTION, dt * 60);
    b.grounded = true;
    // Settle resting angle smoothly toward nearest upright/flat orientation (0)
    const norm = normalizeAngle(b.angle);
    if (Math.abs(norm) < 0.75) {
      b.omega -= norm * 16 * dt;
      b.omega *= 0.84;
    } else {
      // Let upside-down/side letters tip onto their flat side
      b.omega *= 0.8;
      b.angle = normalizeAngle(b.angle) * 0.96;
    }
  }

  // Solid shelf ledge ("can work with code!")
  if (!shelf) return;
  const horiz = b.x + ehw * 0.78 > shelf.left && b.x - ehw * 0.78 < shelf.right;
  if (!horiz) return;

  const prevY = b.y - b.vy * dt;
  const prevBottom = prevY + ehh;
  const prevTop = prevY - ehh;

  if (b.vy >= -20 && prevBottom <= shelf.top + 16 && b.y + ehh > shelf.top) {
    b.y = shelf.top - ehh;
    if (b.vy > 85) {
      b.vy = -b.vy * (RESTITUTION * 0.85);
    } else {
      b.vy = 0;
    }
    b.vx *= Math.pow(FLOOR_FRICTION, dt * 60);
    b.grounded = true;
    const norm = normalizeAngle(b.angle);
    b.omega -= norm * 18 * dt;
    b.omega *= 0.82;
  } else if (b.vy < 0 && prevTop >= shelf.bottom - 14 && b.y - ehh < shelf.bottom) {
    b.y = shelf.bottom + ehh;
    b.vy = Math.abs(b.vy) * RESTITUTION;
  } else if (b.y + ehh > shelf.top + 6 && b.y - ehh < shelf.bottom - 2) {
    const distRight = shelf.right + 4 - (b.x - ehw);
    const distLeft = b.x + ehw - (shelf.left - 4);
    if (distRight > 0 && distRight < distLeft) {
      b.x += distRight * 0.5;
      if (b.vx < 0) b.vx = Math.abs(b.vx) * 0.35;
    } else if (distLeft > 0) {
      b.x -= distLeft * 0.5;
      if (b.vx > 0) b.vx = -Math.abs(b.vx) * 0.35;
    }
  }
}

function solveBodyPair(i, j) {
  const a = bodies[i];
  const b = bodies[j];
  const ea = rotatedHalfExtents(a);
  const eb = rotatedHalfExtents(b);

  const dx = b.x - a.x;
  const dy = b.y - a.y;
  // Prevent perpetual overlap-vs-chain oscillation on directly linked neighbors
  const isAdjacent = Math.abs(i - j) === 1;
  const scaleX = isAdjacent ? 0.58 : 0.86;
  const scaleY = isAdjacent ? 0.58 : 0.9;
  const overlapX = (ea.ehw + eb.ehw) * scaleX - Math.abs(dx);
  const overlapY = (ea.ehh + eb.ehh) * scaleY - Math.abs(dy);
  if (overlapX <= 0 || overlapY <= 0) return;

  const invA = i === dragIdx ? 0 : a.invMass;
  const invB = j === dragIdx ? 0 : b.invMass;
  const invSum = invA + invB;
  if (invSum === 0) return;

  let nx = 0;
  let ny = 0;
  let pen = 0;
  if (overlapX < overlapY) {
    nx = dx >= 0 ? 1 : -1;
    pen = overlapX;
  } else {
    ny = dy >= 0 ? 1 : -1;
    pen = overlapY;
  }

  // Mass-weighted positional separation (no extra velocity bounce between resting letters)
  const corr = pen * 0.5;
  a.x -= nx * corr * (invA / invSum);
  a.y -= ny * corr * (invA / invSum);
  b.x += nx * corr * (invB / invSum);
  b.y += ny * corr * (invB / invSum);

  // Relative velocity impulse only on real impacts
  const rvx = b.vx - a.vx;
  const rvy = b.vy - a.vy;
  const velAlongNormal = rvx * nx + rvy * ny;
  if (velAlongNormal > 0) return;

  const e = Math.abs(velAlongNormal) > 140 ? RESTITUTION * 0.5 : 0;
  const imp = (-(1 + e) * velAlongNormal) / invSum;
  a.vx -= nx * imp * invA;
  a.vy -= ny * imp * invA;
  b.vx += nx * imp * invB;
  b.vy += ny * imp * invB;

  const tx = -ny;
  const ty = nx;
  const vt = rvx * tx + rvy * ty;
  const jt = (-vt * 0.25) / invSum;
  a.vx -= tx * jt * invA;
  a.vy -= ty * jt * invA;
  b.vx += tx * jt * invB;
  b.vy += ty * jt * invB;
}

function solveChainSegment(bodyA, sideA, nodeA, bodyB, sideB, nodeB, segLen) {
  const pA = bodyA ? getPin(bodyA, sideA) : nodeA;
  const pB = bodyB ? getPin(bodyB, sideB) : nodeB;
  const dx = pB.x - pA.x;
  const dy = pB.y - pA.y;
  const dist = Math.hypot(dx, dy);
  if (dist <= segLen || dist === 0) return;

  const diff = (dist - segLen) / dist;
  const ox = dx * diff;
  const oy = dy * diff;

  const invA = bodyA ? (bodies.indexOf(bodyA) === dragIdx ? 0 : bodyA.invMass) : 1.4;
  const invB = bodyB ? (bodies.indexOf(bodyB) === dragIdx ? 0 : bodyB.invMass) : 1.4;
  const invSum = invA + invB;
  if (invSum === 0) return;

  const wA = invA / invSum;
  const wB = invB / invSum;

  if (bodyA && wA > 0) {
    applyBodyCorrection(bodyA, pA.x, pA.y, ox * wA, oy * wA, 0.9);
  } else if (nodeA && wA > 0) {
    nodeA.x += ox * wA;
    nodeA.y += oy * wA;
  }

  if (bodyB && wB > 0) {
    applyBodyCorrection(bodyB, pB.x, pB.y, -ox * wB, -oy * wB, 0.9);
  } else if (nodeB && wB > 0) {
    nodeB.x -= ox * wB;
    nodeB.y -= oy * wB;
  }
}

function stepSub(dt) {
  // Record pre-constraint positions so constraint corrections transfer true momentum!
  const prevX = bodies.map((b) => b.x);
  const prevY = bodies.map((b) => b.y);
  const prevA = bodies.map((b) => b.angle);

  // 1. Integrate linear & angular motion
  for (let i = 0; i < bodies.length; i++) {
    const b = bodies[i];
    if (i === dragIdx) continue;
    b.vy += GRAVITY * dt;
    b.vx *= Math.pow(AIR_DRAG, dt * 60);
    b.vy *= Math.pow(AIR_DRAG, dt * 60);
    b.omega *= Math.pow(ANG_DRAG, dt * 60);

    // Subtle restoring gravity torque when suspended by pins
    b.vx = clamp(b.vx, -MAX_SPEED, MAX_SPEED);
    b.vy = clamp(b.vy, -MAX_SPEED, MAX_SPEED);
    b.omega = clamp(b.omega, -16, 16);

    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.angle += b.omega * dt;
  }

  // 2. Integrate supple chain interior nodes with strong damping so they never pump energy
  for (const l of links) {
    for (const n of l.nodes) {
      const vx = (n.x - n.ox) * CORD_DRAG;
      const vy = (n.y - n.oy) * CORD_DRAG;
      n.ox = n.x;
      n.oy = n.y;
      n.x += vx;
      n.y += vy + GRAVITY * dt * dt * 0.45;
    }
  }

  // 3. Constraint relaxation (grab, chain links, shelf, pairwise collisions, bounds)
  for (let iter = 0; iter < CONSTRAINT_ITERS; iter++) {
    solveGrab(dt);

    for (let i = 0; i < links.length; i++) {
      const l = links[i];
      const nodes = l.nodes;
      solveChainSegment(bodies[i], "right", null, null, null, nodes[0], l.segLen);
      for (let k = 0; k < nodes.length - 1; k++) {
        solveChainSegment(null, null, nodes[k], null, null, nodes[k + 1], l.segLen);
      }
      solveChainSegment(null, null, nodes[nodes.length - 1], bodies[i + 1], "left", null, l.segLen);

      for (const n of nodes) {
        n.x = clamp(n.x, bounds.minX + 2, Math.max(bounds.minX + 2, bounds.maxX - 2));
        n.y = clamp(n.y, bounds.minY + 2, Math.max(bounds.minY + 2, bounds.maxY - 2));
        if (
          shelf &&
          n.x > shelf.left &&
          n.x < shelf.right &&
          n.oy <= shelf.top + 8 &&
          n.y > shelf.top
        ) {
          n.y = shelf.top;
          n.ox = n.x - (n.x - n.ox) * 0.72;
        }
      }
    }

    for (let i = 0; i < bodies.length; i++) {
      for (let j = i + 1; j < bodies.length; j++) {
        solveBodyPair(i, j);
      }
    }

    for (let i = 0; i < bodies.length; i++) {
      if (i !== dragIdx) solveBoundsAndShelf(bodies[i], dt);
    }
  }

  // 4. Clean PBD velocity update (never double-counts pre-gravity velocity!)
  for (let i = 0; i < bodies.length; i++) {
    if (i === dragIdx) continue;
    const b = bodies[i];
    const nvx = clamp((b.x - prevX[i]) / dt, -MAX_SPEED, MAX_SPEED);
    const nvy = clamp((b.y - prevY[i]) / dt, -MAX_SPEED, MAX_SPEED);
    const nom = clamp(normalizeAngle(b.angle - prevA[i]) / dt, -14, 14);
    const damp = b.grounded ? 0.88 : 0.985;
    b.vx = nvx * damp;
    b.vy = nvy * damp;
    b.omega = nom * (b.grounded ? 0.78 : 0.95);

    // Dead-stop threshold scaled for heavier gravity so chains come to complete stillness
    if (Math.abs(b.vx) < (b.grounded ? 26 : 10)) b.vx = 0;
    if (Math.abs(b.vy) < (b.grounded ? 36 : 14)) b.vy = 0;
    if (Math.abs(b.omega) < (b.grounded ? 0.45 : 0.16)) b.omega = 0;
  }
}

function maxEnergy() {
  let m = 0;
  for (const b of bodies) {
    m = Math.max(m, Math.abs(b.vx), Math.abs(b.vy), Math.abs(b.omega) * 30);
  }
  return m;
}

function loop(now) {
  if (!lastTime) lastTime = now;
  const frameDt = Math.min((now - lastTime) / 1000, 0.05);
  lastTime = now;
  accumulator += frameDt;

  const snapX = bodies.map((b) => b.x);
  const snapY = bodies.map((b) => b.y);
  const snapA = bodies.map((b) => b.angle);

  while (accumulator >= FIXED_DT) {
    const subDt = FIXED_DT / SUBSTEPS;
    for (let s = 0; s < SUBSTEPS; s++) {
      stepSub(subDt);
    }
    accumulator -= FIXED_DT;
  }

  let frameMove = 0;
  for (let i = 0; i < bodies.length; i++) {
    frameMove = Math.max(
      frameMove,
      Math.hypot(bodies[i].x - snapX[i], bodies[i].y - snapY[i]),
      Math.abs(normalizeAngle(bodies[i].angle - snapA[i])) * 25
    );
  }

  // Calm hysteresis damping when nearly at rest so hanging chains settle dead still
  if (dragIdx === -1 && frameMove < 1.6) {
    for (const b of bodies) {
      b.vx *= 0.8;
      b.vy *= 0.8;
      b.omega *= 0.7;
    }
    for (const l of links) {
      for (const n of l.nodes) {
        n.ox = n.x - (n.x - n.ox) * 0.65;
        n.oy = n.y - (n.y - n.oy) * 0.65;
      }
    }
  }

  syncView();

  if (dragIdx !== -1 || frameMove > 0.35 || maxEnergy() > 52) {
    sleepCounter = 0;
    rafId = requestAnimationFrame(loop);
  } else if (sleepCounter < 18) {
    sleepCounter++;
    rafId = requestAnimationFrame(loop);
  } else {
    for (const b of bodies) {
      b.vx = 0;
      b.vy = 0;
      b.omega = 0;
    }
    for (const l of links) {
      for (const n of l.nodes) {
        n.ox = n.x;
        n.oy = n.y;
      }
    }
    rafId = 0;
    lastTime = 0;
    accumulator = 0;
  }
}

function wake() {
  sleepCounter = 0;
  if (!rafId) {
    lastTime = 0;
    rafId = requestAnimationFrame(loop);
  }
}

function scheduleHint() {
  clearTimeout(hintTimer);
  if (hasGrabbed || !interactive.value) return;
  hintTimer = window.setTimeout(() => {
    if (!hasGrabbed && interactive.value && !engaged.value) {
      showHint.value = true;
    }
  }, 10000);
}

function dismissHint() {
  hasGrabbed = true;
  clearTimeout(hintTimer);
  hintTimer = 0;
  showHint.value = false;
}

function onGrab(idx, event) {
  if (!interactive.value || event.button !== 0 || event.pointerType === "touch") return;
  event.preventDefault();
  dismissHint();

  if (!engaged.value) {
    initPhysics();
    engaged.value = true;
  } else {
    measureArena();
  }

  const ar = arena.value.getBoundingClientRect();
  ptrX = event.clientX - ar.left;
  ptrY = event.clientY - ar.top;
  ptrHistory = [{ x: ptrX, y: ptrY, t: performance.now() }];

  const local = worldToLocal(bodies[idx], ptrX, ptrY);
  grabLocalX = local.x;
  grabLocalY = local.y;
  dragIdx = idx;
  draggingIdx.value = idx;

  window.addEventListener("pointermove", onMove);
  window.addEventListener("pointerup", onRelease);
  window.addEventListener("pointercancel", onRelease);
  wake();
}

function onMove(event) {
  if (dragIdx === -1 || !arena.value) return;
  const ar = arena.value.getBoundingClientRect();
  ptrX = event.clientX - ar.left;
  ptrY = event.clientY - ar.top;
  const now = performance.now();
  ptrHistory.push({ x: ptrX, y: ptrY, t: now });
  while (ptrHistory.length > 6 || (ptrHistory.length > 2 && now - ptrHistory[0].t > 90)) {
    ptrHistory.shift();
  }
  wake();
}

function onRelease() {
  if (dragIdx !== -1) {
    const b = bodies[dragIdx];
    const now = performance.now();
    const recent = ptrHistory.filter((p) => now - p.t < 90);
    if (recent.length >= 2) {
      const first = recent[0];
      const last = recent[recent.length - 1];
      const dt = Math.max((last.t - first.t) / 1000, 0.016);
      b.vx = clamp(((last.x - first.x) / dt) * 0.92, -MAX_SPEED, MAX_SPEED);
      b.vy = clamp(((last.y - first.y) / dt) * 0.92, -MAX_SPEED, MAX_SPEED);
      // Add subtle wrist-flick spin based on where you held the letter
      b.omega = clamp(b.omega + (grabLocalX * b.vy - grabLocalY * b.vx) * b.invInertia * 0.08, -14, 14);
    }
    dragIdx = -1;
    draggingIdx.value = -1;
    ptrHistory = [];
  }
  window.removeEventListener("pointermove", onMove);
  window.removeEventListener("pointerup", onRelease);
  window.removeEventListener("pointercancel", onRelease);
  wake();
}

function reset() {
  if (!engaged.value) return;
  onRelease();
  cancelAnimationFrame(rafId);
  rafId = 0;
  accumulator = 0;
  engaged.value = false;
}

function onResize() {
  const mqDesktop = window.matchMedia("(min-width: 768px)").matches;
  const reduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  interactive.value = mqDesktop && !reduced;
  if (!interactive.value) {
    clearTimeout(hintTimer);
    showHint.value = false;
    reset();
    return;
  }
  scheduleHint();
  if (engaged.value) {
    measureArena();
    for (const b of bodies) solveBoundsAndShelf(b, FIXED_DT);
    syncView();
    wake();
  }
}

onMounted(() => {
  onResize();
  window.addEventListener("resize", onResize);
});

onBeforeUnmount(() => {
  clearTimeout(hintTimer);
  cancelAnimationFrame(rafId);
  window.removeEventListener("resize", onResize);
  window.removeEventListener("pointermove", onMove);
  window.removeEventListener("pointerup", onRelease);
  window.removeEventListener("pointercancel", onRelease);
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
