<template>
  <div class="icon-button-colib">
    <ComponentLibraryView
      component-description="          Кнопка в виде иконки. По
          умолчанию компонент использует тег <code>button</code>. Если передать
          <code>href</code>, компонент использует <code>a</code>."
      component-name="IconButton"
      :properties-list="response"
    >
      <template #info
        ><ComponentLibraryViewInfo name="Режимы"
          ><p>Задается свойством <code>mode</code>.</p>
          <ul>
            <li>
              • <code>button</code> — <code>IconButton</code> рендерится в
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
              <code>IconButton</code> принимает тип ссылки с тегом
              <code>a</code>. Режим можно применить, если ссылка должна быть
              оформлена в виде кнопки.
            </li>
            <li>
              • <code>div</code> — режим при компонент
              <code>IconButton</code> рендерится в <code>div</code>. Подходит
              когда нужен блочный контейнер, но без семантики кнопки или ссылки.
              Например, кликабельная область-обёртка или декоративный блок.
            </li>
            <li>
              • <code>span</code> — режим при компонент
              <code>IconButton</code> рендерится в <code>span</code>.
              Используется когда нужна строчная вставка без кнопочных/ссылочных
              атрибутов, но с сохранением визуального стиля
              <code>LinkButton</code>. Например, инлайновый элемент текста с
              оформлением кнопки.
            </li>
          </ul> </ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Варианты стилистики">
          Задается с помощью пропса <code>variation</code>.
          <div class="icon-button-colib__visual-block">
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton icon-name="copy" />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                Основной
                <p>
                  <code>&lt;IconButton icon-name="copy" /&gt;</code> или
                  <code
                    >&lt;IconButton icon-name="copy"
                    variation="primary"/&gt;</code
                  >
                </p>
              </div>
            </div>
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton icon-name="alert" variation="circle" />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                Скругленный
                <p>
                  <code
                    >&lt;IconButton icon-name="alert" variation="circle"
                    /&gt;</code
                  >
                </p>
              </div>
            </div>
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton icon-name="reset-filters" variation="simplified" />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                Упрощенный
                <p>
                  <code
                    >&lt;IconButton icon-name="reset-filters"
                    variation="simplified"/&gt;</code
                  >
                </p>
              </div>
            </div>
          </div></ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Тип кнопки">
          Задается с помощью пропса <code>type</code>.
          <div class="icon-button-colib__visual-block">
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton
                  icon-name="plus"
                  @click="exampleButtonTypeHandler"
                />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                <div>Функция счетчика: {{ exampleButtonTypeValue }}</div>

                <p>
                  <code
                    >&lt;IconButton @click="exampleButtonTypeHandler"/&gt;</code
                  >
                </p>

                <p><code>const exampleButtonTypeValue = ref(0);</code></p>

                <p>
                  <code
                    >function exampleButtonTypeHandler() {
                    exampleButtonTypeValue.value++; }</code
                  >
                </p>
              </div>
            </div>
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <VForm
                  class="icon-button-colib__visual-block-form"
                  @submit="submitFormExample"
                  ><VTextField
                    v-model="exampleFormSubmitValue1"
                    placeholder="Введите значение"
                    :clearable="false" /><VTextField
                    v-model="exampleFormSubmitValue2"
                    placeholder="Введите значение"
                    :clearable="false" /><IconButton
                    class="icon-button-colib__form-button"
                    icon-name="save"
                    type="submit"
                /></VForm>
              </div>
              <div class="icon-button-colib__visual-block-cell">
                Отправка формы
                <p>
                  <code>
                    &lt;VForm class="icon-button-colib__visual-block-form"
                    @submit="submitFormExample" &gt;<br />...<br />&lt;IconButton
                    class="icon-button-colib__form-button" icon-name="save"
                    type="submit"/&gt;<br />...<br />&lt;/VForm &gt;</code
                  >
                </p>
              </div>
            </div>
          </div></ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Иконка кнопки"
          >Задается с помощью свойства <code>iconName</code>
          <div class="icon-button-colib__visual-block">
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton icon-name="calculation" />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                <p>
                  <code>&lt;IconButton icon-name="calculation" /&gt;</code>
                </p>
              </div>
            </div>
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton icon-name="notification" />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                <p>
                  <code>&lt;IconButton icon-name="notification" /&gt;</code>
                </p>
              </div>
            </div>
          </div></ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Отображение загрузки"
          >Задается с помощью свойства <code>isLoading</code>
          <div class="icon-button-colib__visual-block">
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton :is-loading="true">Кнопка</IconButton>
              </div>
              <div class="icon-button-colib__visual-block-cell">
                <p>
                  <code
                    >&lt;VButton
                    :is-loading="true"&gt;Кнопка&lt;/VButton&gt;</code
                  >
                </p>
              </div>
            </div>
          </div></ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Состояние блокировки"
          >Задается с помощью свойства <code>disabled</code>
          <div class="icon-button-colib__visual-block">
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton disabled icon-name="file" />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                <p>
                  <code>&lt;IconButton disabled icon-name="file" /&gt;</code>
                </p>
              </div>
            </div>
          </div></ComponentLibraryViewInfo
        ><ComponentLibraryViewInfo name="Активность кнопки"
          >Свойство нужно, если кнопка активирует какой-либо элемент. В таком
          случае кнопка подсвечивается. Задается с помощью свойства
          <code>isActive</code>
          <div class="icon-button-colib__visual-block">
            <div class="icon-button-colib__visual-block-row">
              <div class="icon-button-colib__visual-block-cell">
                <IconButton
                  icon-name="filter"
                  :is-active="isActiveIconButton"
                  @click="isActiveButtonHandler"
                />
              </div>
              <div class="icon-button-colib__visual-block-cell">
                <p>
                  <code
                    >&lt;IconButton :is-active="<span>{{
                      isActiveIconButton
                    }}</span
                    >" icon-name="filter" /&gt;</code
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
import { ref } from "vue";

