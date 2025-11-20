<template>
  <el-config-provider>
    <div class="app-root">
      <h2>真男人就下100层 - H5 Demo</h2>
      <Game />
    </div>
  </el-config-provider>
</template>

<script setup lang="ts">
import Game from './components/Game.vue'
</script>

<style scoped>
.app-root {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  padding: 24px;
  background: #020617;
  color: #e5e7eb;
}
</style>
