<template>
  <section class="mt-24 md:mt-28">
    <h3 class="text-base text-[var(--muted)] mb-6">
      Projects ({{ projects.length }})
    </h3>
    <ul class="border-t border-[var(--rule)]">
      <li
        v-for="item in projects"
        :key="item.id"
        class="border-b border-[var(--rule)]"
      >
        <a
          :href="item.url"
          target="_blank"
          rel="noopener noreferrer"
          class="group block py-5 px-3 -mx-3 rounded-sm transition-colors duration-150 hover:bg-[var(--hover-bg)]"
        >
          <div class="flex flex-wrap items-baseline justify-between gap-x-4 gap-y-1">
            <span
              class="display-link group-hover:underline underline-offset-4 decoration-2"
            >
              {{ item.projectName }}
            </span>
            <span
              class="flex items-center gap-3 text-sm md:text-base text-[var(--muted)] tabular-nums"
            >
              <span
                v-if="item.status === 'Ongoing...'"
                class="inline-flex items-center gap-1.5"
              >
                <span class="w-1.5 h-1.5 rounded-full bg-current animate-pulse" />
                Ongoing
              </span>
              <span v-if="item.tech">{{ item.tech }}</span>
              <span>{{ item.year }}</span>
            </span>
          </div>
          <p
            v-if="item.alternativeName"
            class="text-sm md:text-base text-[var(--muted)] mt-1 max-w-[60ch]"
          >
            {{ item.alternativeName }}
          </p>
        </a>
      </li>
    </ul>
  </section>
</template>

<script setup>
import projects from "@/assets/worksData.json";
</script>
