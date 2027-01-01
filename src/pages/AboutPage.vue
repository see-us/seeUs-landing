<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { computed, ref } from 'vue'
import { useSeo, useFaqJsonLd } from '@/composables/useSeo'
import heroImage from '@/images/hero/hero.webp'

const { t, tm, rt, locale } = useI18n()

const heroTitle = computed(() => t('about.hero.title'))
const heroSubtitle = computed(() => t('about.hero.subtitle'))

const canonicalUrl = computed(() => 'https://watchnext.app/about')

const lang = computed(() => {
  const l = locale.value
  return l === 'pt-BR' ? 'pt-BR' : l === 'es' ? 'es' : 'en'
})

const jsonLd = computed(() => {
  const localeMap = {
    en: 'en_US',
    'pt-BR': 'pt_BR',
    es: 'es_ES',
  }
  const ogLocale = localeMap[locale.value] ?? 'en_US'

  return [
    {
      '@context': 'https://schema.org',
      '@type': 'Organization',
      '@id': 'https://watchnext.app/#organization',
      name: 'SeeUs',
      url: 'https://watchnext.app',
      logo: 'https://watchnext.app/favicon.ico',
      sameAs: [],
    },
    {
      '@context': 'https://schema.org',
      '@type': 'WebPage',
      '@id': canonicalUrl.value,
      url: canonicalUrl.value,
      name: t('about.seo.title'),
      description: t('about.seo.description'),
      inLanguage: ogLocale.replace('_', '-'),
      isPartOf: {
        '@id': 'https://watchnext.app/#website',
      },
    },
    {
      '@context': 'https://schema.org',
      '@type': 'SoftwareApplication',
      '@id': 'https://watchnext.app/#application',
      name: 'SeeUs',
      applicationCategory: 'WebApplication',
      operatingSystem: 'Web',
    },
    {
      '@context': 'https://schema.org',
      '@type': 'BreadcrumbList',
      itemListElement: [
        {
          '@type': 'ListItem',
          position: 1,
          name: t('navigation.home'),
          item: 'https://watchnext.app',
        },
        {
          '@type': 'ListItem',
          position: 2,
          name: t('navigation.about'),
          item: canonicalUrl.value,
        },
      ],
    },
  ]
})

useSeo({
  title: computed(() => t('about.seo.title')),
  description: computed(() => t('about.seo.description')),
  canonical: canonicalUrl,
  lang,
  locale: computed(() => {
    return { en: 'en_US', 'pt-BR': 'pt_BR', es: 'es_ES' }[locale.value] ?? 'en_US'
  }),
  jsonLd,
})

interface AboutBlock {
  heading?: string
  body: string
  statement?: boolean
}

const blocks = (key: string): AboutBlock[] => {
  const raw = tm(`about.${key}.blocks`)
  return Array.isArray(raw) ? (raw as AboutBlock[]) : []
}

const technologyItems = computed(() => {
  const raw = tm('about.technologies.items')
  return Array.isArray(raw) ? (raw as Array<{ name: string; description: string }>) : []
})

const faqItems = computed(() => {
  const raw = tm('about.faq.items')
  return Array.isArray(raw) ? (raw as Array<{ question: string; answer: string }>) : []
})

useFaqJsonLd(faqItems.value)

const openFaq = ref<number | null>(null)
const toggleFaq = (index: number) => {
  openFaq.value = openFaq.value === index ? null : index
}

const sectionTitle = (key: string) => t(`about.${key}.title`)
const sectionSubtitle = (key: string) => t(`about.${key}.subtitle`)
const blockBody = (block: AboutBlock) => rt(block.body)
</script>

