<script setup>
import Header from './components/layout/Header.vue'
import Hero from './components/sections/Hero.vue'
import About from './components/sections/About.vue'
import Experience from './components/sections/Experience.vue'
import Projects from './components/sections/Projects.vue'
import Contact from './components/sections/Contact.vue'
import './styles/base.css'
</script>

<template>
  <Header />
  <main>
    <Hero />
    <About />
    <Experience />
    <Projects />
    <Contact />
  </main>
</template>

<style>
.page-section { min-height: 60vh; padding: 96px max(24px, calc((100vw - 1200px) / 2)); }
.page-section h2 { margin: 0; font-size: clamp(2rem, 5vw, var(--font-size-60)); letter-spacing: -0.06em; }
</style>
