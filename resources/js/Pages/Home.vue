<script setup lang="ts">
import Nav from '@/Shared/Nav.vue';

defineProps<{
  name: string,
  frameworks: [string]
}>();
</script>

<template>
<h1>Hello, {{ name }}</h1>
<Nav />
</template>
