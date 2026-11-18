<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const activeLink = ref('home')
const navigation = ref(null)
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
          requestAnimationFrame(centerActiveLink)
        }
      })
    },
    { rootMargin: '-60px 0px -60% 0px' },
  )
  links.forEach((link) => {
    const section = document.querySelector(link.target)
    if (section) observer.observe(section)
  })
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})

function centerActiveLink() {
  navigation.value?.querySelector('[aria-current="true"]')?.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' })
}

function navigate(link, event) {
  event.preventDefault()
  document.querySelector(link.target)?.scrollIntoView({ behavior: 'smooth' })
  history.pushState({}, '', link.href)
  requestAnimationFrame(centerActiveLink)
}
</script>

<template>
  <header class="site-header">
    <div class="site-header__inner">
      <nav id="site-navigation" ref="navigation" class="site-header__nav" aria-label="Main navigation">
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
