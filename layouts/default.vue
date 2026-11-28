<template>
  <div
    class="min-h-screen w-full app-shell"
    :class="{ 'app-shell-ready': isReady }"
    style="position: relative; background: #f6f2e9;"
  >
    <div class="page-bg"></div>
    <div class="page-grid"></div>
    <div class="top-strip"></div>

    <nav class="nav">
      <nuxt-link to="/" class="nav-brand">
        <img src="/yimo-logo-gold.png" alt="YIMO" />
        <span class="nav-brand-name">YIMO</span>
      </nuxt-link>
      <div ref="menu" class="nav-dropdown nav-links">
        <button
          type="button"
          class="nav-dropdown-btn"
          :class="{ active: menuOpen }"
          aria-haspopup="true"
          :aria-expanded="menuOpen ? 'true' : 'false'"
          @click="menuOpen = !menuOpen"
        >
          Menu
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" :style="{ transform: menuOpen ? 'rotate(180deg)' : 'none', transition: 'transform 0.15s' }"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div v-show="menuOpen" class="nav-dropdown-menu" style="min-width: 11rem;" @click="menuOpen = false">
          <nuxt-link to="/archive" class="nav-dropdown-item">Archive</nuxt-link>
          <a href="https://graphwar.yimo-official.org" class="nav-dropdown-item">Graphwar</a>
          <a href="/#format" class="nav-dropdown-item">Format</a>
          <a href="/#people" class="nav-dropdown-item">Staff</a>
          <a href="/#faq" class="nav-dropdown-item">FAQ</a>
          <a href="/#sponsors" class="nav-dropdown-item">Sponsors</a>
          <a href="/#contact" class="nav-dropdown-item">Contact</a>
        </div>
      </div>
      <div class="nav-right">
        <a href="https://shop.yimo-official.org/" class="nav-link">Merch</a>
        <a href="https://discord.gg/fkyDZvDMKT" target="_blank" rel="noopener" class="nav-link hidden md:inline-flex" aria-label="Discord">
          <img src="/Discord-Logo-Black.png" alt="Discord" style="height:28px;width:28px;object-fit:contain;opacity:0.75;" />
        </a>
        <a href="https://www.instagram.com/yimocomp_/" target="_blank" rel="noopener" class="nav-link hidden md:inline-flex" aria-label="Instagram">
          <svg xmlns="http://www.w3.org/2000/svg" width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
        </a>
        <a href="https://forms.gle/7KyseMi5twVhwzww9" target="_blank" rel="noopener noreferrer" class="nav-register">Register</a>
      </div>
    </nav>

    <main style="position: relative; z-index: 1;">
      <Nuxt />
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return { isReady: false, menuOpen: false };
  },
  watch: {
    $route() {
      this.menuOpen = false;
    },
  },
  beforeDestroy() {
    document.removeEventListener('click', this.onDocClick);
    document.removeEventListener('keydown', this.onKeydown);
  },
  methods: {
    onDocClick(e) {
      if (this.menuOpen && this.$refs.menu && !this.$refs.menu.contains(e.target)) {
        this.menuOpen = false;
      }
    },
    onKeydown(e) {
      if (e.key === 'Escape') this.menuOpen = false;
    },
  },
  mounted() {
    document.addEventListener('click', this.onDocClick);
    document.addEventListener('keydown', this.onKeydown);
    // Wait a frame so the browser has actually painted the opacity:0 state
    // before we transition it, then reveal the app with a soft fade instead
    // of a hard pop the instant Vue finishes mounting.
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        this.isReady = true;
      });
    });
  },
};
</script>

<style scoped>
.app-shell {
  opacity: 0;
  transition: opacity 0.35s ease;
}
.app-shell-ready {
  opacity: 1;
}
@media (prefers-reduced-motion: reduce) {
  .app-shell {
    opacity: 1;
    transition: none;
  }
}
</style>
