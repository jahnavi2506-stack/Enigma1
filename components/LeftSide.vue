<template>
  <!-- Left Side - exactly 720x900 with specified layout -->
  <div class="w-[720px] h-[900px] flex flex-col items-center justify-center overflow-hidden pt-[8px] pr-[48px] pb-[8px] pl-[48px] gap-[32px]" style="background-color: #F6F5F0;">
    <!-- Image with dots container - 260×300 hug -->
    <div class="w-[260px] h-[300px] flex flex-col items-center justify-center">
      <!-- Image - exactly 260x260 -->
      <img
        src="/favicon.ico"
        alt="Left Side Image"
        class="w-[260px] h-[260px] object-contain"
      />

      <!-- Dots container - positioned below image with exact spacing -->
      <div class="flex items-center justify-center mt-[32px] space-x-[8px]">
        <div
          v-for="n in 3"
          :key="n"
          :class="n === activeIndex ? 'bg-gray-800' : 'bg-gray-300'"
          class="w-[8px] h-[8px] rounded-full"
        />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const activeIndex = ref(1)
let intervalId: NodeJS.Timeout

onMounted(() => {
  intervalId = setInterval(() => {
    activeIndex.value = (activeIndex.value % 3) + 1
  }, 3000)
})

onUnmounted(() => clearInterval(intervalId))
</script>
