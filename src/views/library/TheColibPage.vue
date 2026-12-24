<template>
  <div class="the-colib-page">
    <VPageNavigation
      menu-name="Компоненты"
      :active-item="componentName"
      :navigation-data="componentsList"
    />
    <VTransition animation-name="list" appear mode="out-in">
      <div v-if="componentName === '/library'" class="the-colib-page__main">
        <VTitle class="the-colib-page__title" variation="h1"
          >Библиотека компонентов ColibUI</VTitle
        >
        <div class="the-colib-page__text">
          Воспользуйтесь боковым меню, чтобы найти и изучить выбранный
          компонент.
        </div>
      </div>
      <div v-else class="the-colib-page__component">
        <RouterView v-slot="{ Component }">
          <Component :is="Component" />
        </RouterView>
      </div>
    </VTransition>
  </div>
</template>

<script lang="ts">
import { computed, ref, watch } from "vue";
import { RouterView, useRoute } from "vue-router";

import { useAxios } from "@hooks/useAxios";

import VPageNavigation from "@components/VPageNavigation/VPageNavigation.vue";
import { type PageNavigationGroupData } from "@components/VPageNavigation/VPageNavigation.vue";
import VTitle from "@components/VTitle/VTitle.vue";
import VTransition from "@components/animations/VTransition/VTransition.vue";
</script>

<script setup lang="ts">
const componentsList = ref<PageNavigationGroupData>();

const route = useRoute();

const componentName = computed(() => route.fullPath);

const getList = async () => {
  const { execute, data } = useAxios<{
    components: PageNavigationGroupData;
  }>("/responses/components/list.json", { method: "GET" });

  await execute({});

  if (data.value?.components) {
    componentsList.value = data.value.components;
  } else {
    console.log("error");
  }
};

getList();

watch(componentName, () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
});
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.the-colib-page {
  display: flex;
  gap: 32px;

  padding: 32px;

  @include mixins.lg-max {
    place-content: flex-end;
  }

  &__main {
    display: flex;
    flex-direction: column;
    gap: 10px;

    width: -webkit-fill-available;
  }

  &__component {
    width: -webkit-fill-available;
  }

  &__title {
    @include mixins.h1;
    color: var(--app-color-brown-norm);
  }

  &__text {
    @include mixins.body-2;
    color: var(--app-color-primary-norm);
  }
}
</style>
