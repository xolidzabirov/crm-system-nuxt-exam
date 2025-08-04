<template>
  <div>
    <section class="grid grid-cols-[1fr_6fr] min-h-[100vh]">
      <LayoutSidebar />
      <div class="">
        <slot />
      </div>
    </section>
  </div>
</template>

<script lang="ts" setup>
console.log("loaded");
</script>

<style lang="css" scoped></style>
