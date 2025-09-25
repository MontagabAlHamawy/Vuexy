<script setup>
import { onMounted, ref } from 'vue'

const isLoading = ref(true)
const apiError = ref(null)
const items = ref([])

onMounted(async () => {
  try {
    const res = await fetch('https://api.fitcode.life/api/v1/test/data-1')
    const json = await res.json()
    if (!res.ok || json?.success !== true || !Array.isArray(json?.data))
      throw new Error(json?.message || 'Failed to load data')
    items.value = json.data
  } catch (err) {
    apiError.value = (err && err.message) ? err.message : 'Request failed'
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <VCard>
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

      <VRow
        v-else
        class="match-height"
      >
        <VCol
          v-for="item in items"
          :key="item.title"
          cols="12"
          sm="6"
          md="3"
        >
          <VCard>
            <VCardText>
              <div class="d-flex align-center gap-4">
                <VAvatar
                  :color="item.color"
                  variant="tonal"
                  rounded
                  size="44"
                >
                  <VIcon
                    :icon="item.icon"
                    size="28"
                  />
                </VAvatar>

                <div class="d-flex flex-column">
                  <h5 class="text-h5">
                    {{ item.currentValue }} {{ item.unit }}
                  </h5>
                  <div class="text-sm">
                    {{ item.title }}
                  </div>
                </div>

                <VSpacer />

                <VChip
                  :color="item.color"
                  label
                  size="small"
                >
                  {{ item.differenceValue }}
                </VChip>
              </div>
            </VCardText>
          </VCard>
        </VCol>
      </VRow>
    </VCardText>
  </VCard>
</template>


