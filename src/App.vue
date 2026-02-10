<template>
  <div id="app">
    <router-view />
  </div>
</template>

<script setup>
// No additional logic needed - router handles everything
</script>

<style>
/* Global styles */


body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background: #0a0e27;
}

#app {
  width: 100%;
  min-height: 100vh;
}

/* Smooth scrolling */
html {
  scroll-behavior: smooth;
}
</style>