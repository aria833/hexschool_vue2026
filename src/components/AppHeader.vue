<script setup>
defineProps({
  title: {
    type: String,
    default: "產品管理後台",
  },
});
</script>

<template>
  <header class="navbar bg-body-tertiary border-bottom mb-4">
    <div class="container">
      <span class="navbar-brand fw-semibold mb-0">{{ title }}</span>
    </div>
  </header>
</template>
