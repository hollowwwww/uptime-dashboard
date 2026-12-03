<template>
  <div class="mirror-page min-h-screen flex flex-col">
    <div class="mirror-background" aria-hidden="true"></div>
    <div class="mirror-content flex-1 p-3 sm:p-8">
      <main class="glass-panel glass-tilt max-w-7xl mx-auto">
        <div class="mirror-shine" aria-hidden="true"></div>
        <Header :title="title" :is-refreshing="isRefreshing" :is-dark="isDark" v-model:sort="sort"
          @refresh="load" @toggle-theme="toggleTheme" @toggle-language="toggleLanguage" />
        <div class="h-8" aria-hidden="true"></div>
        <Stats :monitors="monitors" />
        <Card :monitors="monitors" :sort="sort" :error="error" :refreshing="isRefreshing" @update-monitor="onPatch" />
      </main>
    </div>
    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { fetchMonitorData, writeCache, readCache, isRateLimit, waitRetry } from './utils/api'
import Header from './components/Header.vue'
import Stats from './components/Stats.vue'
import Card from './components/Card.vue'
import Footer from './components/Footer.vue'

const { t, locale } = useI18n()
const title = ref(import.meta.env.VITE_APP_TITLE || t('common.title'))
const monitors = ref([])
const isRefreshing = ref(false)
const isDark = ref(false)
const error = ref('')
const loadSort = () => {
  const raw = localStorage.getItem('monitorSort')
  if (!raw) return { key: 'friendlyName', order: 'asc' }
  if (raw.includes(':')) {
    const [key, order] = raw.split(':')
    return { key: key || 'friendlyName', order: order === 'desc' ? 'desc' : 'asc' }
  }
  return { key: raw, order: raw === 'createDateTime' ? 'desc' : 'asc' }
}

const sort = ref(loadSort())

watch(sort, (v) => localStorage.setItem('monitorSort', `${v.key}:${v.order}`), { deep: true })
watch(locale, () => { title.value = import.meta.env.VITE_APP_TITLE || t('common.title') })

const toggleLanguage = () => {
  locale.value = locale.value === 'zh-CN' ? 'en-US' : 'zh-CN'
  localStorage.setItem('locale', locale.value)
}

const initTheme = () => {
  const stored = localStorage.getItem('theme')
  isDark.value = stored ? stored === 'dark' : true
  document.documentElement.classList.toggle('dark', isDark.value)
}

const toggleTheme = () => {
  isDark.value = !isDark.value
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
  document.documentElement.classList.toggle('dark', isDark.value)
}

let loadId = 0

const load = async (force = false) => {
  if (isRefreshing.value) return
  const id = ++loadId
  isRefreshing.value = true
  if (force) error.value = ''
  let useForce = force

  while (id === loadId) {
    try {
      monitors.value = await fetchMonitorData({ force: useForce })
      error.value = ''
      break
    } catch (e) {
      if (id !== loadId) break
      const stale = readCache(true)
      if (stale?.length) monitors.value = stale
      if (!isRateLimit(e)) { error.value = t('error.fetchFailed'); break }
      isRefreshing.value = false
      await waitRetry(e.retryAfter || 60, (s) => {
        if (id === loadId) {
          error.value = monitors.value.length
            ? t('error.rateLimitRetry', { seconds: s })
            : t('error.rateLimit', { seconds: s })
        }
      })
      if (id !== loadId) break
      isRefreshing.value = true
      useForce = true
    }
  }
  if (id === loadId) isRefreshing.value = false
}

const onPatch = (m) => {
  const i = monitors.value.findIndex((x) => x.id === m.id)
  if (i >= 0) { monitors.value[i] = m; writeCache(monitors.value) }
}

let tiltedEl = null

const resetTilt = (el) => {
  if (!el) return
  el.classList.remove('is-tilting')
  el.style.transform = ''
  el.style.removeProperty('--mx')
  el.style.removeProperty('--my')
}

const onMirrorPointerMove = (e) => {
  if (e.pointerType && e.pointerType !== 'mouse') return
  const el = e.target instanceof Element ? e.target.closest('.glass-tilt') : null
  if (!el) {
    if (tiltedEl) resetTilt(tiltedEl)
    tiltedEl = null
    return
  }
  if (tiltedEl && tiltedEl !== el) resetTilt(tiltedEl)
  tiltedEl = el
  const rect = el.getBoundingClientRect()
  const px = Math.min(Math.max((e.clientX - rect.left) / rect.width, 0), 1)
  const py = Math.min(Math.max((e.clientY - rect.top) / rect.height, 0), 1)
  el.style.setProperty('--mx', `${(px * 100).toFixed(1)}%`)
  el.style.setProperty('--my', `${(py * 100).toFixed(1)}%`)
  el.style.transform = `perspective(1200px) rotateX(${((0.5 - py) * 4).toFixed(2)}deg) rotateY(${((px - 0.5) * 4).toFixed(2)}deg)`
  el.classList.add('is-tilting')
}

const onMirrorPointerOut = (e) => {
  if (!tiltedEl) return
  if (!e.relatedTarget || !tiltedEl.contains(e.relatedTarget)) {
    resetTilt(tiltedEl)
    tiltedEl = null
  }
}

onMounted(() => {
  initTheme()
  load()
  document.addEventListener('pointermove', onMirrorPointerMove)
  document.addEventListener('pointerout', onMirrorPointerOut)
})
onUnmounted(() => {
  loadId++
  document.removeEventListener('pointermove', onMirrorPointerMove)
  document.removeEventListener('pointerout', onMirrorPointerOut)
  resetTilt(tiltedEl)
})
</script>
