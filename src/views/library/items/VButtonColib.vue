<template>
  <div class="v-button-colib">
    <ComponentLibraryView
      component-description="          Кнопка для выполнения действия или перехода на другую страницу. По
          умолчанию компонент использует тег <code>button</code>. Если передать
          <code>href</code>, компонент использует <code>a</code>."
      component-name="VButton"
      :properties-list="response"
    >
      <template #info
        ><ComponentLibraryViewInfo name="Режимы"
          ><p>Задается свойством <code>mode</code>.</p>
          <ul>
            <li>
              • <code>button</code> — <code>VButton</code> рендерится в
              <code>button</code>. Cоздаёт кликабельную кнопку, которая может
              быть использована в формах или в любом другом месте документа,
              который требует простой, стандартной кнопки.
              <span
                >Этот режим используется по умолчанию и указывать его при
                использовании компонента необязательно.</span
              >
            </li>
            <li>
              • <code>link</code> — режим при котором компонент
              <code>VButton</code> принимает тип ссылки с тегом <code>a</code>.
              Режим можно применить, если ссылка должна быть оформлена в виде
              кнопки.
            </li>
            <li>
              • <code>div</code> — режим при компонент
              <code>VButton</code> рендерится в <code>div</code>. Подходит когда
              нужен блочный контейнер, но без семантики кнопки или ссылки.
              Например, кликабельная область-обёртка или декоративный блок.
            </li>
            <li>
              • <code>span</code> — режим при компонент
              <code>VButton</code> рендерится в <code>span</code>. Используется
              когда нужна строчная вставка без кнопочных/ссылочных атрибутов, но
              с сохранением визуального стиля <code>LinkButton</code>. Например,
              инлайновый элемент текста с оформлением кнопки.
            </li>
          </ul> </ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Варианты стилистики">
          Задается с помощью пропса <code>variation</code>.
          <div class="v-button-colib__visual-block">
            <div class="v-button-colib__visual-block-row">
              <div class="v-button-colib__visual-block-cell">
                <VButton>Кнопка</VButton>
              </div>
              <div class="v-button-colib__visual-block-cell">
                Стандартный
                <p>
                  <code>&lt;VButton&gt;Кнопка&lt;/VButton&gt;</code> или
                  <code
                    >&lt;VButton
                    variation="primary"&gt;Кнопка&lt;/VButton&gt;</code
                  >
                </p>
              </div>
            </div>
            <div class="v-button-colib__visual-block-row">
              <div class="v-button-colib__visual-block-cell">
                <VButton variation="accent">Кнопка</VButton>
              </div>
              <div class="v-button-colib__visual-block-cell">
                Акцентный
                <p>
                  <code
                    >&lt;VButton
                    variation="accent"&gt;Кнопка&lt;/VButton&gt;</code
                  >
                </p>
              </div>
            </div>
            <div class="v-button-colib__visual-block-row">
              <div class="v-button-colib__visual-block-cell">
                <VButton variation="supporting">Кнопка</VButton>
              </div>
              <div class="v-button-colib__visual-block-cell">
                Побочный
                <p>
                  <code
                    >&lt;VButton
                    variation="supporting"&gt;Кнопка&lt;/VButton&gt;</code
                  >
                </p>
              </div>
            </div>
          </div></ComponentLibraryViewInfo
        ></template
      >
    </ComponentLibraryView>
  </div>
</template>

<script lang="ts"></script>

<script setup lang="ts">
import ComponentLibraryView from "@components/ComponentLibraryView/ComponentLibraryView.vue";
import ComponentLibraryViewInfo from "@components/ComponentLibraryView/ComponentLibraryViewInfo/ComponentLibraryViewInfo.vue";
import VButton from "@components/buttons/VButton/VButton.vue";

const response = [
  {
    mode: "<code>'button' | 'link' | 'div' | 'span'</code><p>Режим отображения кнопки.</p><div><b>По умолчанию:</b> <code>button</code></div>",
  },
  {
    size: "<code>'large' | 'middle' | 'small' </code><p>Размер кнопки.</p><div><b>По умолчанию:</b> <code>large</code></div>",
  },
  {
    variation:
      "<code>'accent' | 'primary' | 'supporting' </code><p>Вариант стилистики кнопки.</p><div><b>По умолчанию:</b> <code>primary</code></div>",
  },
];
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.v-button-colib {
  &__visual-block {
    display: flex;
    flex-direction: column;

    padding-top: 12px;
  }

  &__visual-block-row {
    display: flex;
    gap: 4px;

    padding-block: 12px;

    &:not(:last-child) {
      border-bottom: 1px solid var(--app-color-primary-dark);
    }

    @include mixins.md-max {
      flex-direction: column;
    }
  }

  &__visual-block-cell {
    align-self: anchor-center;

    @include mixins.md-max {
      align-self: start;
    }
  }
}
</style>
