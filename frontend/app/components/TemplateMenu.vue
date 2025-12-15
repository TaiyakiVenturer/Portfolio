<template>
  <UDropdownMenu
    v-slot="{ open }"
    :modal="false"
    :items="[
      {
        label: '首頁',
        to: '/',
        color: 'primary',
      }, 
      {
        label: '技術棧',
        to: '#tech-stack'
      }, 
      {
        label: '專案展示',
        to: '#projects'
      }, 
      {
        label: '興趣領域',
        to: '#interests'
      }, 
      {
        label: 'PDFHelper',
        to: 'https://github.com/TaiyakiVenturer/PDFHelper',
        target: '_blank'
      }, 
      {
        label: 'Bitmap_cpp',
        to: 'https://github.com/TaiyakiVenturer/Bitmap_cpp',
        target: '_blank'
      }
    ]"
    :content="{ align: 'start' }"
    :ui="{ content: 'min-w-fit' }"
    size="xs"
  >
    <UButton
      label="選單"
      variant="subtle"
      trailing-icon="i-lucide-chevron-down"
      size="xs"
      class="-mb-[6px] font-semibold rounded-full truncate"
      :class="[open && 'bg-primary/15']"
      :ui="{
        trailingIcon: ['transition-transform duration-200', open ? 'rotate-180' : undefined].filter(Boolean).join(' ')
      }"
    />
  </UDropdownMenu>
</template>
