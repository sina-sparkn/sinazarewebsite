<template>
  <div>
    <SEO />
    <SearchEngineVerification />

    <div
      class="w-full grid grid-cols-1 md:grid-cols-[minmax(220px,32%)_minmax(0,1fr)] gap-20 md:gap-10 lg:gap-14 items-start pt-8 md:pt-10 pb-28 md:pb-0"
    >
      <!-- Sticky identity column -->
      <header class="md:sticky md:top-10 md:h-[calc(100vh-5rem)] pr-12 md:pr-0">
        <DraggableTitle />
      </header>

      <!-- Scrolling content column -->
      <div id="main-content" class="min-w-0 max-w-[48rem] md:pr-10 md:pb-28">
        <h2 class="display-lead cursor-default pt-0 md:pt-1">
          Independent Creative Developer with 4Y of Experience
        </h2>

        <Works />

        <section class="mt-24 md:mt-28">
          <a
            href="/Sina_Zare_Resume.pdf"
            target="_blank"
            rel="noopener noreferrer"
            class="display-link inline-block hover:underline underline-offset-4 decoration-2 transition-opacity duration-150 hover:opacity-75"
          >
            Resume
          </a>
        </section>

        <section class="mt-24 md:mt-28">
          <h3 class="text-base text-[var(--muted)] mb-6">Skills</h3>
          <ul class="flex flex-wrap gap-2.5 text-xl md:text-2xl cursor-default">
            <li
              v-for="skill in skills"
              :key="skill"
              class="border border-[var(--rule)] px-4 py-1.5 rounded-md transition-colors duration-150 hover:bg-[var(--hover-bg)]"
            >
              {{ skill }}
            </li>
          </ul>
        </section>

        <section class="mt-24 md:mt-28">
          <h3 class="text-base text-[var(--muted)] mb-6">Contact</h3>
          <ul class="flex flex-col items-start gap-2">
            <li v-for="link in contacts" :key="link.label">
              <a
                :href="link.href"
                target="_blank"
                rel="noopener noreferrer"
                class="display-link inline-block hover:underline underline-offset-4 decoration-2 transition-opacity duration-150 hover:opacity-75"
              >
                {{ link.label }}
              </a>
            </li>
          </ul>
        </section>
      </div>
    </div>
  </div>
</template>

<script setup>
import DraggableTitle from "~/components/DraggableTitle.vue";

const skills = [
  "TypeScript",
  "React",
  "Next.js",
  "Tailwind CSS",
  "Vite",
  "Framer Motion",
  "Figma",
  "Node.js",
  "NestJS",
  "Go",
  "PostgreSQL",
  "Prisma",
  "Supabase",
  "Cloudflare Workers",
  "Solidity",
  "ethers.js",
  "TGCloud",
];

const contacts = [
  { label: "Email", href: "mailto:sina.hakim.red@gmail.com" },
  { label: "Telegram", href: "https://t.me/pro_chicken_wing" },
  { label: "GitHub", href: "https://github.com/sina-sparkn" },
];
</script>
