<template>
  <div class="component-library-view">
    <ComponentLibraryViewHeader
      :component-description="props.componentDescription"
      :component-name="props.componentName"
    />
    <div class="component-library-view__info">
      <slot name="info" />
      <!--Здесь в верхнем компоненте будут передаваться компоненты ComponentLibraryViewInfo в необходимом количестве, стилистику задать внутри этих компоненетов-->
    </div>
    <ComponentLibraryViewTable :properties-list="props.propertiesList" />
  </div>
</template>

<script lang="ts">
import { type ExtractPropTypes } from "vue";

import { omit } from "lodash";

import { propsFactory } from "@utils";

import { getComponentLibraryViewHeaderProps } from "./ComponentLibraryViewHeader";
import ComponentLibraryViewHeader from "./ComponentLibraryViewHeader/ComponentLibraryViewHeader.vue";
import ComponentLibraryViewTable from "./ComponentLibraryViewTable/ComponentLibraryViewTable.vue";
import { getComponentLibraryViewTableProps } from "./ComponentLibraryViewTable/index.ts";

export const getProps = propsFactory({
  ...omit(getComponentLibraryViewHeaderProps({})),
  ...omit(getComponentLibraryViewTableProps({})),
});
export type Props = ExtractPropTypes<ReturnType<typeof getProps>>;
</script>

<script setup lang="ts">
const props = defineProps(getProps());
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.component-library-view {
  display: flex;
  flex-direction: column;
  gap: 12px;

  &__description-wrapper {
    width: 100%;
    padding: 8px 16px;

    background-color: var(--app-color-background-dark);
    border-radius: 8px;
    box-shadow: 0 0 2px 0 var(--app-color-brown-norm);
  }

  &__description {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  &__description-header {
    @include mixins.h2;

    color: var(--app-color-brown-norm);
  }

  &__description-text {
    @include mixins.body-regular;
  }

  &__info {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
}
</style>
