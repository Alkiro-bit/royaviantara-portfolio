<script setup>
import { Icon } from '@iconify/vue'
import contactBackground from '@/assets/images/ContactPageBg.webp'
import contactPhoto from '@/assets/images/ContactPhoto.webp'
</script>

<template>
  <section id="contact" class="contact" :style="{ '--contact-background': `url(${contactBackground})` }" aria-labelledby="contact-title">
    <div class="contact__inner">
      <div class="contact__photo">
        <img :src="contactPhoto" alt="Roy Aviantara performing at a keyboard" />
      </div>
      <div class="contact__details">
        <h2 id="contact-title">Contact</h2>
        <div class="contact__links">
          <a href="mailto:roy.aviantara@gmail.com" aria-label="Email Roy Aviantara">
            <Icon icon="logos:google-gmail" aria-hidden="true" />
            <span>roy.aviantara@gmail.com</span>
          </a>
          <a href="https://wa.me/62817716195" target="_blank" rel="noreferrer" aria-label="Contact Roy Aviantara on WhatsApp">
            <Icon icon="logos:whatsapp-icon" class="contact__whatsapp" aria-hidden="true" />
            <span>+62 817-7161-95</span>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style>
.contact {
  position: relative;
  min-height: calc(100vh - 60px);
  overflow: hidden;
  color: var(--color-white);
  background: var(--color-black);
}

.contact::before {
  position: absolute;
  inset: 0;
  background: var(--contact-background) center / cover no-repeat;
  content: '';
  opacity: 0.12;
}

.contact__inner {
  position: relative;
  display: grid;
  grid-template-columns: 500px 660px;
  align-items: center;
  gap: var(--space-40);
  width: min(1200px, calc(100% - 48px));
  min-height: calc(100vh - 60px);
  margin-inline: auto;
}

.contact__photo {
  width: 500px;
  height: 334px;
}

.contact__photo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.contact__details h2 {
  margin: 0 0 20px;
  font-size: clamp(44px, 4.17vw, var(--font-size-60));
  font-weight: 600;
  letter-spacing: -0.1em;
  line-height: 0.9;
}

.contact__links {
  display: grid;
  gap: var(--space-6);
}

.contact__links a {
  display: flex;
  align-items: center;
  gap: 30px;
  color: inherit;
  font-size: clamp(22px, 2.08vw, var(--font-size-30));
  font-weight: 300;
  letter-spacing: -0.1em;
  line-height: 0.9;
  text-decoration: none;
}

.contact__links a:hover span,
.contact__links a:focus-visible span { text-decoration: underline; }
.contact__links svg { flex: 0 0 38px; width: 38px; height: 38px; }
.contact__whatsapp { color: #00c853; }

@media (max-width: 900px) {
  .contact__inner { grid-template-columns: minmax(0, 500px) minmax(0, 1fr); }
  .contact__photo { width: 100%; height: auto; aspect-ratio: 500 / 334; }
}

@media (max-width: 720px) {
  .contact__inner {
    grid-template-columns: 1fr;
    gap: var(--space-30);
    min-height: auto;
    padding-block: var(--space-60);
  }
  .contact__details h2 { margin-bottom: var(--space-20); }
}
</style>