<template>
  <div class="about-page">
    <!-- ═══════════════════════════════════════════
         1. HERO
         ═══════════════════════════════════════════ -->
    <section class="about-hero">
      <div class="container">
        <div class="about-hero__inner">
          <div class="about-hero__content">
            <h1 class="about-hero__title">{{ heroTitle }}</h1>
            <p class="about-hero__subtitle">{{ heroSubtitle }}</p>
            <div class="about-hero__actions">
              <RouterLink to="/" class="btn btn-primary">{{ t('navigation.about') }}</RouterLink>
              <a href="#about-story" class="btn btn-ghost">{{ t('navigation.features') }}</a>
            </div>
          </div>
          <figure class="about-hero__figure">
            <img
              :src="heroImage"
              :alt="heroTitle"
              width="512"
              height="512"
              loading="eager"
              decoding="async"
              class="about-hero__img"
            />
          </figure>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         2. PRODUCT INTRODUCTION
         ═══════════════════════════════════════════ -->
    <section id="about-why" class="about-section">
      <div class="container">
        <div class="about-section__header">
          <h2 class="about-section__title">{{ sectionTitle('why') }}</h2>
          <p class="about-section__subtitle" v-html="rt(t('about.why.subtitle'))" />
        </div>
        <div class="about-intro">
          <article
            v-for="(block, index) in blocks('why')"
            :key="index"
            class="about-intro__block"
          >
            <h3 class="about-intro__heading">{{ block.heading }}</h3>
            <p class="about-intro__body" v-html="blockBody(block)" />
          </article>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         3. FEATURE SHOWCASE
         ═══════════════════════════════════════════ -->
    <section id="about-how" class="about-section about-section--alt">
      <div class="container">
        <div class="about-section__header">
          <h2 class="about-section__title">{{ sectionTitle('how') }}</h2>
          <p class="about-section__subtitle" v-html="rt(t('about.how.subtitle'))" />
        </div>
        <div class="about-features">
          <article
            v-for="(block, index) in blocks('how')"
            :key="index"
            class="about-feature"
            :class="{ 'about-feature--statement': block.statement }"
          >
            <h3 v-if="block.heading" class="about-feature__title">{{ block.heading }}</h3>
            <p class="about-feature__body" v-html="blockBody(block)" />
          </article>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         4. HOW IT WORKS (journey)
         ═══════════════════════════════════════════ -->
    <section id="about-story" class="about-section">
      <div class="container">
        <div class="about-section__header">
          <h2 class="about-section__title">{{ sectionTitle('story') }}</h2>
        </div>
        <div class="about-journey">
          <article
            v-for="(block, index) in blocks('story')"
            :key="index"
            class="about-journey__step"
          >
            <span class="about-journey__num">{{ index + 1 }}</span>
            <div class="about-journey__content">
              <h3 class="about-journey__heading">{{ block.heading }}</h3>
              <p class="about-journey__body" v-html="blockBody(block)" />
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         5. PROJECT INFORMATION
         ═══════════════════════════════════════════ -->
    <section id="about-project" class="about-section about-section--alt">
      <div class="container">
        <div class="about-project-grid">
          <!-- Technology -->
          <div class="about-project-col">
            <h2 class="about-section__title">{{ sectionTitle('technologies') }}</h2>
            <p class="about-section__subtitle" v-html="rt(t('about.technologies.subtitle'))" />
            <ul class="about-tech-list">
              <li
                v-for="(item, index) in technologyItems"
                :key="index"
                class="about-tech-item"
              >
                <h3 class="about-tech-item__name">{{ item.name }}</h3>
                <p class="about-tech-item__description">{{ item.description }}</p>
              </li>
            </ul>
          </div>

          <!-- Mission + Vision + Roadmap (compact) -->
          <div class="about-project-col">
            <div class="about-project-card">
              <h3 class="about-project-card__title">{{ sectionTitle('mission') }}</h3>
              <p class="about-project-card__body" v-html="rt(t('about.mission.subtitle'))" />
            </div>
            <div class="about-project-card">
              <h3 class="about-project-card__title">{{ sectionTitle('vision') }}</h3>
              <p class="about-project-card__body" v-html="rt(t('about.vision.subtitle'))" />
            </div>
            <div class="about-project-card">
              <h3 class="about-project-card__title">{{ sectionTitle('roadmap') }}</h3>
              <p class="about-project-card__body" v-html="rt(t('about.roadmap.subtitle'))" />
              <RouterLink to="/#roadmap" class="link link-cta">{{ t('navigation.roadmap') }} &rarr;</RouterLink>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         6. TRUST & PRIVACY
         ═══════════════════════════════════════════ -->
    <section id="about-privacy" class="about-section">
      <div class="container">
        <div class="about-section__header">
          <h2 class="about-section__title">{{ sectionTitle('privacy') }}</h2>
          <p class="about-section__subtitle" v-html="rt(t('about.privacy.subtitle'))" />
        </div>
        <div class="about-privacy">
          <article
            v-for="(block, index) in blocks('privacy')"
            :key="index"
            class="about-privacy__block"
          >
            <h3 class="about-privacy__heading">{{ block.heading }}</h3>
            <p class="about-privacy__body" v-html="blockBody(block)" />
          </article>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         7. COMMUNITY + FAQ + FINAL CTA
         ═══════════════════════════════════════════ -->
    <section id="about-community" class="about-section about-section--alt">
      <div class="container">
        <div class="about-section__header">
          <h2 class="about-section__title">{{ sectionTitle('community') }}</h2>
          <p class="about-section__subtitle">{{ rt(t('about.community.subtitle')) }}</p>
        </div>
        <div class="about-community">
          <article
            v-for="(block, index) in blocks('community')"
            :key="index"
            class="about-community__block"
          >
            <h3 class="about-community__heading">{{ block.heading }}</h3>
            <p class="about-community__body" v-html="blockBody(block)" />
          </article>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section id="about-faq" class="about-section">
      <div class="container">
        <div class="about-section__header">
          <h2 class="about-section__title">{{ sectionTitle('faq') }}</h2>
          <p class="about-section__subtitle" v-html="rt(t('about.faq.subtitle'))" />
        </div>
        <div class="about-faq">
          <div
            v-for="(item, index) in faqItems"
            :key="index"
            class="about-faq__item"
            :class="{ 'about-faq__item--active': openFaq === index }"
          >
            <button
              class="about-faq__question"
              type="button"
              :aria-expanded="openFaq === index"
              :aria-controls="`about-faq-answer-${index}`"
              @click="toggleFaq(index)"
            >
              <span class="about-faq__question-text">{{ item.question }}</span>
              <span class="about-faq__icon" :class="{ 'about-faq__icon--active': openFaq === index }">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                  <path d="M12 5V19M5 12H19" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
                </svg>
              </span>
            </button>
            <div
              :id="`about-faq-answer-${index}`"
              class="about-faq__answer"
              role="region"
              :aria-labelledby="`about-faq-question-${index}`"
              v-show="openFaq === index"
            >
              <p v-html="rt(item.answer)" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Final CTA -->
    <section id="about-cta" class="about-cta">
      <div class="container">
        <div class="about-cta__inner">
          <h2 class="about-cta__title">{{ t('about.download.title') }}</h2>
          <p class="about-cta__subtitle">{{ rt(t('about.download.subtitle')) }}</p>
          <div class="about-cta__actions">
            <RouterLink to="/" class="btn btn-primary btn-lg">{{ t('about.download.cta') }}</RouterLink>
            <RouterLink to="/feedback" class="btn btn-ghost">{{ t('feedback.title') }}</RouterLink>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped lang="scss">
