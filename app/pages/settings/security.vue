<script setup lang="ts">
import * as z from "zod";
import type { FormError } from "@nuxt/ui";

const passwordSchema = z.object({
  current: z.string().min(8, "Must be at least 8 characters"),
  new: z.string().min(8, "Must be at least 8 characters"),
});

type PasswordSchema = z.output<typeof passwordSchema>;

const password = reactive<Partial<PasswordSchema>>({
  current: undefined,
  new: undefined,
});

const validate = (state: Partial<PasswordSchema>): FormError[] => {
  const errors: FormError[] = [];
  if (state.current && state.new && state.current === state.new) {
    errors.push({ name: "new", message: "Passwords must be different" });
  }
  return errors;
};
</script>

<template>
  <UPageCard
    title="Şifre"
    description="Yeni bir şifre belirlemeden önce mevcut şifrenizi doğrulayın."
    variant="subtle"
  >
    <UForm
      :schema="passwordSchema"
      :state="password"
      :validate="validate"
      class="flex flex-col gap-4 max-w-xs"
    >
      <UFormField name="current">
        <UInput
          v-model="password.current"
          type="password"
          placeholder="Şimdiki şifre"
          class="w-full"
        />
      </UFormField>

      <UFormField name="new">
        <UInput
          v-model="password.new"
          type="password"
          placeholder="Yeni şifre"
          class="w-full"
        />
      </UFormField>

      <UButton label="Güncelle" class="w-fit" type="submit" />
    </UForm>
  </UPageCard>

  <UPageCard
    title="Hesap"
    description="Artık hizmetimizi kullanmak istemiyor musunuz? Hesabınızı buradan silebilirsiniz. Bu eylem tersine çevrilemez. Bu hesapla ilgili tüm bilgiler kalıcı olarak silinecektir."
    class="bg-gradient-to-tl from-error/10 from-5% to-default"
  >
    <template #footer>
      <UButton label="Hesabı Sil" color="error" />
    </template>
  </UPageCard>
</template>
