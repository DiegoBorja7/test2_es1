<template>
  <div class="app">
    <CasinoView />
  </div>
</template>

<script>
import CasinoView from './view/CasinoView.vue'

export default {
  components: {
    CasinoView
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
  background: linear-gradient(135deg, #A67B5B 0%, #E8B4B8 35%, #C3B5E8 70%, #89CFF0 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
</style>
