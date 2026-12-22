<template>
  <LinkButton
    class="icon-button"
    :class="[buttonVariationClass, { 'icon-button--active': isActive }]"
    :button-type="props.buttonType"
    :download="download"
    :mode="mode"
  >
    <VIcon
      class="icon-button__icon"
      :class="[iconVariationClass]"
      :icon-name="props.iconName"
    />
    <slot name="dropdown" />
  </LinkButton>
</template>

<script lang="ts">
import { type ExtractPropTypes, type PropType } from "vue";

import { propsFactory } from "@utils";

import { type ButtonTypes, type LinkButtonModes } from "@components/LinkButton";
import { type VIconIconsNames } from "@components/VIcon";
export type VariationButton = "circle" | "primary" | "simplified";

export const getIconButtonProps = propsFactory({
  mode: {
    type: String as PropType<LinkButtonModes>,
    required: false,
    default: "button",
  },
  variation: {
    type: String as PropType<VariationButton>,
    required: false,
    default: "primary",
  },
  buttonType: {
    type: String as PropType<ButtonTypes>,
    required: false,
    default: "button",
  },
  iconName: {
    type: String as PropType<VIconIconsNames>,
    required: true,
    default: "close",
  },
  isActive: {
    type: Boolean,
  },
  download: {
    type: Boolean,
    default: false,
  },
});

export type Props = ExtractPropTypes<ReturnType<typeof getIconButtonProps>>;
</script>

<script setup lang="ts">
import { computed } from "vue";

import LinkButton from "@components/LinkButton";
import VIcon from "@components/VIcon";

const props = defineProps({
  ...getIconButtonProps(),
});

const buttonVariationClass = computed(() => `icon-button--${props.variation}`);

const iconVariationClass = computed(
  () => `icon-button__icon--${props.variation}`,
);
</script>

<style scoped lang="scss">
.icon-button {
  --icon-size: var(--icon-button-icon-size, 24px);
  --icon-background-color: transparent;

  display: flex;

  background-color: var(--icon-background-color);
  border-radius: 4px;

  transition-duration: 0.5s;

  &__icon {
    display: var(--icon-display);

    width: var(--icon-size);
    height: var(--icon-size);

    color: var(--icon-color, var(--app-color-brown-light));
  }

  &--primary {
    --icon-color: var(--app-color-primary-norm);

    &:hover {
      --icon-color: var(--app-color-primary-light);
      --icon-background-color: var(--app-color-primary-dark);
    }

    &:active {
      --icon-color: var(--app-color-primary-dark);
      --icon-background-color: var(--app-color-primary-light);
    }

    &:disabled {
      --icon-color: var(--app-color-brown-light);
    }
  }

  &--simplified {
    --icon-color: var(--app-color-brow-norm);
  }

  &--active {
    --icon-color: var(--app-color-primary-light);
    --icon-background-color: var(--app-color-secondary-norm);
  }

  &--circle {
    border-radius: 50%;

    &:hover {
      --icon-color: var(--app-color-secondary-text);
      --icon-background-color: var(--app-color-brown-pale);
    }

    &:active {
      --icon-color: var(--app-color-primary-dark);
      --icon-background-color: var(--app-color-secondary-light);
    }

    &:disabled {
      --icon-color: var(--app-color-brown-light);
    }
  }
}
</style>
