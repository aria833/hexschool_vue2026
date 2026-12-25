<script setup>
defineProps({
  brand: {
    type: String,
    default: "Product",
  },
  year: {
    type: [Number, String],
    default: 2026,
  },
});
</script>

<template>
  <footer class="border-top py-4 mt-5">
    <div
      class="container d-flex flex-wrap justify-content-between align-items-center gap-3"
    >
      <span class="text-body-secondary">
        Copyright &copy; {{ year }} {{ brand }}. All rights reserved.
      </span>
      <ul class="nav">
        <li class="nav-item">
          <a href="#" class="nav-link px-2 text-body-secondary">隱私權政策</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link px-2 text-body-secondary">服務條款</a>
        </li>
        <li class="nav-item">
          <a href="#" class="nav-link px-2 text-body-secondary">聯絡我們</a>
        </li>
      </ul>
    </div>
  </footer>
</template>
