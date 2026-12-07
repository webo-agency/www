<template>
  <div class="relative py-10 tablet:py-[60px] desktop:py-[70px] overflow-hidden">
    <div class="flex flex-col tablet:flex-row gap-8 tablet:gap-[60px] desktop:gap-[75px] relative z-10">
      <div class="shrink-0 tablet:basis-[276px] text-gray-darker">
        <div class="relative w-[218px] mb-5">
          <nuxt-picture
            v-if="imgUrl"
            :src="imgUrl"
            :img-attrs="{ class: 'size-[218px] rounded-full object-cover', alt: name }"
          />
          <svg class="absolute -bottom-1 -right-1" xmlns="http://www.w3.org/2000/svg" width="83" height="83" viewBox="0 0 83 83" fill="none">
            <path d="M49.8055 83H0V0H83V49.7915C83 68.1173 68.1172 83 49.8055 83Z" fill-rule="evenodd" clip-rule="evenodd" fill="#DEE7E5"/>
          </svg>          
        </div>
        <h1 v-if="name" class="!mb-1 text-xl desktop:!text-[30px] !leading-tight font-semibold">{{ name }}</h1>
        <p v-if="role" class="!mb-4 text-base">{{ role }}</p>
        <a
          v-if="linkedin"
          :href="linkedin"
          target="_blank"
          rel="noopener noreferrer nofollow"
          aria-label="LinkedIn"
          class="inline-flex size-6 items-center justify-center hover:text-green-main transition duration-200"
        >
          <svg class="fill-current" width="18" height="19" viewBox="0 0 24 25" xmlns="http://www.w3.org/2000/svg">
            <path d="M0.464516 25H5.10968V7.65625H0.464516V25ZM2.7871 0C1.23871 0 0 1.25 0 2.8125C0 4.375 1.23871 5.625 2.7871 5.625C4.33548 5.625 5.57419 4.375 5.57419 2.8125C5.57419 1.25 4.33548 0 2.7871 0ZM13.0065 10.3125V7.65625H8.36129V25H13.0065V16.0938C13.0065 11.0938 19.3548 10.7812 19.3548 16.0938V25H24V14.375C24 5.9375 15.1742 6.25 13.0065 10.3125Z" />
          </svg>
        </a>
      </div>

      <div class="grow max-w-[940px] text-gray-darker">
        <div v-if="$slots.default" class="[&_p]:!text-base [&_p]:!mb-4 [&_p]:!leading-relaxed">
          <ContentSlot :use="$slots.default" unwrap />
        </div>
        <a v-if="backLink" :href="backLink" class="mt-2 inline-flex items-center gap-2">
          <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 15 15" fill="none">
            <path d="M13.75 13.75L0.75 0.75M0.75 0.75V13.23M0.75 0.75H13.23" stroke="#06CEAF" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span class="text-green-main font-semibold text-sm">{{ backLabel }}</span>
        </a>
      </div>
    </div>

    <svg class="hidden tablet:block absolute bottom-0 right-[8%] z-0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="121" height="122" viewBox="0 0 121 122" fill="none">
      <use xlink:href="#stroke0_9680_28912" fill="#ECF6F4"/>
      <use xlink:href="#stroke0_9680_28912" fill="black" fill-opacity="0.06"/>
      <defs>
      <path id="stroke0_9680_28912" d="M0 122V109.75C0 49.1644 48.6523 0 108.59 0H120.729V39.9059C120.428 39.906 120.127 39.906 119.825 39.906C70.7715 39.906 39.4903 71.5167 39.4903 121.087V122H0Z" fill-rule="evenodd" clip-rule="evenodd"/>
      </defs>
    </svg>    
  </div>
</template>

<script setup>
defineProps({
  imgUrl: String,
  name: String,
  role: String,
  linkedin: String,
  backLink: { type: String, default: '/blog/' },
  backLabel: { type: String, default: 'Powrót do bloga' },
})
</script>
