<script setup>
import { computed, ref } from 'vue'
import ratuArtist from '@/assets/images/ratuArtist.webp'
import agnesmoArtist from '@/assets/images/agnesmoArtist.webp'
import arilassoArtist from '@/assets/images/arilassoArtist.webp'
import newYear2024 from '@/assets/images/Events/NewYear2024.webp'
import jakartaDalamWarna2025 from '@/assets/images/Events/JakartaDalamWarna2025.webp'
import hutPuteriIndonesia2024 from '@/assets/images/Events/HutPuteriIndonesia2024.webp'
import hutPuteriIndonesia2025 from '@/assets/images/Events/HutPuteriIndonesia2025.webp'
import hutBhayangkara2023 from '@/assets/images/Events/HutBhayangkara2023.webp'
import hutBhayangkara2024 from '@/assets/images/Events/HutBhayangkara2024.webp'
import hutBhayangkara2025 from '@/assets/images/Events/HutBhayangkara2025.webp'
import hutBhayangkara2026 from '@/assets/images/Events/HutBhayangkara2026.webp'
import aaji2021 from '@/assets/images/Events/AAJI2021.webp'
import aaji2022 from '@/assets/images/Events/AAJI2022.webp'
import aaji2023 from '@/assets/images/Events/AAJI2023.webp'
import aaji2024 from '@/assets/images/Events/AAJI2024.webp'
import astraLogo from '@/assets/images/Brand Logos/Astra.webp'
import bcaLogo from '@/assets/images/Brand Logos/BCA.webp'
import bniLogo from '@/assets/images/Brand Logos/BNI.webp'
import briLogo from '@/assets/images/Brand Logos/BRI.webp'
import cocaColaLogo from '@/assets/images/Brand Logos/Coca-Cola.webp'
import daikinLogo from '@/assets/images/Brand Logos/DAIKIN.webp'
import googleLogo from '@/assets/images/Brand Logos/Google.webp'
import im3Logo from '@/assets/images/Brand Logos/IM3.webp'
import mandiriLogo from '@/assets/images/Brand Logos/Mandiri.webp'
import manulifeLogo from '@/assets/images/Brand Logos/Manulife.webp'
import ocbcLogo from '@/assets/images/Brand Logos/OCBC.webp'
import pertaminaLogo from '@/assets/images/Brand Logos/pertamina.webp'
import plnLogo from '@/assets/images/Brand Logos/pln.webp'
import prudentialLogo from '@/assets/images/Brand Logos/Prudential.webp'
import telkomselLogo from '@/assets/images/Brand Logos/Telkomsel.webp'
import xlLogo from '@/assets/images/Brand Logos/xl.webp'
import zurichLogo from '@/assets/images/Brand Logos/Zurich.webp'

const artists = [
  { name: 'RATU', role: 'Additional Musician & Music Director', years: '2003 - 2019', image: ratuArtist },
  { name: 'AGNES MONICA', role: 'Additional Musician & Music Director', years: '2003 - 2007', image: agnesmoArtist },
  { name: 'ARI LASSO', role: 'Additional Musician & Music Director', years: '2006 - 2023', image: arilassoArtist },
]

const commercials = [
  ['Ale-ale', 'Duo Maia', 'FXLAeUyG_oA'],
  ['Permen Tolak Angin', 'Duo Maia', 'iiFisubWAKs'],
  ['Kuku Bima', 'Ari Lasso', 'Sct4aAuErmU'],
  ['Collamil', 'Maia Estianty, Ari Lasso, Judika', 'XFeGbULFAWg'],
  ['Daihatsu Luxio', 'Ari Lasso', '9t8vXCHYUs0'],
  ['Honda Beat', 'Dirly', 'hQvyNW1UcO4', 'RDhQvyNW1UcO4'],
  ['Honda Beat Street eSP', 'Al Ghazali', '872mL4ERYjY'],
  ['Coca-Cola', 'Duo Perussion', 'hrEInHR9y8U'],
].map(([title, artist, youtubeId, playlist]) => ({ title, artist, youtubeId, playlist }))

const events = [
  ['New Year Bundaran HI', '2024', newYear2024],
  ['HUT Bhayangkara', '2023', hutBhayangkara2023],
  ['HUT Bhayangkara', '2024', hutBhayangkara2024],
  ['HUT Bhayangkara', '2025', hutBhayangkara2025],
  ['HUT Bhayangkara', '2026', hutBhayangkara2026],
  ['HUT Puteri Indonesia', '2024', hutPuteriIndonesia2024],
  ['HUT Puteri Indonesia', '2025', hutPuteriIndonesia2025],
  ['Jakarta Dalam Warna', '2025', jakartaDalamWarna2025],
  ['AAJI', '2021', aaji2021],
  ['AAJI', '2022', aaji2022],
  ['AAJI', '2023', aaji2023],
  ['AAJI', '2024', aaji2024],
].map(([title, year, image]) => ({ title, year, image }))

