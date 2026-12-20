<template>
  <div class="component-library-view-header">
    <div class="component-library-view-header__name">
      {{ props.componentName }}
    </div>
    <div
      v-html="props.componentDescription"
      class="component-library-view-header__description"
    />
  </div>
</template>

<script lang="ts">
import { type ExtractPropTypes } from "vue";

import { propsFactory } from "@utils";

export const getProps = propsFactory({
  componentName: {
    type: String,
    required: true,
  },
  componentDescription: {
    type: String,
    required: true,
  },
});
export type Props = ExtractPropTypes<ReturnType<typeof getProps>>;
</script>

<script setup lang="ts">
const props = defineProps(getProps());
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.component-library-view-header {
  display: flex;
  flex-direction: column;
  gap: 12px;

  padding: 8px 16px;

  background-color: var(--app-color-white);
  border-radius: 8px;
  box-shadow: 0 0 2px 0 var(--app-color-brown-norm);

  &__name {
    @include mixins.h1;

    color: var(--app-color-brown-norm);
  }
}
</style>