import ComponentLibraryView from "@components/ComponentLibraryView/ComponentLibraryView.vue";
import ComponentLibraryViewInfo from "@components/ComponentLibraryView/ComponentLibraryViewInfo/ComponentLibraryViewInfo.vue";
import VForm from "@components/VForm/VForm.vue";
import IconButton from "@components/buttons/IconButton/IconButton.vue";
import VTextField from "@fields/VTextField/VTextField.vue";

const response = [
  {
    mode: "<code>'button' | 'link' | 'div' | 'span'</code><p>Режим отображения кнопки.</p><div><b>По умолчанию:</b> <code>button</code></div>",
  },
  {
    variation:
      "<code>'circle' | 'primary' | 'simplified' </code><p>Вариант стилистики кнопки.</p><div><b>По умолчанию:</b> <code>primary</code></div>",
  },
  {
    type: "<code>'button' | 'submit'</code><p>Вариант поведения/назначения кнопки. <code>button</code> - стандартная кнопка, <code>submit</code> - кнопка для подтверждения и отправки формы</p><div><b>По умолчанию:</b> <code>button</code></b></div>",
  },
  {
    iconName:
      "<code>'accept' | 'alert-mark-small' | 'alert-mark' | 'alert' | 'arrow-back' | 'arrow-down-1' | 'arrow-down-2' | 'arrow-down-3' | 'arrow-down' | 'arrow-left' | 'arrow-not-solid-tip' | 'arrow-right' | 'arrow-rude-tail' | 'arrow' | 'attach' | 'bell' | 'book' | 'bookmark' | 'calculation' | 'calendar' | 'cancel' | 'checkbox-checked' | 'checkbox-indeterminate' | 'checkbox-unchecked' | 'checklist' | 'circle-arrow' | 'circle-question' | 'clip' | 'clock' | 'close' | 'copy' | 'document-download' | 'download-bold' | 'download' | 'editing' | 'example' | 'excel-upload' | 'eye' | 'file-download' | 'file' | 'filter' | 'grid-layout-2' | 'grid-layout' | 'info-mark-round' | 'letter' | 'linear-list' | 'logout' | 'magnifier-input' | 'magnifier' | 'message2' | 'message3' | 'minus' | 'monitor' | 'notification' | 'off-eye' | 'organizations' | 'person' | 'plus' | 'question-mark-box' | 'question-mark' | 'reset-filters' | 'save' | 'settings' | 'speechbuble' | 'trash' | 'user' | 'vertical-diagram'</code><p>Вариант иконки кнопки.</p><div><b>По умолчанию:</b> значение отсутсвует</b></div>",
  },
  {
    isLoading:
      "<code>true | false</code><p>Отображение колеса загрузки.</p><div><b>По умолчанию: </b><code>false</code></div>",
  },
  {
    disabled:
      "<code>true | false</code><p>Неактивное состояние для кнопки.</p><div><b>По умолчанию: </b><code>false</code></div>",
  },
  {
    isActive:
      "<code>true | false</code><p>Состояние активированности кнопки.</p><div><b>По умолчанию: </b><code>false</code></div>",
  },
  {
    download:
      "<code>true | false</code><p>Назначение возможности загрузки для кнопки.</p><div><b>По умолчанию: </b><code>false</code></div>",
  },
];

const exampleButtonTypeValue = ref(0);
const exampleFormSubmitValue1 = ref("");
const exampleFormSubmitValue2 = ref("");
const isActiveIconButton = ref(true);

function exampleButtonTypeHandler() {
  exampleButtonTypeValue.value++;
}

const isActiveButtonHandler = () => {
  isActiveIconButton.value = !isActiveIconButton.value;
};

function submitFormExample() {
  alert(
    `Событие отправки формы сработало, значения. Значение 1: '${exampleFormSubmitValue1.value}', Значение 2: '${exampleFormSubmitValue2.value}'`,
  );
}
</script>

<style scoped lang="scss">
@use "@style/mixins" as mixins;

.icon-button-colib {
  &__visual-block {
    display: flex;
    flex-direction: column;

    padding-top: 12px;
  }

  &__visual-block-row {
    display: flex;
    gap: 12px;
    align-items: center;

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

  &__visual-block-form {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  &__form-button {
    display: flex;
    align-self: center;

    width: fit-content;
  }
}
</style>
