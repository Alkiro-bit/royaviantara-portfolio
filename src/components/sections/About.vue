<script setup>
import aboutImage from '@/assets/images/AboutMe.webp'
import aboutBackground from '@/assets/images/AboutMeBackground.webp'
</script>

<template>
  <section id="about" class="about" :style="{ '--about-background': `url(${aboutBackground})` }" aria-labelledby="about-title">
    <div class="about__inner">
      <p class="about__label">About</p>
      <div class="about__content">
        <div class="about__photo">
          <img :src="aboutImage" alt="Roy Aviantara performing at keyboards on stage" />
        </div>
        <div class="about__text">
          <h2 id="about-title">The Story Behind the Music</h2>
          <div class="about__body">
            <p>Music has always been more than just sound. It is a way to communicate ideas, create emotions, and bring people together.</p>
            <p>With a career spanning over two decades, I have been involved in various aspects of the music industry as a Musician, Music Producer, and Arranger. My journey has taken me through live performances, commercial music production, and musical arrangements for artists, brands, and large-scale events.</p>
            <p>Throughout my career, I have had the opportunity to work alongside renowned Indonesian artists, including Ratu, Agnes Monica, and Ari Lasso, contributing as an additional musician in various musical projects and performances.</p>
            <p>Beyond the stage, I have also been involved in producing music for television commercials and creating musical arrangements for artists and corporate events. Each project brings a different perspective, allowing me to explore new musical ideas and translate creative visions into sound.</p>
            <p>I believe that every project has its own identity, and my approach is to understand that identity before bringing it to life through music.</p>
            <p class="about__closing">From the studio to the stage, my passion remains the same: creating music that connects, inspires, and leaves a lasting impression.</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style>
.about {
  position: relative;
  min-height: calc(100vh - 60px);
  overflow: hidden;
  color: var(--color-white);
  background: var(--color-black);
}

.about::before {
  position: absolute;
  inset: 0;
  background: var(--about-background) center / cover no-repeat;
  content: '';
  opacity: 0.2;
}

.about__inner {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: calc(100vh - 60px);
  padding: 0 var(--space-120);
}

.about__label,
.about__text h2,
.about__body {
  letter-spacing: -0.08em;
}

.about__label {
  margin: 0 0 var(--space-10);
  font-size: var(--font-size-14);
  font-weight: 300;
  line-height: 0.94;
}

.about__content {
  display: grid;
  grid-template-columns: 300px minmax(0, 1fr);
  align-items: start;
  gap: var(--space-20);
  max-width: 1200px;
}

.about__photo {
  width: 300px;
  height: 300px;
}

.about__photo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.about__text h2 {
  margin: 0 0 var(--space-10);
  font-size: var(--font-size-22);
  font-weight: 500;
  line-height: 0.9;
}

.about__body {
  max-width: 880px;
  font-size: var(--font-size-14);
  font-weight: 400;
  line-height: 0.94;
}

.about__body p { margin: 0 0 var(--space-20); }
.about__body p:last-child { margin-bottom: 0; }
.about__closing { font-weight: 700; }

@media (max-width: 1023px) {
  .about__inner {
    min-height: calc(100vh - 60px);
  }
}

@media (max-width: 720px) {
  .about__inner {
    min-height: auto;
    padding: var(--space-60) var(--space-20);
  }

  .about__content {
    grid-template-columns: 1fr;
  }

  .about__photo {
    width: 100%;
    height: auto;
    aspect-ratio: 1;
  }

  .about__text h2 { font-size: var(--font-size-18); }
  .about__body { font-size: var(--font-size-14); }
}
</style>
