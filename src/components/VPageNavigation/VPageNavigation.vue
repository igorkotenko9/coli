<template>
  <div class="v-page-navigation">
    <div class="v-page-navigation__wrapper v-page-navigation__wrapper--desktop">
      <VTitle class="v-page-navigation__title" variation="h3">
        {{ props.menuName }}</VTitle
      >
      <div class="v-page-navigation__items-block">
        <CustomScrollbar always size="sm" :gap="0">
          <template v-if="isNavigationGroup">
            <template v-for="group in navigationGroup" :key="group.id">
              <div class="v-page-navigation__items">
                <VTitle
                  class="v-page-navigation__block-title"
                  variation="subtitle-3"
                  >{{ group.name }}</VTitle
                >
                <PageNavigationItem
                  v-for="item in group.list"
                  :key="item.id"
                  class="v-page-navigation__item"
                  :is-active="props.activeItem === item.to"
                  :item-data="item"
                />
              </div>
            </template>
          </template>
          <template v-else>
            <PageNavigationItem
              v-for="item in navigationList"
              :key="item.id"
              class="v-page-navigation__item"
              :is-active="props.activeItem === item.to"
              :item-data="item"
            />
          </template>
        </CustomScrollbar>
      </div>
    </div>
    <div class="v-page-navigation__mobile">
      <Teleport to="#overlays" :disabled="!isActiveMobileNav">
        <VTransition animation-name="fade">
          <div
            v-if="isActiveMobileNav"
            class="v-page-navigation__backdrop-mobile"
          />
        </VTransition>
        <Transition name="v-page-navigation__content-mobile-"
          ><div
            v-if="isActiveMobileNav"
            class="v-page-navigation__content-mobile"
            @click.self="backdropClickHandler"
          >
            <div
              class="v-page-navigation__wrapper v-page-navigation__wrapper--mobile"
            >
              <div class="v-page-navigation__mobile-header">
                <VTitle class="v-page-navigation__title" variation="h3">
                  {{ props.menuName }}</VTitle
                >
                <IconButton
                  class="v-page-navigation__close-button"
                  icon-name="cancel"
                  @click="closeMobileNavigation"
                />
              </div>

              <div class="v-page-navigation__items-block">
                <CustomScrollbar always size="sm" :gap="0">
                  <template v-if="isNavigationGroup">
                    <template v-for="group in navigationGroup" :key="group.id">
                      <div class="v-page-navigation__items">
                        <VTitle
                          class="v-page-navigation__block-title"
                          variation="subtitle-3"
                          >{{ group.name }}</VTitle
                        >
                        <PageNavigationItem
                          v-for="item in group.list"
                          :key="item.id"
                          class="v-page-navigation__item"
                          :is-active="props.activeItem === item.to"
                          :item-data="item"
                        />
                      </div>
                    </template>
                  </template>
                  <template v-else>
                    <PageNavigationItem
                      v-for="item in navigationList"
                      :key="item.id"
                      class="v-page-navigation__item"
                      :is-active="props.activeItem === item.to"
                      :item-data="item"
                    />
                  </template>
                </CustomScrollbar>
              </div>
            </div>
          </div>
        </Transition>
      </Teleport>
    </div>
    <IconButton
      class="v-page-navigation__button"
      icon-name="linear-list"
      :is-active="isActiveMobileNav"
      @click="isActiveMobileNav = !isActiveMobileNav"
    />
  </div>
</template>

<script lang="ts">
import {
  type ExtractPropTypes,
  type PropType,
  computed,
  ref,
  watch,
} from "vue";

import { useScrollLock } from "@vueuse/core";

import { propsFactory } from "@utils";

import VTitle from "@components/VTitle/VTitle.vue";
import VTransition from "@components/animations/VTransition/VTransition.vue";
import IconButton from "@components/buttons/IconButton/IconButton.vue";
import CustomScrollbar from "@components/scroll/CustomScrollbar/CustomScrollbar.vue";

