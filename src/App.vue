<script setup>
import Header from './components/layout/Header.vue'
import Hero from './components/sections/Hero.vue'
import './styles/base.css'
</script>

<template>
  <Header />
  <main>
    <Hero />
    <section id="about" class="page-section" aria-labelledby="about-title"><h2 id="about-title">About</h2></section>
    <section id="experience" class="page-section" aria-labelledby="experience-title"><h2 id="experience-title">Experience</h2></section>
    <section id="projects" class="page-section" aria-labelledby="projects-title"><h2 id="projects-title">Projects</h2></section>
    <section id="contact" class="page-section" aria-labelledby="contact-title"><h2 id="contact-title">Contact</h2></section>
  </main>
</template>

<style>
.page-section { min-height: 60vh; padding: 96px max(24px, calc((100vw - 1200px) / 2)); }
.page-section h2 { margin: 0; font-size: clamp(2rem, 5vw, var(--font-size-60)); letter-spacing: -0.06em; }
</style>
