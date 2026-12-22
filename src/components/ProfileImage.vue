<template>
  <img :src="image" class="profile" alt="Profile" />
</template>

<script setup>
defineProps({ image: String })
</script>
