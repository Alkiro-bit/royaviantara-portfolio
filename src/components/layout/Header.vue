<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const isMenuOpen = ref(false)
const activeLink = ref('home')
const links = [
  { label: 'Home', href: 'Home', target: '#home' },
  { label: 'About', href: 'About', target: '#about' },
  { label: 'Experience', href: 'Experience', target: '#experience' },
  { label: 'Projects', href: 'Projects', target: '#projects' },
  { label: 'Contact', href: 'Contact', target: '#contact' },
]

let observer

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeLink.value = entry.target.id
        }
      })
    },
    { rootMargin: '-60px 0px -60% 0px' },
  )
  links.forEach((link) => {
    const section = document.querySelector(link.href)
    if (section) observer.observe(section)
  })
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})

function closeMenu() {
  isMenuOpen.value = false
}

function navigate(link, event) {
  event.preventDefault()
  closeMenu()
  document.querySelector(link.target)?.scrollIntoView({ behavior: 'smooth' })
  history.pushState({}, '', link.href)
}
</script>

<template>
  <header class="site-header">
    <div class="site-header__inner">
      <button class="site-header__toggle" type="button" :aria-expanded="isMenuOpen" aria-controls="site-navigation" aria-label="Toggle navigation menu" @click="isMenuOpen = !isMenuOpen">
        <span aria-hidden="true"></span><span aria-hidden="true"></span>
      </button>
      <nav id="site-navigation" class="site-header__nav" :class="{ 'site-header__nav--open': isMenuOpen }" aria-label="Main navigation">
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
          :aria-current="activeLink === link.target.slice(1) ? 'true' : undefined"
          @click="navigate(link, $event)"
        >{{ link.label }}</a>
      </nav>
    </div>
  </header>
</template>