import { type PageNavigationItemData } from "./components/PageNavigationItem";
import PageNavigationItem from "./components/PageNavigationItem/PageNavigationItem.vue";

export type PageNavigationGroupData = {
  id: string;
  list: PageNavigationItemData[];
  name: string;
}[];

type PageNavigationData = PageNavigationGroupData | PageNavigationItemData[];

export const getProps = propsFactory({
  activeItem: {
    type: String,
  },
  navigationData: { type: Object as PropType<PageNavigationData> },
  menuName: String,
});
export type Props = ExtractPropTypes<ReturnType<typeof getProps>>;
</script>

<script setup lang="ts">
const props = defineProps(getProps());

const isActiveMobileNav = ref(false);

const body = ref<HTMLElement | null>(document.body);

const isLocked = useScrollLock(body);

const isNavigationGroup = computed(() => {
  const data = props.navigationData;
  if (!data || !Array.isArray(data) || data.length === 0) return false;
  const first = data[0];
  return first != null && "list" in first;
});

const navigationGroup = computed(() =>
  isNavigationGroup.value
    ? (props.navigationData as PageNavigationGroupData)
    : null,
);

const navigationList = computed(() =>
  isNavigationGroup.value
    ? null
    : (props.navigationData as PageNavigationItemData[]),
);

function closeMobileNavigation() {
  setTimeout(() => {
    isActiveMobileNav.value = false;
  }, 100);
}

function backdropClickHandler() {
  closeMobileNavigation();
}

watch(isActiveMobileNav, () => {
  isLocked.value = isActiveMobileNav.value;
});

watch(
  () => props.activeItem,
  () => {
    closeMobileNavigation();
  },
);
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;
@use "@style/variables" as vars;

.v-page-navigation {
  position: relative;

  display: contents;

  &__wrapper {
    display: flex;
    flex-direction: column;
    gap: 18px;

    min-width: 300px;
    max-width: 300px;
    padding: 8px 16px;

    background-color: var(--app-color-white);
    border-radius: 8px;
    box-shadow: 0 0 2px 0 var(--app-color-brown-norm);

    @include mixins.xxl-max {
      min-width: 225px;
      max-width: 225px;
    }

    &--desktop {
      position: sticky;
      top: 106px;

      height: calc(100vh - 106px - 32px);

      @include mixins.lg-max {
        display: none;
      }
    }

    &--mobile {
      position: fixed;
      inset: 0;
      z-index: vars.$z-index-modal;

      border-right: 1px solid var(--app-color-primary-norm);

      border-radius: 0;
      box-shadow: none;
    }
  }

  &__mobile-header {
    display: flex;
    justify-content: space-between;
    justify-items: center;
  }

  &__title {
    color: var(--app-color-brown-norm);
  }

  &__close-button {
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

  &__block-title {
    color: var(--app-color-primary-norm);
  }

  &__items {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  &__items-block {
    display: flex;
    flex-direction: column;
    gap: 16px;

    overflow: auto;
  }

  &__button {
    position: fixed;
    left: 3px;

    @include mixins.lg-min {
      display: none;
    }
  }

  &__mobile {
    @include mixins.lg-min {
      display: none;
    }
  }

  &__backdrop-mobile {
    position: fixed;
    inset: 0;
    z-index: vars.$z-index-overlay;

    background-color: rgb(196 196 180 / 0.6);

    &--hidden {
      display: none;
    }
  }

  &__content-mobile {
    position: fixed;
    inset: 0;
    z-index: 10003;

    background-color: transparent;
    overflow: auto;

    &--sm {
      --icon-close-size: 20px;
    }

    &--enter-from,
    &--leave-to {
      transform: translateX(-100%);
    }

    &--enter-to,
    &--leave-from {
      transform: translateX(0);
    }

    &--enter-active,
    &--leave-active {
      transition: transform 0.3s ease-out;
    }
  }
}
</style>
