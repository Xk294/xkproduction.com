<template>
  <div class="site-wrapper" :class="{ 'is-admin-mode': isAdminRoute }">
    <div class="studio-grain-overlay" aria-hidden="true"></div>
    <XKHeader v-if="!isAdminRoute" />
    <main class="main-content">
      <NuxtPage />
    </main>
    <XKFooter v-if="!isAdminRoute" />
    <StickyContact v-if="!isAdminRoute" />
    <XKAudioEngine v-if="!isAdminRoute" />
  </div>
</template>

<script setup lang="ts">
// Global styles are loaded via nuxt.config.ts css array

// Global Default SEO Configuration with Open Graph, Twitter Cards & Social Previews
const route = useRoute()
const isAdminRoute = computed(() => route.path.startsWith('/admin'))
const BASE_URL = 'https://xkproduction.com'


// Global SEO Meta Tags with Open Graph & Twitter Cards defaults
useSeoMeta({
  titleTemplate: (titleChunk) => {
    return titleChunk ? `${titleChunk}` : 'XKProduction — Hoà Âm Phối Khí (Arranger) | Mixing & Mastering | Sản Xuất Âm Nhạc';
  },
  description: 'XKProduction — Chuyên sâu Hoà Âm Phối Khí (Arranger) độc bản & Mix Master chuẩn phát hành (-14 LUFS). Chỉ cần gửi bản ngân nga điện thoại, Kiệt đồng hành từ bản phối đến lúc ra bài. 2,000+ dự án. Zalo/Hotline: 0355.356.294',
  keywords: 'XKProduction, xkproduction.com, hoà âm phối khí, hoà âm phối khí online, arranger, làm beat độc quyền, mix master, mix master online, mixing mastering, sản xuất âm nhạc, music producer, phối nhạc theo yêu cầu, mix giọng hát tự nhiên, bảng giá hoà âm phối khí, bảng giá mix master, âm thanh ánh sáng sự kiện, phòng thu âm Thủ Đức',
  author: 'XKProduction - Nguyễn Xuân Kiệt',
  ogSiteName: 'XKProduction',
  ogLocale: 'vi_VN',
  ogType: 'website',
  ogImage: 'https://xkproduction.com/images/Xkpreviewnew.png',
  ogImageWidth: '1200',
  ogImageHeight: '630',
  twitterCard: 'summary_large_image',
  twitterSite: '@xkproduction',
  twitterCreator: '@xkproduction',
  twitterImage: 'https://xkproduction.com/images/Xkpreviewnew.png',
})

