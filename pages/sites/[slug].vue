<template>
  <div>
    <HeaderNavigation />
    <main class="main">
      <div v-if="site">
        <div class="detail-image-wrapper">
          <img :src="site.image" :alt="site.title" class="detail-image" />
        </div>
        <AtomsTypography tag="h1" variant="heading1">
          {{ site.title }}
        </AtomsTypography>
        <AtomsTypography tag="p" variant="body">
          {{ site.location }}
        </AtomsTypography>
        <AtomsTypography tag="p" variant="body" class="description">
          {{ site.description }}
        </AtomsTypography>
        <NuxtLink to="/sites" class="back-link">← Back to Heritage Sites</NuxtLink>
      </div>
      <div v-else>
        <AtomsTypography tag="h1" variant="heading1">
          Site Not Found
        </AtomsTypography>
        <NuxtLink to="/sites" class="back-link">← Back to Heritage Sites</NuxtLink>
      </div>
    </main>
    <TheFooter />
  </div>
</template>

<script setup>
const route = useRoute()
const config = useRuntimeConfig()
const base = config.app.baseURL

const sites = [
  {
    slug: 'hundred-islands',
    title: 'Hundred Islands',
    location: 'Alaminos, Pangasinan',
    description:
      'A national park composed of 124 islands and islets scattered in Lingayen Gulf. Famous for island hopping, snorkeling, and cliff diving.',
    image: `${base}alaminos.webp`,
  },
  {
    slug: 'bolinao-lighthouse',
    title: 'Bolinao Lighthouse',
    location: 'Bolinao, Pangasinan',
    description:
      'A historic lighthouse built in 1850, standing on a hill overlooking the West Philippine Sea.',
    image: `${base}bolinao.webp`,
  },
  {
    slug: 'balungao-hot-spring',
    title: 'Balungao Hot Spring',
    location: 'Balungao, Pangasinan',
    description:
      'A natural hot spring resort nestled at the foot of Mt. Balungao.',
    image: `${base}balungao.webp`,
  },
  {
    slug: 'dasol-beach',
    title: 'Dasol Beach',
    location: 'Dasol, Pangasinan',
    description:
      'A pristine beach with white sand and clear blue waters, perfect for swimming and relaxation.',
    image: `${base}dasol.webp`,
  },
]

const site = sites.find((s) => s.slug === route.params.slug)
</script>

<style scoped>
.main {
  padding: var(--spacing-lg);
  max-width: 900px;
  margin: 0 auto;
}
.detail-image-wrapper {
  width: 100%;
  height: 400px;
  overflow: hidden;
  border-radius: var(--border-radius);
  margin-bottom: var(--spacing-md);
}
.detail-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.description {
  margin-top: var(--spacing-md);
  line-height: 1.6;
}
.back-link {
  display: inline-block;
  margin-top: var(--spacing-md);
  color: var(--color-primary, #1d4ed8);
  font-weight: 600;
  text-decoration: none;
}
.back-link:hover {
  text-decoration: underline;
}
</style>