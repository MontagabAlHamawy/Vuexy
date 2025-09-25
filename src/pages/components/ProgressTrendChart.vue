<script setup>
import { computed, onMounted, ref } from 'vue'
import { useTheme } from 'vuetify'

const isLoading = ref(true)
const apiError = ref(null)
const series = ref([])
const categories = ref([])

onMounted(async () => {
  try {
    const res = await fetch('https://api.fitcode.life/api/v1/test/data-2')
    const json = await res.json()
    if (!res.ok || json?.success !== true || !json?.data || !json?.data?.weights || !json?.data?.fats)
      throw new Error(json?.message || 'Failed to load trend data')

    const weightEntries = Object.entries(json.data.weights || {})
    const fatEntries = Object.entries(json.data.fats || {})

    const dateSet = new Set([...weightEntries.map(e => e[0]), ...fatEntries.map(e => e[0])])
    const dates = Array.from(dateSet).sort((a, b) => new Date(a) - new Date(b))

    const weightMap = Object.fromEntries(weightEntries)
    const fatMap = Object.fromEntries(fatEntries)

    const weights = dates.map(d => Number(weightMap[d] ?? null))
    const fats = dates.map(d => Number(fatMap[d] ?? null))

    categories.value = dates
    series.value = [
      { name: 'Weight (kg)', data: weights },
      { name: 'Fat (%)', data: fats },
    ]
  } catch (err) {
    apiError.value = (err && err.message) ? err.message : 'Request failed'
  } finally {
    isLoading.value = false
  }
})

const vuetifyTheme = useTheme()

const options = computed(() => {
  const palette = vuetifyTheme.current.value.colors
  const isDark = vuetifyTheme.current.value.dark

  return {
    chart: { toolbar: { show: false }, foreColor: palette['high-emphasis'] },
    stroke: { width: 3, curve: 'smooth' },
    xaxis: {
      categories: categories.value,
      labels: { style: { colors: palette['on-surface'] } },
      axisBorder: { color: palette['border-color'] },
      axisTicks: { color: palette['border-color'] },
    },
    yaxis: { labels: { style: { colors: palette['on-surface'] } } },
    markers: { size: 4 },
    legend: { show: true, labels: { colors: palette['high-emphasis'] } },
    grid: { borderColor: palette['border-color'] },
    tooltip: { theme: isDark ? 'dark' : 'light' },
  }
})
</script>

<template>
  <VCard title="Progress">
    <VCardText>
      <div
        v-if="isLoading"
        class="d-flex justify-center my-6"
      >
        <VProgressCircular
          indeterminate
          color="primary"
        />
      </div>

      <div
        v-else-if="apiError"
        class="text-error"
      >
        {{ apiError }}
      </div>

      <VueApexCharts
        v-else
        type="line"
        height="320"
        :options="options"
        :series="series"
      />
    </VCardText>
  </VCard>
</template>


