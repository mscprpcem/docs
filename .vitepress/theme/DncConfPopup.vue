<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const DNC_URL = 'https://dnc.mscprpcem.tech/'
const POPUP_STORAGE_KEY = 'msc_dnc26_popup_seen'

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
    class="dnc-popup-overlay"
    role="dialog"
    aria-modal="true"
    aria-label=".NET Conf 2026 Amravati"
    @click="closePopup"
  >
    <div class="dnc-popup-card" @click.stop>
      <button
        type="button"
        class="dnc-popup-close"
        aria-label="Close conference popup"
        @click="closePopup"
      >
        &times;
      </button>

      <div class="dnc-popup-header">
        <div class="dnc-popup-badge">
          <span class="dnc-popup-dot"></span>
          <span>REGISTRATIONS OPEN &bull; AMRAVATI</span>
        </div>
        <div class="dnc-popup-kicker">MSC PRPCEM PRESENTS</div>
        <div class="dnc-popup-title">
          .NET Conf <span class="dnc-popup-year">2026</span> Amravati
        </div>
        <div class="dnc-popup-tracks">
          GenAI &bull; GitHub Copilot &bull; Azure Cloud &bull; Modern .NET 11
        </div>
      </div>

      <div class="dnc-popup-body">
        <p class="dnc-popup-desc">
          Join Central India&apos;s premier Microsoft ecosystem developer summit for live MVP keynotes, AI &amp; Cloud sessions, and hands-on coding.
        </p>

        <div class="dnc-popup-meta">
          <span class="dnc-popup-pill">Jan 2–3, 2027</span>
          <span class="dnc-popup-pill">PRPCEM, Amravati</span>
        </div>

        <div class="dnc-popup-actions">
          <a :href="DNC_URL" class="dnc-popup-btn-primary" @click="closePopup">
            Visit .NET Conf 2026 &rarr;
          </a>
          <a :href="`${DNC_URL}tickets`" class="dnc-popup-btn-secondary" @click="closePopup">
            Get Passes &amp; Register
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

