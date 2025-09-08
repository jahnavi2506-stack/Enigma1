<template>
  <!-- Right Side - exactly 720x900 with vertical flow -->
  <div class="w-[720px] h-[900px] flex flex-col justify-center items-center pr-[80px] pl-[80px] gap-[8px]" style="background-color: #F6F5F0;">
    <!-- White container - 560x718 -->
    <div class="flex flex-col items-center w-[560px] h-[718px] relative bg-white px-6 pt-6 pb-6">

      <!-- ENIGMA LOGO - Centered -->
      <div class="flex justify-center items-center mb-[40px] mt-[20px]">
        <img src="/favicon.ico" alt="Enigma Logo" class="w-[166.13px] h-[48px] object-contain" />
      </div>

      <!-- Form Content Container - 400x526 hug -->
      <div class="w-[400px] h-[526px] flex flex-col items-center">
        <!-- Login Form -->
        <form @submit.prevent="login" class="flex flex-col items-center">

          <!-- Email Field -->
          <div class="w-[352px] mb-[24px]">
            <UFormGroup label="Email Address">
              <UInput
                v-model="email"
                type="email"
                placeholder="Email"
                required
                class="w-full"
              />
            </UFormGroup>
          </div>

          <!-- Password Field -->
          <div class="w-[352px] mb-[24px]">
            <UFormGroup label="Enter password">
              <UInput
                v-model="password"
                type="password"
                placeholder="Password"
                required
                class="w-full"
              />
              <template #help>
                <p class="text-xs text-gray-500 mt-1">Password must contain...</p>
              </template>
            </UFormGroup>
          </div>

          <!-- Login Button -->
          <UButton
            type="submit"
            color="primary"
            size="lg"
            class="w-[352px] h-[48px] rounded-[24px] mb-[16px]"
          >
            Login
          </UButton>

          <!-- Divider -->
          <div class="flex items-center text-center w-[352px] mb-[16px]">
            <div class="flex-1 border-b border-gray-300 mr-3"></div>
            <span class="text-black-500 text-sm">OR</span>
            <div class="flex-1 border-b border-gray-300 ml-3"></div>
          </div>

          <!-- Google Login -->
          <UButton
            type="button"
            variant="outline"
            size="lg"
            @click="googleLogin"
            class="w-[352px] h-[48px] mb-[16px]"
          >
            <template #leading>
              <img
                src="https://www.gstatic.com/firebasejs/ui/2.0.0/images/auth/google.svg"
                alt="Google logo"
                class="w-4 h-4"
              />
            </template>
            Continue with Google
          </UButton>
        </form>

        <!-- Links -->
        <div class="w-[352px] h-[64px] text-center text-sm mt-[8px] flex flex-col justify-center">
          <div class="mb-2">
            <ULink class="text-black-600">Forgot Password?</ULink>
            <span class="text-black-400 mx-1">?</span>
            <ULink class="text-black-600 underline">Reset Password</ULink>
          </div>
          <div>
            <span class="text-black-800">Don't have an account? <ULink class="underline">Signup</ULink></span>
          </div>
        </div>

        <!-- Terms -->
        <p class="w-[352px] text-[11px] text-black-500 text-center mt-[16px] leading-tight">
          By continuing, you agree that we create an account for you (unless already created),
          and accept our
          <ULink class="text-blue-800">Terms & Conditions</ULink> and
          <ULink class="text-blue-800">Privacy Policy</ULink>.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// form fields
const email = ref('')
const password = ref('')

// submit handlers
function login() {
  console.log('Logging in with:', email.value, password.value)
}

function googleLogin() {
  console.log('Google login clicked')
}
</script>
