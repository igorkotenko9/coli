<template>
  <div class="the-colib-page">
    <VPageNavigation menu-name="Компоненты" :navigation-data="componentsList" />
    <div class="the-colib-page__component">
      <RouterView v-slot="{ Component }">
        <Component :is="Component" />
      </RouterView>
    </div>
  </div>
</template>

<script lang="ts">
import { ref } from "vue";
import { RouterView } from "vue-router";

import { useAxios } from "@hooks/useAxios";

import VPageNavigation from "@components/VPageNavigation/VPageNavigation.vue";
import { type PageNavigationGroupData } from "@components/VPageNavigation/VPageNavigation.vue";
</script>

<script setup lang="ts">
const componentsList = ref<PageNavigationGroupData>();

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
</script>

<style scoped lang="scss">
.the-colib-page {
  display: flex;
  gap: 32px;

  padding: 32px;

  &__component {
    width: -webkit-fill-available;
  }
}
</style>