const logos = [
  ['Astra', astraLogo], ['BCA', bcaLogo], ['BNI', bniLogo], ['BRI', briLogo],
  ['Coca-Cola', cocaColaLogo], ['DAIKIN', daikinLogo], ['Google', googleLogo],
  ['IM3', im3Logo], ['Mandiri', mandiriLogo], ['Manulife', manulifeLogo],
  ['OCBC', ocbcLogo], ['Pertamina', pertaminaLogo], ['PLN', plnLogo],
  ['Prudential', prudentialLogo], ['Telkomsel', telkomselLogo], ['XL', xlLogo], ['Zurich', zurichLogo],
].map(([name, image]) => ({ name, image }))
const loadedPlayers = ref(new Set())
const failedThumbnails = ref(new Set())
const eventsTrack = ref(null)

function loadPlayer(index) {
  loadedPlayers.value = new Set([...loadedPlayers.value, index])
}

function thumbnailUrl(item) {
  return `https://i.ytimg.com/vi/${item.youtubeId}/hqdefault.jpg`
}

function failThumbnail(index) {
  failedThumbnails.value = new Set([...failedThumbnails.value, index])
}

function scrollEvents(direction) {
  eventsTrack.value?.scrollBy({ left: direction * eventsTrack.value.clientWidth * 0.8, behavior: 'smooth' })
}

function embedUrl(item) {
  const query = item.playlist ? `?list=${item.playlist}` : ''
  return `https://www.youtube-nocookie.com/embed/${item.youtubeId}${query}`
}

function youtubeUrl(item) {
  return `https://www.youtube.com/watch?v=${item.youtubeId}`
}

const logoTrack = computed(() => [...logos, ...logos])
</script>

<template>
  <section id="experience" class="experience" aria-labelledby="experience-title">
    <header class="experience__header">
      <h2 id="experience-title">Experience</h2>
    </header>

    <div class="experience__inner">
      <section class="experience-group experience-group--artists" aria-labelledby="artists-title">
        <div class="experience-group__title">
          <h3 id="artists-title">Artist I've Worked With</h3>
          <span>01 - Artist Collaborations</span>
        </div>
        <article v-for="artist in artists" :key="artist.name" class="artist-row">
          <img :src="artist.image" :alt="`${artist.name} collaboration`" />
          <div class="artist-row__details"><h4>{{ artist.name }}</h4><p>{{ artist.role }}</p></div>
          <p class="artist-row__years">{{ artist.years }}</p>
        </article>
      </section>

      <section class="experience-group" aria-labelledby="commercial-title">
        <div class="experience-group__title">
          <h3 id="commercial-title">Brands &amp; Commercial</h3>
          <span>02 - Commercial Production</span>
        </div>
        <div class="commercial-grid">
          <article v-for="(item, index) in commercials" :key="item.title" class="commercial-card">
            <div class="commercial-card__media">
              <iframe v-if="loadedPlayers.has(index)" :src="embedUrl(item)" :title="`${item.title} YouTube player`" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />
              <button v-else type="button" class="commercial-card__load" :aria-label="`Load ${item.title} YouTube video`" @click="loadPlayer(index)">
                <img v-if="!failedThumbnails.has(index)" :src="thumbnailUrl(item)" :alt="`${item.title} video thumbnail`" @error="failThumbnail(index)" />
                <span class="commercial-card__play" aria-hidden="true">▶</span>
                <small>Load video</small>
              </button>
            </div>
            <div class="commercial-card__meta"><span>{{ item.title }}</span><span>{{ item.artist }}</span></div>
            <a class="commercial-card__fallback" :href="youtubeUrl(item)" target="_blank" rel="noopener noreferrer">Watch on YouTube</a>
          </article>
          <div class="commercial-card commercial-card--more"><span>many more..</span></div>
        </div>
      </section>

      <section class="experience-group experience-group--events" aria-labelledby="events-title">
        <div class="experience-group__title"><h3 id="events-title">Events &amp; Performances</h3><span>03 - Live &amp; Event Arrangements</span></div>
        <div class="events-carousel">
          <button type="button" class="events-carousel__control" aria-label="Previous events" @click="scrollEvents(-1)">‹</button>
          <div ref="eventsTrack" class="events-grid" tabindex="0" aria-label="Events and performances carousel">
            <article v-for="event in events" :key="`${event.title}-${event.year}`" class="event-card">
              <img class="event-card__placeholder" :src="event.image" :alt="`${event.title} ${event.year}`" />
              <div class="event-card__meta"><span>{{ event.year }}</span><strong>{{ event.title }}</strong></div>
            </article>
          </div>
          <button type="button" class="events-carousel__control" aria-label="Next events" @click="scrollEvents(1)">›</button>
        </div>
      </section>

      <p class="corporate-label">And corporate events for</p>
      <div class="logo-carousel" aria-label="Corporate clients">
        <div class="logo-carousel__track">
            <template v-for="(logo, index) in logoTrack" :key="`${logo.name}-${index}`">
              <img :src="logo.image" :alt="logo.name" />
            </template>
          </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.experience { color: var(--color-white); background: var(--color-black); letter-spacing: -0.1em; }
