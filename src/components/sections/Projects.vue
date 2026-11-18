<script setup>
import { ref } from 'vue'
import sangJuara from '@/assets/images/Album Cover/SangJuara.webp'
import mahakarya from '@/assets/images/Album Cover/MahakaryaAnakBangsa.webp'
import bababa from '@/assets/images/Album Cover/Bababa.webp'
import zavi from '@/assets/images/Album Cover/Zavi.webp'
import background from '@/assets/images/ProjectsPageBg.webp'

const albums = [
  { title: 'Sang Juara - Duo Maia', role: 'as Co Music Producer', image: sangJuara, align: 'left' },
  { title: 'Mahakarya Anak Bangsa - Duo Maia', role: 'as Co Music Producer', image: mahakarya, align: 'right' },
  { title: 'Bababa Kids Indonesia', role: 'as Music Producer', image: bababa, align: 'left' },
  { title: 'Zavi', role: 'as Music Arranger', image: zavi, align: 'right' },
]

const songs = [
  ['Indonesia Pasti Bisa', 'Ari Lasso, feat. Andra Ramadhan', 'kCD-PjFszew'],
  ["You're Not Alone", 'Andra Ramadhan Project', 'qz2saXIR_sQ'],
  ['With You', 'Andra Ramadhan Project', 'P6FwtfIY8R0'],
  ['Running Away', 'Andra Ramadhan Project', 'Xk9UrCl4yKs'],
  ['Penantian Rahasia', 'Pasto', 'Bfm-RW0yKac'],
  ['Lihat Saja Nanti', 'GIA', 'x1wJvJW-ebY'],
  ['Hanya Aku', 'GIA', 'LcjYL1jeep8'],
  ['Bulan Yang Sama', 'The OX', 'qX58guZThKY'],
].map(([title, artist, id]) => ({ title, artist, id, playing: ref(false) }))

function youtubeUrl(song) {
  return `https://www.youtube.com/watch?v=${song.id}`
}
</script>

<template>
  <section id="projects" class="projects" :style="{ '--projects-background': `url(${background})` }" aria-labelledby="projects-title">
    <div class="projects__header"><h2 id="projects-title">Projects</h2></div>
    <div class="projects__content">
      <div class="projects__title"><h3>Albums &amp; Productions</h3><span>Artists and Children’s Music</span></div>
      <div class="albums">
        <article v-for="album in albums" :key="album.title" class="album" :class="`album--${album.align}`">
          <img :src="album.image" :alt="album.title" />
          <div><h4>{{ album.title }}</h4><p>{{ album.role }}</p></div>
        </article>
      </div>
      <div class="projects__title projects__title--songs"><h3>Songs</h3><span>Artists and Children’s Music</span></div>
      <div class="songs">
        <article v-for="song in songs" :key="song.id" class="song">
          <div class="song__media">
            <iframe v-if="song.playing.value" :src="`https://www.youtube-nocookie.com/embed/${song.id}?autoplay=1`" :title="`${song.title} YouTube preview`" allow="autoplay; encrypted-media; picture-in-picture" allowfullscreen />
            <button v-else type="button" :aria-label="`Play ${song.title}`" @click="song.playing.value = true">
              <img :src="`https://i.ytimg.com/vi/${song.id}/hqdefault.jpg`" :alt="`${song.title} thumbnail`" />
              <span aria-hidden="true">▶</span>
            </button>
          </div>
          <div class="song__meta"><h4>{{ song.title }}</h4><p>{{ song.artist }}</p><a :href="youtubeUrl(song)" target="_blank" rel="noopener noreferrer">Watch on YouTube</a></div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects { position: relative; min-height: 1024px; overflow: hidden; color: #fff; background: #000; letter-spacing: -.1em; }
.projects::before { position: absolute; inset: 0; background: var(--projects-background) center / cover no-repeat; content: ''; opacity: .2; }
.projects__header, .projects__content { position: relative; }
.projects__header { height: 60px; display: grid; place-items: center; border-bottom: .5px solid #fff; background: #000; }
.projects h2, .projects h3, .projects h4, .projects p { margin: 0; }
.projects h2, .projects h3 { font-size: 20px; font-weight: 600; }
.projects__content { width: min(1200px, calc(100% - 48px)); margin: auto; padding: 20px 0; }
.projects__title { display: flex; justify-content: space-between; align-items: baseline; gap: 20px; }
.projects__title span { font-size: 18px; font-weight: 300; }
.albums { display: grid; grid-template-columns: 1fr 1fr; gap: 10px 40px; padding: 10px 40px 0; }
.album { display: flex; align-items: center; gap: 10px; min-height: 200px; }
.album--right { flex-direction: row-reverse; text-align: right; }
.album img { width: 200px; height: 200px; object-fit: cover; }
.album h4 { font-size: 20px; font-weight: 600; }.album p { font-size: 18px; font-weight: 300; }
.projects__title--songs { margin-top: 10px; }.songs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px 25px; padding: 10px 40px 0; }
.song__media { aspect-ratio: 261 / 146; background: #a3a3a3; }.song__media button, .song__media iframe { display: block; width: 100%; height: 100%; border: 0; }.song__media button { position: relative; padding: 0; overflow: hidden; color: #fff; background: #a3a3a3; cursor: pointer; }.song__media img { width: 100%; height: 100%; object-fit: cover; }.song__media button::after { position: absolute; inset: 0; content: ''; background: #0005; }.song__media span { position: absolute; z-index: 1; inset: 50% auto auto 50%; transform: translate(-50%, -50%); font-size: 28px; }.song__meta { position: relative; min-height: 48px; padding: 7px; border: .5px solid #fff; background: #000; }.song__meta h4 { font-size: 18px; font-weight: 600; }.song__meta p { font-size: 12px; font-weight: 300; }.song__meta a { position: absolute; overflow: hidden; width: 1px; height: 1px; clip: rect(0 0 0 0); }
@media (max-width: 800px) { .albums, .songs { grid-template-columns: repeat(2, 1fr); padding-inline: 0; }.album img { width: 140px; height: 140px; }.album { min-height: 140px; } }
@media (max-width: 560px) { .projects { min-height: auto; }.projects__title { display: block; }.projects__title span { display: block; margin-top: 6px; }.albums, .songs { grid-template-columns: 1fr; }.album--right { flex-direction: row; text-align: left; }.album img { width: 45%; height: auto; aspect-ratio: 1; } }
</style>
