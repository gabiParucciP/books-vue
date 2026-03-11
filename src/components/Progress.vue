<script setup>
import { computed } from "vue";

const props = defineProps(["books"]);

const booksDone = computed(() => {
  return props.books.filter((book) => book.done).length;
});
</script>

<template>
  <div>
    <h2>Progress</h2>
    <p>{{ booksDone }} / {{ books.length }}</p>
  </div>
</template>
