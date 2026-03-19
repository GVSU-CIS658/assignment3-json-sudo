<template>
  <div class="froth">
    <div v-for="n in 5" :key="n" class="foam" :style="{ backgroundColor: currentCreamer.color }"></div>
  </div>
</template>

<script setup lang="ts">
import { currentCreamer } from "../stores/beverage";
</script>
