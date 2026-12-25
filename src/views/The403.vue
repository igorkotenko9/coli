<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div class="the-403">
    <VIcon icon-name="alert" />
    <VTitle class="the-403__title" tag="div" variation="h1">
      Доступ запрещен
    </VTitle>
  </div>
</template>

<script setup lang="ts">
import VIcon from "@components/VIcon/VIcon.vue";
import VTitle from "@components/VTitle";
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.the-403 {
  display: flex;
  flex-direction: column;
  gap: 16px;
  justify-content: center;
  align-items: center;

  height: 92vh;

  color: var(--app-color-brown-norm);

  &__subtitle {
    @include mixins.subtitle-1;
  }
}
</style>
