<script setup>
import logo from '@/assets/logo.svg'
import { RouterLink, useRoute } from 'vue-router';


const isActiveLink = (routePath)=>{
    const route = useRoute();
    return route.path === routePath;
}


</script>


<template>
  <nav class="bg-amber-500 border-b border-amber-700">
    <div class="mx-auto max-w-7xl px-2 sm:px-6 lg:px-8">
      <div class="flex h-20 items-center justify-between">
        <div class="flex flex-1 items-center justify-center md:items-stretch md:justify-start">
          <!-- Logo -->
          <RouterLink class="flex flex-shrink-0 items-center mr-4" to="/">
            <img class="h-10 w-auto" :src="logo" alt="Vue Jobs" />
            <span class="hidden md:block text-white text-3xl font-medium ml-2">Vue Jobs</span>
          </RouterLink>
          <div class="md:ml-auto">
            <div class="flex space-x-2 text-amber-50 text-md font-medium">
              <RouterLink to="/" :class="[isActiveLink('/') ? 'bg-amber-600' : 'hover:bg-amber-600 hover:text-amber-50', 'text-amber-50', 'px-3', 'py-1', 'rounded-md', 'capitalize']">Home</RouterLink>
              <RouterLink to="/jobs" :class="[isActiveLink('/jobs') ? 'bg-amber-600' : 'hover:bg-amber-600 hover:text-amber-50', 'text-amber-50', 'px-3', 'py-1', 'rounded-md', 'capitalize']">jobs</RouterLink>
              <RouterLink to="/jobs/add" :class="[isActiveLink('/jobs/add') ? 'bg-amber-600' : 'hover:bg-amber-600 hover:text-amber-50', 'text-amber-50', 'px-3', 'py-1', 'rounded-md', 'capitalize']">Add Jobs</RouterLink>
              
            </div>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>