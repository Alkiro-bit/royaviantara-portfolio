<script setup>
import heroImage from '@/assets/images/HeroSection.webp'
</script>

<template>
  <section id="home" class="hero" aria-labelledby="home-title">
    <div class="hero__content">
      <div class="hero__branding">
        <h1 id="home-title" class="hero__title">ROY<br />AVIANTARA</h1>
        <p class="hero__subtitle">Music Producer, Arranger, and Musician with extensive experience in music production, live performances, and commercial projects.</p>
      </div>
      <div class="hero__actions">
        <a class="hero__button hero__button--solid" href="#projects">Explore My Works</a>
        <a class="hero__button hero__button--outline" href="#contact">Get in Touch</a>
      </div>
    </div>
    <div class="hero__media" aria-hidden="true">
      <img class="hero__image" :src="heroImage" alt="" />
      <div class="hero__gradient"></div>
    </div>
  </section>
</template>

<style>
.hero {
  display: grid;
  grid-template-columns: 740fr 700fr;
  min-height: calc(100vh - 60px);
  overflow: hidden;
  color: var(--color-white);
  background: var(--color-black);
}

.hero__content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-width: 0;
  padding-inline: var(--space-20);
  gap: var(--space-10);
}

.hero__branding {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  max-width: 560px;
  padding: var(--space-10) var(--space-60);
  gap: var(--space-4);
}

.hero__title {
  align-self: stretch;
  margin: 0;
  color: var(--color-white);
  font-size: calc(var(--font-size-100) * 0.7);
  font-weight: 600;
  line-height: 0.9;
  letter-spacing: var(--font-letter-spacing);
  text-align: left;
}

.hero__subtitle {
  align-self: stretch;
  max-width: 380px;
  margin: 0;
  color: var(--color-white);
  font-size: var(--font-size-14);
  font-weight: 200;
  line-height: 0.9;
  letter-spacing: var(--font-letter-spacing);
  text-align: left;
}

.hero__actions {
  display: flex;
  align-items: center;
  width: 100%;
  max-width: 560px;
  padding-inline: var(--space-60);
  gap: var(--space-10);
}

.hero__button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 32px;
  color: var(--color-white);
  font-size: var(--font-size-14);
  font-weight: 500;
  line-height: 0.9;
  letter-spacing: var(--font-letter-spacing);
  text-align: center;
  text-decoration: none;
  white-space: nowrap;
}

.hero__button--solid {
  padding: var(--space-6) var(--space-40);
  color: var(--color-black);
  background: var(--color-white);
}

.hero__button--outline {
  padding: var(--space-6) var(--space-30);
  border: 1px solid var(--color-white);
}

.hero__media {
  position: relative;
  min-width: 0;
  overflow: hidden;
}

.hero__image {
  position: absolute;
  top: 0;
  right: 0;
  left: auto;
  width: auto;
  height: 100%;
  max-width: none;
  object-fit: contain;
  object-position: right center;
}

.hero__gradient {
  position: absolute;
  inset: 0;
  width: 920px;
  pointer-events: none;
  background: linear-gradient(to right, var(--color-black) 0%, var(--color-black) 8.7%, transparent 77.9%, transparent 100%);
}

@media (max-width: 1023px) {
  .hero {
    grid-template-columns: 1fr;
  }

  .hero__content {
    min-height: 60vh;
  }

  .hero__media {
    min-height: 50vh;
  }

  .hero__image {
    top: 0;
    right: 0;
    left: auto;
    width: 100%;
    height: 100%;
    object-fit: contain;
    object-position: right center;
    transform: none;
  }

  .hero__gradient {
    width: 100%;
    height: 100%;
    background: linear-gradient(to bottom, var(--color-black) 0%, transparent 45%, var(--color-black) 100%);
  }
}

@media (max-width: 720px) {
  .hero__content {
    min-height: auto;
    padding-block: var(--space-60);
  }

  .hero__branding,
  .hero__actions {
    padding-inline: var(--space-20);
  }

  .hero__title {
    font-size: clamp(3rem, 16vw, var(--font-size-100));
  }

  .hero__subtitle {
    font-size: var(--font-size-18);
  }

  .hero__actions {
    flex-direction: column;
    align-items: stretch;
  }

  .hero__button {
    width: 100%;
  }

  .hero__media {
    min-height: 50vh;
  }
}
</style>
