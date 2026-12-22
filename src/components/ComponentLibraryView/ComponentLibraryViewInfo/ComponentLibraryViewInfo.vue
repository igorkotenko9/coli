<template>
  <div class="component-library-view-info">
    <div class="component-library-view-info__name">{{ props.name }}</div>
    <div class="component-library-view-info__description"><slot /></div>
  </div>
</template>

<script lang="ts">
import { type ExtractPropTypes } from "vue";

import { propsFactory } from "@utils";

export const getProps = propsFactory({
  name: {
    type: String,
    required: true,
    default: "Название",
  },
});
export type Props = ExtractPropTypes<ReturnType<typeof getProps>>;
</script>

<script setup lang="ts">
const props = defineProps(getProps());
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.component-library-view-info {
  display: flex;
  flex-direction: column;
  gap: 12px;

  padding: 8px 16px;

  background-color: var(--app-color-white);
  border-radius: 8px;
  box-shadow: 0 0 2px 0 var(--app-color-brown-norm);

  &__name {
    @include mixins.h2;
    color: var(--app-color-brown-norm);
  }

  &__description {
    /* stylelint-disable-next-line declaration-property-value-keyword-no-deprecated */
    word-break: break-word;
  }
}
</style>
