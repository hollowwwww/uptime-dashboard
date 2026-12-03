<template>
  <div class="flex justify-between items-center gap-3 relative z-20">
    <div class="flex items-center gap-3 min-w-0">
      <img src="/logo.svg" alt="Logo" class="w-8 h-8 sm:w-10 sm:h-10 rounded-full ring-2 ring-white/40 shadow-lg" />
      <h1 class="mirror-title text-lg sm:text-2xl font-extrabold tracking-wide truncate">{{ title }}</h1>
    </div>
    <div class="flex items-center gap-2 sm:gap-3">
      <button @click="refreshData" :disabled="isRefreshing"
        class="glass-button glass-button-primary h-9 px-3 sm:px-4">
        <Icon icon="ph:arrows-counter-clockwise-bold" class="w-4 h-4 transition-all"
          :class="isRefreshing ? 'animate-spin' : ''" />
        <span class="hidden sm:block text-sm">{{ t('common.refreshIn') }} {{ formatTime(countdown) }}</span>
      </button>
      <div ref="sortRef" class="glass-button-group">
        <button @click="toggleOrder" :title="t(sort.order === 'asc' ? 'sort.desc' : 'sort.asc')"
          class="glass-button h-9 w-9 border-r border-white/15">
          <Icon :icon="sort.order === 'asc' ? 'ph:sort-ascending-bold' : 'ph:sort-descending-bold'" class="w-4 h-4" />
        </button>
        <button @click.stop="sortOpen = !sortOpen" class="glass-button h-9 px-3">
          <span class="hidden sm:inline-block sm:w-10 sm:text-center text-sm">{{ sortLabel }}</span>
          <Icon icon="ph:caret-down-bold" class="w-3 h-3 shrink-0 transition-transform" :class="sortOpen ? 'rotate-180' : ''" />
        </button>
        <div v-if="sortOpen" class="glass-dropdown absolute inset-x-0 top-full z-50 mt-2 py-1">
          <button v-for="o in SORT_KEYS" :key="o" @click="pickKey(o)"
            class="glass-menu-item" :class="sort.key === o ? 'is-active' : ''">
            <Icon :icon="KEY_ICON[o]" class="hidden sm:block w-4 h-4 shrink-0" />
            {{ t(`sort.${o}`) }}
          </button>
        </div>
      </div>
      <button @click="$emit('toggle-theme')" class="glass-button glass-icon-button group">
        <div class="relative h-5 w-5">
          <Icon icon="bi:sun" class="w-5 h-5 absolute transition-all duration-500 transform text-amber-300"
            :class="isDark ? 'translate-y-0 opacity-100' : 'translate-y-full opacity-0'" />
          <Icon icon="bi:moon" class="w-5 h-5 absolute transition-all duration-500 transform text-indigo-300"
            :class="isDark ? '-translate-y-full opacity-0' : 'translate-y-0 opacity-100'" />
        </div>
      </button>
      <button @click="$emit('toggle-language')" class="glass-button glass-icon-button">
        <span class="text-xs font-bold text-sky-600 dark:text-sky-300">{{ locale === 'zh-CN' ? 'EN' : '中' }}</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { Icon } from '@iconify/vue'

const { t, locale } = useI18n()
const props = defineProps({
  title: { type: String, required: true },
  isRefreshing: { type: Boolean, default: false },
  isDark: { type: Boolean, default: false },
  sort: { type: Object, default: () => ({ key: 'friendlyName', order: 'asc' }) }
})
const emit = defineEmits(['refresh', 'toggle-theme', 'toggle-language', 'update:sort'])

const SORT_KEYS = ['friendlyName', 'createDateTime', 'status']
const KEY_ICON = { friendlyName: 'ph:text-aa-bold', createDateTime: 'ph:clock-bold', status: 'ph:circles-three-bold' }
const sortOpen = ref(false)
const sortRef = ref(null)
const sortLabel = computed(() => t(`sort.${props.sort.key || 'friendlyName'}`))
const toggleOrder = () => emit('update:sort', { ...props.sort, order: props.sort.order === 'asc' ? 'desc' : 'asc' })
const pickKey = (key) => { emit('update:sort', { ...props.sort, key }); sortOpen.value = false }
const onDocClick = (e) => { if (sortRef.value && !sortRef.value.contains(e.target)) sortOpen.value = false }

const REFRESH_INTERVAL = 300
const countdown = ref(REFRESH_INTERVAL)
let timer = null
const formatTime = (s) => `${Math.floor(s / 60)}:${(s % 60).toString().padStart(2, '0')}`
const refreshData = () => (emit('refresh', true), countdown.value = REFRESH_INTERVAL)

const startTimer = () => {
  clearInterval(timer)
  countdown.value = REFRESH_INTERVAL
  timer = setInterval(() => {
    if (props.isRefreshing || countdown.value <= 0) return
    if (--countdown.value === 0) {
      emit('refresh', false)
      countdown.value = REFRESH_INTERVAL
    }
  }, 1000)
}

onMounted(() => { startTimer(); document.addEventListener('click', onDocClick) })
onUnmounted(() => { clearInterval(timer); document.removeEventListener('click', onDocClick) })
</script>
