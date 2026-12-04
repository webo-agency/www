<template>
  <nav
    v-if="items && items.length > 1"
    aria-label="Breadcrumb"
    class="bg-green-gray"
  >
    <div class="px-5 tablet:px-10 desktop:px-20">
      <ol
        class="flex flex-wrap items-center mx-auto max-w-screen-desktop-wide py-3 text-xs text-gray-darker"
      >
        <li
          v-for="(item, index) in items"
          :key="item.path + index"
          class="flex items-center"
        >
          <span v-if="index > 0" class="mx-2 text-gray-dark" aria-hidden="true">/</span>
          <span
            v-if="index === items.length - 1"
            class="text-gray-dark"
            aria-current="page"
          >{{ item.name }}</span>
          <NuxtLink
            v-else
            :to="item.path"
            class="font-medium hover:text-green-main transition duration-200"
          >{{ item.name }}</NuxtLink>
        </li>
      </ol>
    </div>
  </nav>
</template>

<script setup>
defineProps({
  items: { type: Array, default: () => [] },
});
</script>
