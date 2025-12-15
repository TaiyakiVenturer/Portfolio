<script setup>
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})

const title = '蘇軒益 Syuan-Yi Su | Backend Developer & AI Engineer'
const description = '蘇軒益 (TaiyakiVenturer) - 專注於大型語言模型應用、Python 後端開發、NLP 文檔處理與系統程式設計。熟悉 Flask、Vue.js、ChromaDB、RAG 技術。Portfolio of backend developer specializing in LLM applications, NLP, and full-stack development.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogImage: 'https://github.com/TaiyakiVenturer.png',
  twitterImage: 'https://github.com/TaiyakiVenturer.png',
  twitterCard: 'summary_large_image'
})
</script>

<template>
  <UApp>
    <!-- 背景網格特效 - 使用 ClientOnly 避免 SSR 時主題不一致 -->
    <ClientOnly>
      <BackgroundGrid />
    </ClientOnly>
    
    <UHeader>
      <template #left>
        <NuxtLink to="/" class="text-xl font-bold">
          TaiyakiVenturer
        </NuxtLink>

        <TemplateMenu />
      </template>

      <template #right>
        <UColorModeButton />

        <UButton
          to="https://github.com/TaiyakiVenturer"
          target="_blank"
          icon="i-simple-icons-github"
          aria-label="GitHub"
          color="neutral"
          variant="ghost"
        />
      </template>
    </UHeader>

    <UMain>
      <NuxtPage />
    </UMain>

    <USeparator icon="i-simple-icons-nuxtdotjs" />

    <UFooter>
      <template #left>
        <p class="text-sm text-muted">
          Designed by TaiyakiVenturer • © {{ new Date().getFullYear() }}
        </p>
      </template>

      <template #right>
        <UButton
          to="https://github.com/TaiyakiVenturer"
          target="_blank"
          icon="i-simple-icons-github"
          aria-label="GitHub"
          color="neutral"
          variant="ghost"
        />
      </template>
    </UFooter>
  </UApp>
</template>
