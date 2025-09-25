<script setup>
definePage({
  meta: {
    action: 'read',
    subject: 'all',
  },
})
import ApiStatsCards from '@/pages/components/ApiStatsCards.vue'
import ProgressTrendChart from '@/pages/components/ProgressTrendChart.vue'
</script>

<template>
  <VCol
    cols="12"
    md="12"
    class="border-b"
  >
    <h1>API Data</h1>
  </VCol>

  <!-- data from api/data-1 -->
  <VRow class="mt-4">
    <h5>Data 1</h5>
    <VCol cols="12">
      <ApiStatsCards />
    </VCol>
  </VRow>

  <!-- data from api/data-2 -->

  <VRow class="mt-4">
    <h5>Data 2</h5>
    <VCol cols="12">
      <ProgressTrendChart />
    </VCol>
  </VRow>
</template>
