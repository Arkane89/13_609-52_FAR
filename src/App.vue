<script setup>
import { RouterView } from 'vue-router'
import VFooter from './components/VFooter.vue';
import VHeader from './components/VHeader.vue';
</script>

<template>
  <VHeader/>
    <RouterView />
  <VFooter/>
</template>

<style scoped>

</style>
