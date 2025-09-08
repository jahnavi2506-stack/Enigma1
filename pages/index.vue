<template>
  <!-- Main Container - 1440x900 hug -->
  <div class="w-[1440px] h-[900px] flex overflow-hidden mx-auto">
    <!-- Left Side - 720x900 -->
    <LeftSide />

    <!-- Right Side - 720x900 -->
    <LoginForm />
  </div>
</template>

<script setup lang="ts">
// Page setup for login
useHead({
  title: 'Enigma Login',
  meta: [
    { name: 'description', content: 'Login to Enigma Community' }
  ]
})
</script>

<style scoped>
body {
  margin: 0;
  padding: 0;
  overflow: hidden;
  width: 100vw;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f8f9fa;
}
</style>
