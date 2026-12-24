<template>
  <div class="component-library-view-table">
    <div class="component-library-view-table__name">Свойства и методы</div>
    <div class="component-library-view-table__table-wrapper">
      <div class="component-library-view-table__table">
        <div
          class="component-library-view-table__tableline component-library-view-table__headline"
        >
          <div
            class="component-library-view-table__cell component-library-view-table__property"
          >
            Свойство
          </div>
          <div
            class="component-library-view-table__cell component-library-view-table__description"
          >
            Описание
          </div>
        </div>
        <div
          v-for="(item, index) in props.propertiesList"
          :key="Object.keys(item)[0] ?? index"
          class="component-library-view-table__tableline"
        >
          <div
            class="component-library-view-table__cell component-library-view-table__property"
          >
            <code>{{ Object.keys(item)[0] }}</code>
          </div>
          <div
            v-html="item[Object.keys(item)[0]!]"
            class="component-library-view-table__cell component-library-view-table__description"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { type ExtractPropTypes, type PropType } from "vue";

import { propsFactory } from "@utils";

export type PropertiesList = Record<string, string | undefined>[];

export const getProps = propsFactory({
  propertiesList: {
    type: Array as PropType<PropertiesList>,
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

.component-library-view-table {
  display: flex;
  flex-direction: column;
  gap: 6px;

  padding: 8px 16px;

  background-color: var(--app-color-white);
  border-radius: 8px;
  box-shadow: 0 0 2px 0 var(--app-color-brown-norm);

  &__name {
    @include mixins.h2;
    color: var(--app-color-brown-norm);
  }

  &__table-wrapper {
    @include mixins.lg-max {
      overflow: scroll;
    }
  }

  &__table {
    display: flex;
    flex-direction: column;

    @include mixins.lg-max {
      min-width: 1000px;
    }
  }

  &__tableline {
    display: flex;

    border-bottom: 1px solid var(--app-color-primary-dark);
    border-right: 1px solid var(--app-color-primary-dark);
    border-left: 1px solid var(--app-color-primary-dark);

    &:last-child {
      border-radius: 0 0 7px 7px;
    }
  }

  &__headline {
    border: 1px solid var(--app-color-primary-dark);

    color: var(--app-color-white);

    background-color: var(--app-color-primary-norm);
    border-radius: 7px 7px 0 0;
  }

  &__cell {
    padding: 8px;
  }

  &__property {
    flex-basis: 20%;
    flex-grow: 0;
    flex-shrink: 0;
    place-content: center;

    border-right: 1px solid var(--app-color-primary-dark);

    @include mixins.lg-max {
      overflow: scroll;
    }
  }

  &__description {
    flex-basis: 80%;
    flex-grow: 0;
    flex-shrink: 0;

    overflow-wrap: anywhere;
  }
}
</style>
