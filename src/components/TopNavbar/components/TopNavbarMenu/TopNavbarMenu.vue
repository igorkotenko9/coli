<template>
  <div v-if="!props.isShowMobileMenu" class="top-navbar-menu__item-wrapper">
    <div
      v-for="item in props.navbarMenuData"
      :key="item.id"
      class="top-navbar-menu__item"
      :class="{
        'top-navbar__menu-item--no-dropdown': hasEmptyDropdownMenu(item),
      }"
    >
      <TopNavbarItem :text="item.text" :to="item.to" /><TopNavbarItemDropdown
        v-if="item.dropdownItems"
        :items="item.dropdownItems"
      />
    </div>
  </div>
  <Teleport to="#overlays">
    <VTransition animation-name="fade">
      <div
        v-if="proxiedIsOpen"
        class="top-navbar-menu__backdrop-mobile"
        @click="closeMobileMenu"
      />
    </VTransition>
    <Transition name="slide-mobile">
      <div v-if="proxiedIsOpen" class="top-navbar-menu__mobile-menu">
        <div class="top-navbar-menu__mobile-header">
          <VTitle class="top-navbar-menu__mobile-name" variation="h3"
            >Главное меню</VTitle
          >
          <IconButton
            class="top-navbar-menu__mobile-button"
            icon-name="cancel"
            @click="closeMobileMenu"
          />
        </div>
        <div
          v-for="itemMobile in props.navbarMenuData"
          :key="itemMobile.id"
          class="top-navbar-menu__mobile-item"
          :class="{
            'top-navbar__menu-item--no-dropdown':
              hasEmptyDropdownMenu(itemMobile),
          }"
        >
          <TopNavbarItem
            :text="itemMobile.text"
            :to="itemMobile.to"
            @click="closeMobileMenu"
          /><TopNavbarItemDropdown
            v-if="itemMobile.dropdownItems"
            :items="itemMobile.dropdownItems"
          />
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script lang="ts">
import { type ExtractPropTypes, type PropType } from "vue";

import { useScrollLock, useVModel } from "@vueuse/core";

import { propsFactory } from "@utils";

import VTitle from "@components/VTitle/VTitle.vue";
import VTransition from "@components/animations/VTransition/VTransition.vue";
import IconButton from "@components/buttons/IconButton/IconButton.vue";

import TopNavbarItem from "../TopNavbarItem/TopNavbarItem.vue";
import TopNavbarItemDropdown from "../TopNavbarItemDropdown/TopNavbarItemDropdown.vue";
import { type TopNavbarItemDropdownMenuItem } from "../TopNavbarItemDropdown/index.ts";

export type NavbarMenuItem = {
  dropdownItems?: TopNavbarItemDropdownMenuItem[];
  id: string;
  text: string;
  to: string;
};

export const getProps = propsFactory({
  isShowMobileMenu: {
    type: Boolean,
    default: false,
  },
  navbarMenuData: {
    type: Array as PropType<NavbarMenuItem[]>,
  },
});
export type Props = ExtractPropTypes<ReturnType<typeof getProps>>;
</script>

<script setup lang="ts">
import { ref, watch } from "vue";
const props = defineProps(getProps());

const emit = defineEmits<{
  "update:isShowMobileMenu": [data: boolean];
}>();

const body = ref<HTMLElement | null>(document.body);

const isLocked = useScrollLock(body);

const proxiedIsOpen = useVModel(props, "isShowMobileMenu", emit);

function hasEmptyDropdownMenu(item: NavbarMenuItem) {
  return !item.dropdownItems;
}

function closeMobileMenu() {
  proxiedIsOpen.value = false;
}

watch(
  () => props.isShowMobileMenu,
  () => {
    isLocked.value = props.isShowMobileMenu;
  },
);
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;
@use "@style/variables" as vars;

.top-navbar-menu {
  &__item-wrapper {
    display: flex;
    gap: 36px;

    height: -webkit-fill-available;

    @include mixins.lg-max {
      display: none;
    }
  }

  &__item {
    display: flex;
    gap: 8px;
    align-self: center;

    height: fit-content;

    &--no-dropdown {
      padding-right: 32px;
    }
  }

  &__mobile-menu {
    position: fixed;
    right: 0;
    left: 0;
    z-index: vars.$z-index-modal;

    display: flex;
    flex-direction: column;
    gap: 18px;

    width: 50%;
    min-width: 225px;
    height: 100vh;
    padding: 8px 16px;
    border-right: 1px solid var(--app-color-primary-norm);

    background-color: var(--app-color-white);
    overflow-y: auto;
  }

  &__mobile-header {
    display: flex;
    justify-content: space-between;
    justify-items: center;
  }

  &__mobile-name {
    color: var(--app-color-brown-norm);
  }

  &__mobile-button {
    --icon-color: var(--app-color-brown-norm);
    padding: 1px;

    &:hover {
      --icon-color: var(--app-color-brown-light);
      --icon-background-color: var(--app-color-brown-dark);
    }

    &:active {
      --icon-color: var(--app-color-brown-medium);
      --icon-background-color: var(--app-color-brown-ultrapale);
    }
  }

  &__mobile-item {
    display: flex;
  }

  &__backdrop-mobile {
    position: fixed;
    inset: 0;
    z-index: vars.$z-index-overlay;

    background-color: rgb(196 196 180 / 0.6);
  }
}

.slide-mobile-enter-active,
.slide-mobile-leave-active {
  transition: transform 0.3s ease-out;
}

.slide-mobile-enter-from,
.slide-mobile-leave-to {
  transform: translateX(-100%);
}

.slide-mobile-enter-to,
.slide-mobile-leave-from {
  transform: translateX(0);
}
</style>
