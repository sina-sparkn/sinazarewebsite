<template>
  <!-- This component doesn't render anything visible -->
</template>

<script setup>
useHead({
  meta: [
    // Security and Privacy
    { name: "referrer", content: "strict-origin-when-cross-origin" },

    // Mobile optimization
    { name: "mobile-web-app-capable", content: "yes" },

    // Geo targeting
    { name: "geo.region", content: "IR" },
    { name: "geo.country", content: "Iran" },
    { name: "geo.placename", content: "Iran" },

    // Content classification
    { name: "rating", content: "general" },
    { name: "distribution", content: "global" },
    { name: "audience", content: "all" },
    { name: "classification", content: "business" },
  ],
});
</script>
