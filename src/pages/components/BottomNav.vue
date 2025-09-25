<template>
  <!-- Bottom Navbar -->
  <div class="container-fixed bottom-4 inset-x-0 flex justify-center z-50">
    <div class="d-flex gap-8 justify-between items-center fixed bottom-1 left-1/2 -translate-x-1/2 rounded-full shadow-xl px10 py-3 w-[90%] max-w-md justify-between relative">
      <div
        v-for="(item, index) in navItems"
        :key="item.name"
        class="relative d-flex flex-col items-center flex-1 cursor-pointer"
        @click="setActive(index)"
      >
        <!-- Active Background (blob-like highlight) -->
        <div
          v-if="activeIndex === index"
          class="absolute -top-2 left-1/2 -translate-x-1/2 w-14 h-14 bg-indigo-500 rounded-full transition-all duration-300 shadow-md"
        />

        <!-- Icon + Label -->
        <RouterLink
          :to="item.path"
          class="d-flex flex-column justify-center align-center transition-all duration-300 relative z-10"
          :class="activeIndex === index ? 'text-white' : 'text-gray-600'"
        >
          <Icon
            :icon="item.icon"
            class="w-6 h-6"
          />
          <span class="text-menu mt-1 font-medium">{{ item.name }}</span>
        </RouterLink>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Icon } from '@iconify/vue'
import { ref } from 'vue'

const activeIndex = ref(0)

const navItems = [
  { name: 'Dashboard', icon: 'tabler:smart-home', path: '/dashboards' },
  { name: 'API Data', icon: 'tabler:link', path: '/dashboards/apidata' },
  { name: 'Analytics', icon: 'tabler:chart-bar', path: '/dashboards/analytics' },
  { name: 'Ecommerce', icon: 'tabler:shopping-cart', path: '/dashboards/ecommerce' },
  { name: 'Logistics', icon: 'tabler:truck', path: '/dashboards/logistics' },
]

const setActive = index => {
  activeIndex.value = index

  // router.push(navItems[index].path)
}
</script>

<style scoped>
.container-fixed {
  position: fixed;
  bottom: 0px;
  background: #2f3349;
  width: 100%;
}

.justify-between {
  justify-content: space-between;
}

.text-menu{
  font-size:10px;
}

.px10 {
    padding-right: 40px ;
    padding-left: 40px ;
}

@media (max-width:767px) {
  .px10 {
    padding-right: 10px ;
    padding-left: 10px;
}
}

@media (min-width:1025px) {
  .container-fixed {
    display: none;
  }
}
</style>
