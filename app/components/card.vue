<script setup lang="ts">
defineProps ({
  title: {
    type: String,
    default: ''
  },
  description: {
    type: String,
    default: ''
  },
  image: {
    type: String,
    default: ''
  },
  isButtonShow: {
    type: Boolean,
    default: false
  },
  projectLink: {
    type: String,
    default: ''
  },
  buttonLink: {
    type: String,
    default: ''
  },
  githubLink: {
    type: String,
    default: ''
  }
})
</script>
<template>
  <article class="card">
    <img :src="image" alt="Скриншот сайта" />

    <div class="content">
      <div>
        <header>
          <a class="cardTitle" v-if="projectLink != ''" :href="projectLink">{{ title }}</a>
          <h2 v-else>{{ title }}</h2>
        </header>

        <p>
          {{ description }}
        </p>
      </div>
      <div v-if="(isButtonShow && buttonLink) || githubLink" class="actions">
        <NuxtLink v-if="isButtonShow && buttonLink"
                  :to="buttonLink"
                  class="nuxtLink">
          <button>
            Как я его создавал
          </button>
        </NuxtLink>
        <a v-if="githubLink"
           :href="githubLink"
           target="_blank"
           rel="noopener noreferrer"
           class="githubButton"
           aria-label="GitHub">
          <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
            <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0 0 24 12c0-6.63-5.37-12-12-12z" />
          </svg>
          GitHub
        </a>
      </div>
    </div>
  </article>
</template>

<style scoped>

.card {
  min-height: 10.5rem;
  height: 100%;
  border: 1px solid var(--main-black);
  border-radius: var(--border-radius-default);
  display: flex;
  flex-direction: column;
}

.content {
  padding: 0.6rem 0.5rem;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.actions {
  margin-top: auto;
  padding-top: 0.6rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.nuxtLink {
  color: white;
  text-decoration: none;
}

.githubButton {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 2.25rem;
  color: #404040;
  border-radius: var(--border-radius-default);
  text-decoration: underline;
  transition: color 0.3s;
}

.githubButton:hover {
    color: mediumblue;
}

.githubButton svg {
    margin-right: 0.25rem;
}


img {
  width: 100%;
  height: 140px;
  object-fit: cover;
  border-bottom: 1px solid var(--main-black);
  border-radius: var(--border-radius-default) var(--border-radius-default) 0 0;
}

p {
  font-size: var(--text-small);
  margin-top: 0.4rem;
}
</style>