.experience__header { height: 60px; display: grid; place-items: center; border-bottom: .5px solid var(--color-white); }
.experience__header h2 { margin: 0; font-size: var(--font-size-20); font-weight: 600; }
.experience__inner { width: min(1200px, calc(100% - 48px)); margin: auto; padding: 20px 0 80px; }
.experience-group { margin-top: 20px; }
.experience-group__title { display: flex; justify-content: space-between; align-items: baseline; gap: 20px; }
.experience-group__title h3 { margin: 0; font-size: var(--font-size-30); font-weight: 600; }
.experience-group__title span { font-size: var(--font-size-18); font-weight: 300; }
.artist-row { display: grid; grid-template-columns: 270px 1fr auto; align-items: center; gap: 10px; min-height: 200.5px; padding: 10px 0; border-bottom: .5px solid var(--color-gray-400); }
.artist-row img { display: block; width: 270px; height: 180px; object-fit: cover; }
.artist-row h4, .artist-row p { margin: 0; }
.artist-row h4 { font-size: var(--font-size-22); font-weight: 600; }
.artist-row__details p { font-size: var(--font-size-18); font-weight: 300; }
.artist-row__years { padding-left: 40px; font-size: var(--font-size-30); font-weight: 300; white-space: nowrap; }
.commercial-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 10px; }
.commercial-card__media, .event-card__placeholder { display: block; width: 100%; aspect-ratio: 390 / 220; background: var(--color-gray-400); object-fit: cover; }
.commercial-card__media { position: relative; }
.commercial-card iframe { display: block; width: 100%; height: 100%; border: 0; }
.commercial-card__load { position: relative; display: grid; width: 100%; height: 100%; place-content: center; gap: 8px; border: 0; overflow: hidden; color: var(--color-white); background: transparent; cursor: pointer; }
.commercial-card__load img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.commercial-card__load::after { position: absolute; inset: 0; content: ''; background: rgb(0 0 0 / 35%); }
.commercial-card__play, .commercial-card__load small { position: relative; z-index: 1; }
.commercial-card__play { font-size: 32px; }
.commercial-card__load small { letter-spacing: normal; }
.commercial-card__meta { display: flex; justify-content: space-between; gap: 10px; margin-top: 10px; font-size: var(--font-size-14); font-weight: 300; }
.commercial-card__fallback { display: block; margin-top: 6px; font-size: 12px; letter-spacing: normal; }
.commercial-card--more { display: grid; place-items: center; min-height: 252px; font-size: var(--font-size-14); font-weight: 300; }
.events-carousel { display: grid; grid-template-columns: auto minmax(0, 1fr) auto; align-items: center; gap: 10px; margin-top: 10px; }
.events-carousel__control { width: 32px; height: 32px; border: 1px solid var(--color-gray-400); color: var(--color-white); background: transparent; cursor: pointer; }
.events-grid { display: grid; grid-auto-columns: calc((100% - 32px) / 5); grid-auto-flow: column; gap: 8px; overflow-x: auto; padding-bottom: 8px; scrollbar-width: none; -ms-overflow-style: none; scroll-snap-type: x mandatory; }
.events-grid::-webkit-scrollbar { display: none; }
.event-card { min-width: 0; scroll-snap-align: start; }
.event-card__meta { display: flex; justify-content: space-between; gap: 8px; margin-top: 8px; font-size: var(--font-size-14); font-weight: 300; letter-spacing: -0.08em; }
.event-card__meta strong { font-weight: 400; text-align: right; }
.corporate-label { margin: 30px 0 20px; font-size: var(--font-size-18); font-weight: 300; }
.logo-carousel { overflow: hidden; }
.logo-carousel__track { display: flex; width: max-content; gap: 40px; animation: logo-scroll 55s linear infinite; }
.logo-carousel__track img { display: block; width: 130px; height: 60px; object-fit: contain; }
@keyframes logo-scroll { to { transform: translateX(-50%); } }
@media (max-width: 800px) { .commercial-grid { grid-template-columns: repeat(2, 1fr); } .events-grid { grid-auto-columns: calc((100% - 8px) / 2); } .artist-row { grid-template-columns: 180px 1fr; } .artist-row img { width: 180px; height: 120px; } .artist-row__years { grid-column: 2; padding: 0; font-size: var(--font-size-20); } }
@media (max-width: 560px) { .experience__inner { width: min(100% - 40px, 390px); } .experience-group__title { display: block; } .experience-group__title span { display: block; margin-top: 6px; } .commercial-grid { grid-template-columns: 1fr; } .events-grid { grid-auto-columns: 100%; } .artist-row { grid-template-columns: 1fr; } .artist-row img { width: 100%; height: auto; aspect-ratio: 3 / 2; } .artist-row__years { grid-column: auto; } }
@media (prefers-reduced-motion: reduce) { .logo-carousel__track { animation: none; } }
</style>
