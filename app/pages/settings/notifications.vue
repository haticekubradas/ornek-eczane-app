<script setup lang="ts">
const state = reactive<{ [key: string]: boolean }>({
  email: true,
  desktop: false,
  product_updates: true,
  weekly_digest: false,
  important_updates: true,
});

const sections = [
  {
    title: "Bildirim Tercihleri",
    description: "Bildirimleri nerede almak istersiniz?",
    fields: [
      {
        name: "email",
        label: "Email",
        description: "Günlük bir e-posta özeti alın.",
      },
      {
        name: "desktop",
        label: "Masaüstü",
        description: "Masaüstü bildirimleri alın.",
      },
    ],
  },
  {
    title: "Hesap Güncellemeleri",
    description: "Nuxt UI hakkında güncellemeler alın.",
    fields: [
      {
        name: "weekly_digest",
        label: "Haftalık özet",
        description: "Haftalık bir haber özeti alın.",
      },
      {
        name: "product_updates",
        label: "Ürün güncellemeleri",
        description:
          "Tüm yeni özellikler ve güncellemeler hakkında bilgi içeren aylık e-postayı alın.",
      },
      {
        name: "important_updates",
        label: "Önemli güncellemeler",
        description:
          "Güvenlik düzeltmeleri, bakım gibi önemli güncellemeler hakkında e-posta alın.",
      },
    ],
  },
];

async function onChange() {
  // Do something with data
  console.log(state);
}
</script>

<template>
  <div v-for="(section, index) in sections" :key="index">
    <UPageCard
      :title="section.title"
      :description="section.description"
      variant="naked"
      class="mb-4"
    />

    <UPageCard variant="subtle" :ui="{ container: 'divide-y divide-default' }">
      <UFormField
        v-for="field in section.fields"
        :key="field.name"
        :name="field.name"
        :label="field.label"
        :description="field.description"
        class="flex items-center justify-between not-last:pb-4 gap-2"
      >
        <USwitch v-model="state[field.name]" @update:model-value="onChange" />
      </UFormField>
    </UPageCard>
  </div>
</template>
