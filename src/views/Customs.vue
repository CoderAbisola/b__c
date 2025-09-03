<template>
  <div class="nav1">
    <AppNavbar />
  </div>
  <div class="announcement">
    <h1>lalalalaallalalalal</h1>
  </div>
</template>

<script>
import AppNavbar from '@/components/AppNavbar.vue'

export default {
  name: 'AboutPage',
  components: { AppNavbar }
}
</script>

<style>
.about { margin-top: var(--navbar-height, 4rem); }

</style>