@use '@/style/variables' as *;

// Local breakpoint mixins (same as tokens/_breakpoints.scss, scoped to avoid name collisions)
@mixin sm {
  @media (min-width: $bp-sm) {
    @content;
  }
}

@mixin md {
  @media (min-width: $bp-md) {
    @content;
  }
}

@mixin lg {
  @media (min-width: $bp-lg) {
    @content;
  }
}

// Local gradient-text mixin (same technique as section-title-gradient)
@mixin gradient-text {
  background: $gradient-hero;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

// ─── Page base ─────────────────────────────────────────
.about-page {
  background: $color-background;
  color: $color-text;
  min-height: 100vh;
}

// ─── 1. Hero ───────────────────────────────────────────
.about-hero {
  padding: $space-20 0 $space-16;
  background: linear-gradient(180deg, rgba($color-primary, 0.06) 0%, transparent 100%);

  &__inner {
    display: grid;
    grid-template-columns: 1fr;
    gap: $space-10;
    align-items: center;

    @include md {
      grid-template-columns: 1.2fr 0.8fr;
      gap: $space-16;
    }
  }

  &__title {
    @include gradient-text;
    font-size: $text-4xl;
    font-weight: $weight-bold;
    line-height: $leading-tight;
    margin-bottom: $space-4;

    @include md {
      font-size: $text-5xl;
    }
  }

  &__subtitle {
    font-size: $text-lg;
    color: $color-text-muted;
    line-height: $leading-relaxed;
    margin-bottom: $space-8;
    max-width: 640px;
  }

  &__actions {
    display: flex;
    flex-wrap: wrap;
    gap: $space-4;
  }

  &__figure {
    margin: 0;
    display: flex;
    justify-content: center;
  }

  &__img {
    width: 100%;
    max-width: 380px;
    height: auto;
    border-radius: $radius-xl;
    box-shadow: $shadow-lg;
  }
}

// ─── Shared section layout ─────────────────────────────
.about-section {
  padding: $space-16 0;

  &--alt {
    background: rgba($color-surface, 0.4);
  }

  &__header {
    margin-bottom: $space-10;
    max-width: 720px;
  }

  &__title {
    @include gradient-text;
    font-size: $text-3xl;
    font-weight: $weight-bold;
    line-height: $leading-tight;
    margin-bottom: $space-3;
  }

  &__subtitle {
    font-size: $text-base;
    color: $color-text-muted;
    line-height: $leading-relaxed;

    :deep(a) {
      color: $color-accent;
      text-decoration: underline;
    }
  }
}

// ─── 2. Product introduction ───────────────────────────
.about-intro {
  display: grid;
  gap: $space-6;

  @include md {
    grid-template-columns: repeat(3, 1fr);
  }

  &__block {
    padding: $space-6;
    background: rgba($color-surface, 0.5);
    border: 1px solid rgba($color-border, 0.6);
    border-radius: $radius-lg;
  }

  &__heading {
    font-size: $text-lg;
    font-weight: $weight-semibold;
    color: $color-text;
    margin-bottom: $space-3;
  }

  &__body {
    font-size: $text-sm;
    color: $color-text-muted;
    line-height: $leading-relaxed;

    :deep(a) {
      color: $color-accent;
      text-decoration: underline;
    }
  }
}

// ─── 3. Feature showcase ───────────────────────────────
.about-features {
  display: grid;
  gap: $space-4;

  @include sm {
    grid-template-columns: repeat(2, 1fr);
  }

  @include lg {
    grid-template-columns: repeat(4, 1fr);
  }

  & > :nth-child(1) {
    @include lg {
      grid-column: span 2;
    }
  }
}

.about-feature {
  padding: $space-6;
  background: rgba($color-surface, 0.6);
  border: 1px solid rgba($color-border, 0.6);
  border-radius: $radius-lg;
  transition: border-color $transition-base, transform $transition-base;

  &:hover {
    border-color: rgba($color-primary, 0.4);
    transform: translateY(-2px);
  }

  &--statement {
    border-color: rgba($color-accent, 0.3);
    background: linear-gradient(
      135deg,
      rgba($color-accent, 0.06) 0%,
      rgba($color-surface, 0.6) 100%
    );
  }

  &__title {
    font-size: $text-base;
    font-weight: $weight-semibold;
    color: $color-text;
    margin-bottom: $space-2;
  }

  &__body {
    font-size: $text-sm;
    color: $color-text-muted;
    line-height: $leading-relaxed;

    :deep(a) {
      color: $color-accent;
      text-decoration: underline;
    }
  }
}

// ─── 4. Journey ────────────────────────────────────────
.about-journey {
  display: grid;
  gap: $space-6;
  max-width: 760px;

  &__step {
    display: flex;
    gap: $space-4;
    align-items: flex-start;
  }

  &__num {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    border-radius: $radius-full;
    background: linear-gradient(135deg, $color-primary, $color-accent);
    color: #fff;
    font-weight: $weight-bold;
    font-size: $text-sm;
  }

  &__heading {
    font-size: $text-base;
    font-weight: $weight-semibold;
    color: $color-text;
    margin-bottom: $space-2;
  }

  &__body {
    font-size: $text-sm;
    color: $color-text-muted;
    line-height: $leading-relaxed;

    :deep(a) {
      color: $color-accent;
      text-decoration: underline;
    }
  }
}

// ─── 5. Project information ────────────────────────────
.about-project-grid {
  display: grid;
  gap: $space-10;

  @include lg {
    grid-template-columns: 1.2fr 0.8fr;
  }
}

.about-tech-list {
  list-style: none;
  padding: 0;
  margin: $space-6 0 0;
  display: grid;
  gap: $space-4;
}

.about-tech-item {
  padding: $space-4;
  background: rgba($color-surface, 0.6);
  border: 1px solid rgba($color-border, 0.5);
  border-radius: $radius-md;

  &__name {
    font-size: $text-sm;
    font-weight: $weight-semibold;
    color: $color-primary;
    margin-bottom: $space-2;
  }

  &__description {
    font-size: $text-xs;
    color: $color-text-muted;
    line-height: $leading-relaxed;
  }
}

.about-project-card {
  padding: $space-6;
  background: rgba($color-surface, 0.6);
  border: 1px solid rgba($color-border, 0.5);
  border-radius: $radius-lg;
  margin-bottom: $space-4;

  &:last-child {
    margin-bottom: 0;
  }

  &__title {
    @include gradient-text;
    font-size: $text-lg;
    font-weight: $weight-semibold;
    margin-bottom: $space-2;
  }

  &__body {
    font-size: $text-sm;
    color: $color-text-muted;
    line-height: $leading-relaxed;
  }
}

// ─── 6. Trust & privacy ────────────────────────────────
.about-privacy {
  display: grid;
  gap: $space-4;

  @include md {
    grid-template-columns: repeat(2, 1fr);
  }

  &__block {
    padding: $space-6;
    background: rgba($color-surface, 0.5);
    border: 1px solid rgba($color-border, 0.6);
    border-radius: $radius-lg;
  }

  &__heading {
    font-size: $text-base;
    font-weight: $weight-semibold;
    color: $color-text;
    margin-bottom: $space-2;
  }

  &__body {
    font-size: $text-sm;
    color: $color-text-muted;
    line-height: $leading-relaxed;

    :deep(a) {
      color: $color-accent;
      text-decoration: underline;
    }
  }
}

// ─── 7. Community ──────────────────────────────────────
.about-community {
  display: grid;
  gap: $space-4;

  @include md {
    grid-template-columns: repeat(2, 1fr);
  }

  &__block {
    padding: $space-6;
    background: rgba($color-surface, 0.6);
    border: 1px solid rgba($color-border, 0.5);
    border-radius: $radius-lg;
  }

  &__heading {
    font-size: $text-base;
    font-weight: $weight-semibold;
    color: $color-text;
    margin-bottom: $space-2;
  }

  &__body {
    font-size: $text-sm;
    color: $color-text-muted;
    line-height: $leading-relaxed;

    :deep(a) {
      color: $color-accent;
      text-decoration: underline;
    }
  }
}

// ─── FAQ ───────────────────────────────────────────────
.about-faq {
  max-width: 760px;
  display: grid;
  gap: $space-3;

  &__item {
    background: rgba($color-surface, 0.6);
    border: 1px solid rgba($color-border, 0.5);
    border-radius: $radius-lg;
    overflow: hidden;

    &--active {
      border-color: rgba($color-primary, 0.4);
    }
  }

  &__question {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: $space-4;
    padding: $space-4 $space-5;
    background: none;
    border: none;
    cursor: pointer;
    text-align: left;
    color: $color-text;
    font-size: $text-base;
    font-weight: $weight-semibold;

    &:hover {
      color: $color-accent;
    }
  }

  &__question-text {
    flex: 1;
  }

  &__icon {
    flex-shrink: 0;
    display: inline-flex;
    color: $color-text-muted;
    transition: transform $transition-base;

    &--active {
      transform: rotate(45deg);
      color: $color-accent;
    }
  }

  &__answer {
    padding: 0 $space-5 $space-4;

    p {
      font-size: $text-sm;
      color: $color-text-muted;
      line-height: $leading-relaxed;

      :deep(a) {
        color: $color-accent;
        text-decoration: underline;
      }
    }
  }
}

// ─── Final CTA ─────────────────────────────────────────
.about-cta {
  padding: $space-16 0;
  text-align: center;

  &__inner {
    max-width: 640px;
    margin: 0 auto;
  }

  &__title {
    @include gradient-text;
    font-size: $text-3xl;
    font-weight: $weight-bold;
    margin-bottom: $space-3;
  }

  &__subtitle {
    font-size: $text-base;
    color: $color-text-muted;
    line-height: $leading-relaxed;
    margin-bottom: $space-8;
  }

  &__actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: $space-4;
  }
}

// ─── Responsive ────────────────────────────────────────
@media (max-width: $bp-md) {
  .about-hero {
    padding: $space-12 0 $space-10;

    &__title {
      font-size: $text-3xl;
    }
  }

  .about-section {
    padding: $space-12 0;
  }
}
</style>