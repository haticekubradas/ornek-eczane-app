<script setup lang="ts">
import type { DropdownMenuItem } from "@nuxt/ui";

defineProps<{
  collapsed?: boolean;
}>();

const teams = ref([
  {
    label: "Kızılay Eczane Yurtiçi Satış",
    avatar: {
      src: "https://github.com/nuxt.png",
      alt: "Nuxt",
    },
  },
  {
    label: "Kızılay Ecza Deposu Yurtdışı Satış",
    avatar: {
      src: "https://github.com/nuxt-hub.png",
      alt: "NuxtHub",
    },
  },
  {
    label: "Kızılay Ecza Laboratuvar",
    avatar: {
      src: "https://github.com/nuxtlabs.png",
      alt: "NuxtLabs",
    },
  },
]);
const selectedTeam = ref(teams.value[0]);

const items = computed<DropdownMenuItem[][]>(() => {
  return [
    teams.value.map((team) => ({
      ...team,
      onSelect() {
        selectedTeam.value = team;
      },
    })),
    [
      {
        label: "Takım Oluştur",
        icon: "i-lucide-circle-plus",
      },
      {
        label: "Takımları Yönet",
        icon: "i-lucide-cog",
      },
    ],
  ];
});
</script>

<template>
  <UDropdownMenu
    :items="items"
    :content="{ align: 'center', collisionPadding: 12 }"
    :ui="{
      content: collapsed ? 'w-40' : 'w-(--reka-dropdown-menu-trigger-width)',
    }"
  >
    <UButton
      v-bind="{
        ...selectedTeam,
        label: collapsed ? undefined : selectedTeam?.label,
        trailingIcon: collapsed ? undefined : 'i-lucide-chevrons-up-down',
      }"
      color="neutral"
      variant="ghost"
      block
      :square="collapsed"
      class="data-[state=open]:bg-elevated"
      :class="[!collapsed && 'py-2']"
      :ui="{
        trailingIcon: 'text-dimmed',
      }"
    />
  </UDropdownMenu>
</template>
