<template>
  <!-- This component doesn't render anything visible -->
</template>

<script setup>
const props = defineProps({
  title: {
    type: String,
    default: "Sina Zare - Creative Developer Portfolio",
  },
  description: {
    type: String,
    default:
      "Independent Creative Developer with 4+ years of experience in Next.js, React, Go, and modern web technologies. View my projects and get in touch.",
  },
  keywords: {
    type: String,
    default:
      "Sina Zare, Developer, Portfolio, Next.js, React, Go, TypeScript, Frontend, Web Development, Creative Developer",
  },
  image: {
    type: String,
    default: "",
  },
  url: {
    type: String,
    default: "",
  },
  type: {
    type: String,
    default: "website",
  },
});

const config = useRuntimeConfig();
const siteUrl = computed(() => config.public.siteUrl || "https://sinazare.xyz");
const canonicalUrl = computed(() => props.url || siteUrl.value);

const metaTags = computed(() => {
  const tags = [
    { name: "description", content: props.description },
    { name: "keywords", content: props.keywords },
    { name: "author", content: "Sina Zare" },
    { name: "robots", content: "index, follow" },

    // Open Graph
    { property: "og:title", content: props.title },
    { property: "og:description", content: props.description },
    { property: "og:type", content: props.type },
    { property: "og:url", content: canonicalUrl.value },
    {
      property: "og:site_name",
      content: config.public.siteName || "Sina Zare Portfolio",
    },
    { property: "og:locale", content: "en_US" },

    // Twitter Card
    {
      name: "twitter:card",
      content: props.image ? "summary_large_image" : "summary",
    },
    { name: "twitter:title", content: props.title },
    { name: "twitter:description", content: props.description },
    { name: "twitter:site", content: "@sinazarexyz" },
  ];

  if (props.image) {
    tags.push(
      { property: "og:image", content: props.image },
      { name: "twitter:image", content: props.image }
    );
  }

  return tags;
});

const jsonLd = computed(() =>
  JSON.stringify({
    "@context": "https://schema.org",
    "@type": "Person",
    name: "Sina Zare",
    jobTitle: "Creative Developer",
    description: props.description,
    url: canonicalUrl.value,
    sameAs: [
      "https://github.com/sina-sparkn",
      "https://t.me/pro_chicken_wing",
    ],
    knowsAbout: [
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
    ],
    hasOccupation: {
      "@type": "Occupation",
      name: "Frontend Developer",
      description: "Creative developer specializing in modern web technologies",
    },
    worksFor: {
      "@type": "Organization",
      name: "Freelance",
      description: "Independent developer working on various projects",
    },
  })
);

useHead({
  title: () => props.title,
  meta: metaTags,
  link: [{ rel: "canonical", href: canonicalUrl }],
  script: [
    {
      type: "application/ld+json",
      innerHTML: jsonLd,
    },
  ],
});
</script>