// Add canonical URL + hreflang + global JSON-LD (Organization + WebSite) per page
useHead(() => {
  const cleanPath = route.path.replace(/\/$/, '')
  const currentUrl = `${BASE_URL}${cleanPath}`

  const globalGraph = {
    '@context': 'https://schema.org',
    '@graph': [
      {
        '@type': 'Organization',
        '@id': `${BASE_URL}/#organization`,
        name: 'XKProduction',
        alternateName: ['XK Production', 'XKStudio', 'xkproduction', 'xkproduction.com'],
        url: BASE_URL,
        logo: `${BASE_URL}/logo.png`,
        image: `${BASE_URL}/images/Xkpreviewnew.png`,
        description: 'Đơn vị chuyên sâu Hoà Âm Phối Khí (Arranger), Mixing & Mastering chuẩn phát hành và Sản Xuất Âm Nhạc trọn gói tại TP. Hồ Chí Minh & nhận làm online toàn quốc.',
        telephone: '+84355356294',
        email: 'nguyenxuankiet294@gmail.com',
        foundingDate: '2019',
        legalName: 'XKProduction - Nguyễn Xuân Kiệt',
        knowsAbout: [
          'Hoà âm phối khí',
          'Music Production',
          'Mixing và Mastering',
          'Thu âm bài hát',
          'Đào tạo Music Producer',
          'Live Sound sự kiện',
          'Sản xuất nhạc quảng cáo TVC'
        ],
        address: {
          '@type': 'PostalAddress',
          streetAddress: 'Thủ Đức',
          addressLocality: 'Thủ Đức',
          addressRegion: 'Thành phố Hồ Chí Minh',
          postalCode: '700000',
          addressCountry: 'VN'
        },
        contactPoint: {
          '@type': 'ContactPoint',
          telephone: '+84355356294',
          contactType: 'customer service',
          availableLanguage: 'Vietnamese',
          areaServed: 'VN'
        },
        sameAs: [
          'https://www.facebook.com/ngxkiet',
          'https://www.youtube.com/@Xkstudio29',
          'https://www.tiktok.com/@xkstudio',
          'https://zalo.me/0355356294'
        ]
      },
      {
        '@type': 'WebSite',
        '@id': `${BASE_URL}/#website`,
        name: 'XKProduction',
        alternateName: ['XK Production', 'xkproduction.com'],
        url: BASE_URL,
        description: 'Hoà Âm Phối Khí (Arranger), Mixing & Mastering và Sản Xuất Âm Nhạc chuyên nghiệp tại TP. Hồ Chí Minh & online toàn quốc.',
        inLanguage: 'vi-VN',
        publisher: { '@id': `${BASE_URL}/#organization` },
        potentialAction: {
          '@type': 'SearchAction',
          target: 'https://xkproduction.com/faq?q={search_term_string}',
          'query-input': 'required name=search_term_string'
        }
      }
    ]
  }

  return {
    link: [
      { rel: 'canonical', href: currentUrl },
      { rel: 'alternate', hreflang: 'vi-VN', href: currentUrl },
      { rel: 'alternate', hreflang: 'x-default', href: currentUrl },
    ],
    meta: [
      { name: 'msvalidate.01', content: 'F3F91F78FD04BB3AA39A2E05D8E3A6A3' },
    ],
    script: [
      {
        key: 'ld-global-org',
        type: 'application/ld+json',
        innerHTML: JSON.stringify(globalGraph),
      },
    ],
  }
})

// Global JSON-LD Schema — Organization + Website (LocalBusiness schema managed by individual pages)
useSchemaOrg([
  defineOrganization({
    name: 'XKProduction',
    url: 'https://xkproduction.com',
    logo: 'https://xkproduction.com/logo.png',
    image: 'https://xkproduction.com/images/Xkpreviewnew.png',
    description: 'Đơn vị chuyên sâu Hoà Âm Phối Khí (Arranger), Mixing & Mastering chuẩn phát hành và Sản Xuất Âm Nhạc trọn gói tại TP. Hồ Chí Minh & nhận làm online toàn quốc.',
    telephone: '+84355356294',
    email: 'nguyenxuankiet294@gmail.com',
    foundingDate: '2019',
    legalName: 'XKProduction - Nguyễn Xuân Kiệt',
    address: {
      streetAddress: 'Thủ Đức',
      addressLocality: 'Thủ Đức',
      addressRegion: 'Thành phố Hồ Chí Minh',
      postalCode: '700000',
      addressCountry: 'VN'
    },
    contactPoint: {
      '@type': 'ContactPoint',
      telephone: '+84355356294',
      contactType: 'customer service',
      availableLanguage: 'Vietnamese',
      areaServed: 'VN'
    },
    // Consistent social links across all schemas
    sameAs: [
      'https://www.facebook.com/ngxkiet',
      'https://www.youtube.com/@Xkstudio29',
      'https://www.tiktok.com/@xkstudio',
      'https://zalo.me/0355356294'
    ]
  }),
  defineWebSite({
    name: 'XKProduction',
    url: 'https://xkproduction.com',
    description: 'Hoà Âm Phối Khí (Arranger), Mixing & Mastering và Sản Xuất Âm Nhạc chuyên nghiệp tại TP. Hồ Chí Minh & online toàn quốc.',
    inLanguage: 'vi-VN',
    potentialAction: {
      '@type': 'SearchAction',
      target: 'https://xkproduction.com/faq?q={search_term_string}',
      'query-input': 'required name=search_term_string'
    }
  })
]);
</script>

<style>
.site-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-content {
  flex: 1;
  width: 100%;
}
</style>
