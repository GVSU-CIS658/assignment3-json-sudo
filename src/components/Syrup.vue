<template>
  <div class="syrup" :style="{ '--syrup-color': currentSyrup.color }"></div>
</template>

<script setup lang="ts">
import { currentSyrup } from "../stores/beverage";
</script>
