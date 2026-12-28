<template>
  <section id="projects" class="projects" aria-labelledby="projects-heading">
    <div class="section-inner projects__inner">
      <SectionHeading
        title="Independent Projects & Open Source"
        :lede="`Products and packages I design, build and run on my own. ${resume.projectsDuration}.`"
        heading-id="projects-heading"
        compact
      />

      <div class="projects__layout">
        <article
          v-for="project in resume.projects"
          :key="project.slug"
          class="projects__card"
          :class="{ 'projects__card--lead': project.featured }"
        >
          <h3 class="projects__title">{{ project.name }}</h3>
          <p class="projects__tagline">{{ project.tagline }}</p>

          <ul class="projects__bullets">
            <li v-for="point in project.highlights" :key="point">{{ point }}</li>
          </ul>

          <ul class="projects__tech" :aria-label="`Technologies used in ${project.name}`">
            <li v-for="tech in project.technologies" :key="tech">{{ tech }}</li>
          </ul>

          <ul
            v-if="project.links.length > 0"
            class="projects__links"
            :aria-label="`${project.name} links`"
          >
            <li v-for="link in project.links" :key="link.url">
              <a :href="link.url" target="_blank" rel="noopener">
                {{ link.label }}
                <span class="visually-hidden">(opens in a new tab)</span>
                <q-icon name="open_in_new" size="14px" aria-hidden="true" />
              </a>
            </li>
          </ul>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { resume } from '@/data/resume';
import SectionHeading from '@/components/ui/SectionHeading.vue';
</script>

<style lang="scss" scoped>
.projects {
  border-bottom: 1px solid $color-border;
}

// Unlike its accordion neighbours this section is always open, so it needs
// more vertical room than the shared .section-inner padding gives.
.projects__inner {
  padding-block: 28px 32px;
}

.projects__layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 700px) {
  .projects__layout {
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }

  .projects__card--lead {
    grid-column: 1 / -1;
  }
}

.projects__card {
  display: flex;
  flex-direction: column;
  min-width: 0;
  padding: 26px 28px;
  background: $color-surface;
  border: 1px solid $color-border;
  border-radius: $radius-md;
  box-shadow: $shadow-sm;
}

.projects__card--lead {
  border-left: 3px solid $color-accent;
}

.projects__title {
  margin: 0;
  font-family: $font-serif;
  font-size: 1.375rem;
  font-weight: 500;
  line-height: 1.3;
  color: $color-ink;
}

.projects__tagline {
  margin: 6px 0 18px;
  font-family: $font-mono;
  font-size: 0.75rem;
  letter-spacing: 0.02em;
  color: $color-muted;
}

.projects__bullets {
  margin: 0;
  padding: 0 0 0 18px;
  color: $color-ink-secondary;
  font-size: 0.9375rem;
  line-height: 1.65;

  li + li {
    margin-top: 10px;
  }
}

.projects__tech,
.projects__links {
  list-style: none;
  display: flex;
  flex-wrap: wrap;
  margin: 16px 0 0;
  padding: 0;
}

.projects__tech {
  gap: 8px;

  li {
    font-family: $font-mono;
    font-size: 0.75rem;
    color: $color-ink-secondary;
    background: $color-surface-tint;
    border: 1px solid $color-border;
    border-radius: 6px;
    padding: 5px 10px;
  }
}

.projects__links {
  gap: 8px 20px;

  a {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    min-height: 28px;
    font-size: 0.875rem;
    font-weight: 600;
  }
}

@media (max-width: 599px) {
  .projects__card {
    padding: 22px 20px;
  }
}
</style>
