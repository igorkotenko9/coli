<template>
  <div class="top-navbar">
    <div class="top-navbar__content">
      <div class="top-navbar__block top-navbar__left">
        <TopNavbarLogo class="top-navbar__logo-image" />
        <IconButton
          class="top-navbar__mobile-menu-button"
          icon-name="linear-list"
          :is-active="isShowMobileMenu"
          @click="mobileMenuButtonHandler"
        />
      </div>

      <div class="top-navbar__block top-navbar__center">
        <TopNavbarMenu
          class="top-navbar__menu-item"
          :is-show-mobile-menu="isShowMobileMenu"
          :navbar-menu-data="navbarData?.navbarMenuData"
          @update:is-show-mobile-menu="mobileMenuButtonHandler"
        />
      </div>

      <div class="top-navbar__block top-navbar__right">
        <IconButton
          class="top-navbar__open-search-button"
          icon-name="magnifier-input"
          :is-active="isShowSearch"
          @click="showSearchFieldButtonHandler"
        />
        <VButton
          v-if="screenWidth >= 576"
          icon-name="person"
          size="middle"
          @click="authorizationButtonHandler"
          >Войти</VButton
        >
        <IconButton
          v-else
          class="top-navbar__auth-icon-button"
          icon-name="person"
          :is-active="isOpenAuthorizationModal"
          @click="authorizationButtonHandler"
        />
      </div>
    </div>

    <Transition>
      <div v-if="isShowSearch" class="top-navbar__search">
        <VTextField
          class="top-navbar__search-field"
          inputmode="search"
          placeholder="Введите запрос"
          type="search"
        />
      </div>
    </Transition>
  </div>
  <AuthorizationModal v-model:is-open="isOpenAuthorizationModal" />
</template>

<script lang="ts">
import { type ExtractPropTypes } from "vue";

import { useAxios } from "@hooks/useAxios";
import { propsFactory } from "@utils";

import IconButton from "@components/buttons/IconButton/IconButton.vue";
import VTextField from "@fields/VTextField/VTextField.vue";

import TopNavbarMenu from "./components/TopNavbarMenu/TopNavbarMenu.vue";
import { type TopNavbarMenuItem } from "./components/TopNavbarMenu/index.ts";

export const getProps = propsFactory({});
export type Props = ExtractPropTypes<ReturnType<typeof getProps>>;

export type NavbarData = {
  navbarMenuData: TopNavbarMenuItem[];
};
</script>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

import VButton from "@components/buttons/VButton/VButton.vue";
import AuthorizationModal from "@components/modals/AuthorizationModal/AuthorizationModal.vue";

import TopNavbarLogo from "./components/TopNavbarLogo/TopNavbarLogo.vue";

defineProps(getProps());

const isOpenAuthorizationModal = ref<boolean>(false);
const isShowMobileMenu = ref<boolean>(false);
const isShowSearch = ref<boolean>(false);
const screenWidth = ref(screen.width);

const authorizationButtonHandler = () => {
  isOpenAuthorizationModal.value = true;
};

const mobileMenuButtonHandler = () => {
  isShowMobileMenu.value = !isShowMobileMenu.value;
};

const handleResize = () => {
  screenWidth.value = window.innerWidth;
};

const navbarData = ref<NavbarData>();

const navbarTestData = {
  navbarMenuData: [
    {
      id: "1",
      text: "tColibUI",
      to: "/library",
    },
    {
      id: "2",
      text: "tНовости",
      to: "/news",
    },
    {
      id: "3",
      text: "tРаздел 2",
      to: "/section2",
    },
    {
      id: "4",
      text: "tРаздел 4",
      to: "/section4",
      dropdownItems: [
        { id: "41", text: "Раздел 4.1", to: "/section4/section4-1" },
        { id: "42", text: "Раздел 4.2", to: "/section4/section4-2" },
      ],
    },
  ],
};

const getContent = async () => {
  const { execute, data } = useAxios<{
    navbarMenuData: TopNavbarMenuItem[];
  }>(`/responses/navbarTestData.json`, {
    method: "GET",
  });

  await execute();

  navbarData.value = data.value
    ? { navbarMenuData: data.value.navbarMenuData }
    : navbarTestData;
};

const showSearchFieldButtonHandler = () => {
  isShowSearch.value = !isShowSearch.value;
};

onMounted(() => {
  window.addEventListener("resize", handleResize);
});

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
});

getContent();
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.top-navbar {
  --menu-item-color: var(--app-color-primary-norm);
  background-color: var(--app-color-background-dark);

  &__left {
    display: flex;
    gap: 8px;
  }

  &__logo-image {
    padding-block: 12px;
    padding-inline: 18px;

    @include mixins.lg-max {
      padding-block: 6px;
      padding-inline: 9px;
    }

    @include mixins.sm-max {
      padding: 2px;
    }
  }

  &__auth-icon-button {
    padding: 4px;
  }

  &__content {
    display: flex;
    justify-content: space-between;
  }

  &__mobile-menu-button {
    justify-content: center;
    align-items: center;
    align-self: center;

    padding: 4px;

    @include mixins.lg-min {
      display: none;
    }
  }

  &__right {
    display: flex;
    gap: 12px;
    align-items: center;

    padding-inline: 32px;

    @include mixins.lg-max {
      padding-inline: 16px;
    }

    @include mixins.sm-max {
      padding-inline: 4px;
    }
  }

  &__open-search-button {
    justify-content: center;
    align-items: center;

    padding: 4px;
  }

  &__search {
    position: absolute;

    display: flex;
    gap: 8px;
    justify-content: center;

    width: 100%;
    padding-block: 12px;
    padding-inline: 12px;

    background-color: var(--app-color-primary-norm);
    box-shadow: 0 6px 6px -6px var(--app-color-primary-norm);
  }

  &__search-field {
    width: 50%;
    min-width: 350px;
  }

  box-shadow: 0 0 6px 0 var(--app-color-brown-light);
}

.v-enter-from,
.v-leave-to {
  transform: translateX(-100%);
}

.v-enter-to,
.v-leave-from {
  transform: translateX(0);
}

.v-enter-active,
.v-leave-active {
  transition: transform 0.5s ease-in-out;
}
</style>
