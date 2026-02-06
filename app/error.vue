<script setup lang="ts">
import type { NuxtError } from "#app";

defineProps<{
  error: NuxtError;
}>();

useSeoMeta({
  title: "Sayfa Bulunamadı",
  description: "Üzgünüz, aradığınız sayfa mevcut değil veya taşınmış olabilir.",
});

useHead({
  htmlAttrs: {
    lang: "en",
  },
});
</script>

<template>
  <UApp>
    <UError :error="error" />
  </UApp>
</template>
