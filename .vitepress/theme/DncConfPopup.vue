<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const DNC_URL = 'https://dnc.mscprpcem.tech/'
const POPUP_STORAGE_KEY = 'msc_dnc26_popup_seen'

const TRACKS = [
  'Generative AI & Agents',
  'GitHub Copilot & DevOps',
  'Azure Cloud Architecture',
  'Modern .NET 11',
]

const HIGHLIGHTS = [
  'MVP Keynotes & Live Workshops',
  'Welcome Kit, Swags & Meals',
  'Open Source & Gaming Zones',
  'Verified Cert + 1-Yr .xyz & Packt',
]

const isOpen = ref(false)
let openTimer = null

const closePopup = () => {
  try {
    sessionStorage.setItem(POPUP_STORAGE_KEY, 'true')
  } catch {
    // Ignore storage restrictions
  }
  isOpen.value = false
}

const onKeyDown = (event) => {
  if (event.key === 'Escape' && isOpen.value) {
    closePopup()
  }
}

onMounted(() => {
  try {
    if (sessionStorage.getItem(POPUP_STORAGE_KEY)) return
  } catch {
    // Ignore storage restrictions
  }

  openTimer = setTimeout(() => {
    try {
      sessionStorage.setItem(POPUP_STORAGE_KEY, 'true')
    } catch {
      // Ignore storage restrictions
    }
    isOpen.value = true
  }, 1100)

  window.addEventListener('keydown', onKeyDown)
})

onBeforeUnmount(() => {
  if (openTimer) clearTimeout(openTimer)
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', onKeyDown)
  }
})
</script>

<template>
  <div
    v-if="isOpen"
    class="dnc-modal-overlay"
    role="dialog"
    aria-modal="true"
    aria-label=".NET Conf 2026 Amravati"
    @click="closePopup"
  >
    <div class="dnc-modal-card" @click.stop>
      <button
        type="button"
        class="dnc-modal-close"
        aria-label="Close conference popup"
        @click="closePopup"
      >
        &times;
      </button>

      <!-- Official Poster Showcase -->
      <div class="dnc-modal-poster-col">
        <div class="dnc-modal-poster-tag">
          <span class="dnc-modal-poster-dot"></span>
          <span>Registrations Open &bull; Amravati</span>
        </div>
        <a :href="DNC_URL" class="dnc-modal-poster-link" @click="closePopup">
          <img
            src="/dnc26-poster.png"
            alt=".NET Conf 2026 Amravati Official Conference Poster"
            class="dnc-modal-poster-img"
          />
        </a>
      </div>

      <!-- Conference Details & CTAs -->
      <div class="dnc-modal-body-col">
        <div>
          <div class="dnc-modal-kicker">Flagship Developer Summit</div>

          <h3 class="dnc-modal-title">
            .NET Conf <span class="dnc-modal-title-accent">2026</span> Amravati
          </h3>

          <p class="dnc-modal-subtitle">
            Central India&apos;s flagship 2-day Microsoft ecosystem conference bringing MVPs, live coding workshops, swags, and verified credentials to PRPCEM.
          </p>

          <div class="dnc-modal-meta">
            <span class="dnc-modal-meta-pill">Jan 2–3, 2027 (9 AM – 6 PM)</span>
            <span class="dnc-modal-meta-pill">Swami Vivekanand Auditorium, PRPCEM</span>
          </div>

          <p class="dnc-modal-section-label">Core Summit Tracks</p>
          <div class="dnc-modal-tracks">
            <span v-for="track in TRACKS" :key="track" class="dnc-modal-track-chip">
              {{ track }}
            </span>
          </div>

          <p class="dnc-modal-section-label">Summit Highlights &amp; Perks</p>
          <ul class="dnc-modal-highlights">
            <li v-for="item in HIGHLIGHTS" :key="item" class="dnc-modal-highlight-item">
              <span class="dnc-modal-highlight-check">&#10003;</span>
              <span>{{ item }}</span>
            </li>
          </ul>

          <div class="dnc-modal-pass-strip">
            <span>Delegate Passes from &#8377;250 (Regular &#8377;250 &bull; VIP All-Access &#8377;500)</span>
          </div>
        </div>

        <div class="dnc-modal-actions">
          <a :href="DNC_URL" class="dnc-modal-btn-primary" @click="closePopup">
            <span>Explore &amp; Register at dnc.mscprpcem.tech &rarr;</span>
          </a>
          <div class="dnc-modal-btn-row">
            <a :href="`${DNC_URL}tickets`" class="dnc-modal-btn-secondary" @click="closePopup">
              Book Passes
            </a>
            <a :href="`${DNC_URL}tracks`" class="dnc-modal-btn-secondary" @click="closePopup">
              View Tracks &amp; Speakers
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
