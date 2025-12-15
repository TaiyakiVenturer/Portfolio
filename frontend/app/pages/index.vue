<template>
  <div>
    <UPageHero
      title="蘇軒益 (Syuan-Yi, Su)"
      :links="[{
        label: 'GitHub',
        to: 'https://github.com/TaiyakiVenturer',
        target: '_blank',
        icon: 'i-simple-icons-github',
        size: 'xl'
      }, {
        label: '查看專案',
        to: '#projects',
        trailingIcon: 'i-lucide-arrow-right',
        size: 'xl',
        color: 'neutral',
        variant: 'subtle'
      }]"
    >
      <template #description>
        <div class="space-y-2">
          <p class="font-bold text-lg">TaiyakiVenturer | Backend Developer</p>
          <p>我是一位充滿熱情的開發者，專注於大型語言模型應用、文檔處理與 NLP 和系統程式設計，並積極學習全端網頁開發。喜歡探索新技術，並將理論轉化為實際可用的應用程式。</p>
        </div>
      </template>
    </UPageHero>

    <UPageSection
      id="tech-stack"
      title="💻 技術棧"
      description="專注於 AI 應用、全端開發與系統程式設計，持續探索並掌握各項現代技術。"
      :features="[{
        icon: 'i-simple-icons-python',
        title: 'Python',
        description: '大型語言模型應用、文檔處理、NLP 與 AI 系統開發的主要語言。'
      }, {
        icon: 'i-simple-icons-cplusplus',
        title: 'C++',
        description: '系統程式設計、圖像處理程式庫開發，專注於高效能應用。'
      }, {
        icon: 'i-simple-icons-typescript',
        title: 'TypeScript',
        description: '全端網頁開發，結合 Vue.js 與 Nuxt 框架構建現代化應用。'
      }, {
        icon: 'i-simple-icons-flask',
        title: 'Flask',
        description: '後端 API 開發，構建 RESTful 服務與 AI 應用後端架構。'
      }, {
        icon: 'i-simple-icons-vuedotjs',
        title: 'Vue.js',
        description: '前端框架，打造響應式與互動性強的使用者介面。'
      }, {
        icon: 'i-lucide-database',
        title: 'ChromaDB & RAG',
        description: 'AI 向量資料庫與檢索增強生成技術，應用於智能問答系統。'
      }]"
    />

    <UPageSection
      id="projects"
      title="📂 專案展示"
      description="探索我的開源專案，從 AI 驅動的文檔處理到系統程式庫開發。"
      :features="[{
        icon: 'i-lucide-file-text',
        title: 'PDFHelper',
        description: '基於 AI 的智能 PDF 處理系統，整合 RAG 技術，提供 PDF 解析、多語言翻譯、向量檢索和智能問答功能。使用 MinerU 引擎、ChromaDB 向量資料庫與 Electron + Flask 架構。'
      }, {
        icon: 'i-lucide-image',
        title: 'Bitmap_cpp',
        description: 'C++ Bitmap 圖檔處理程式庫，專為 Visual Studio C++/CLI 專案設計。支援 24/32 位元色彩、讀取/寫入 BMP 檔案，只使用標準庫減少外部依賴。'
      }]"
    />

    <UPageSection
      id="interests"
      title="🌟 興趣領域"
      description="持續探索並深化在以下技術領域的專業能力。"
      :features="[{
        icon: 'i-lucide-brain',
        title: '大型語言模型應用',
        description: '探索 LLM 在實際應用中的可能性，包括 RAG 系統、智能問答與文檔處理。'
      }, {
        icon: 'i-lucide-file-search',
        title: '文檔處理與 NLP',
        description: '專注於文檔解析、自然語言處理與資訊擷取技術。'
      }, {
        icon: 'i-lucide-cpu',
        title: '系統程式設計',
        description: '使用 C++ 開發高效能系統程式庫與圖像處理應用。'
      }, {
        icon: 'i-lucide-globe',
        title: '全端網頁開發',
        description: '積極學習現代化網頁開發技術，包括 Vue.js、Nuxt 與後端 API 設計。'
      }]"
    />

    <UPageSection>
      <UPageCTA
        title="持續學習，持續創造"
        description="探索新技術，將理論轉化為實際可用的應用程式。歡迎在 GitHub 上查看我的專案與貢獻。"
        variant="subtle"
        :links="[{
          label: 'GitHub',
          to: 'https://github.com/TaiyakiVenturer',
          target: '_blank',
          icon: 'i-simple-icons-github',
          color: 'neutral'
        }, {
          label: 'PDFHelper 專案',
          to: 'https://github.com/TaiyakiVenturer/PDFHelper',
          target: '_blank',
          trailingIcon: 'i-lucide-arrow-right',
          color: 'neutral',
          variant: 'outline'
        }]"
      />
    </UPageSection>
  </div>
</template>
