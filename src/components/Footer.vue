<template>
  <footer class="max-w-7xl mx-auto w-full py-6 px-3 sm:px-8 text-center relative">
    <!-- 返回顶部按钮 -->
    <Transition
      enter-active-class="transition-all duration-200 ease-out"
      enter-from-class="opacity-0 translate-y-4"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 translate-y-4"
    >
      <button 
        v-show="showBackToTop"
        @click="scrollToTop"
        class="glass-button glass-icon-button fixed bottom-20 right-6 z-50 group"
      >
        <Icon 
          icon="carbon:arrow-up" 
          class="w-6 h-6 transition-transform duration-200 
            group-hover:-translate-y-0.5
            text-sky-600 dark:text-sky-300
            group-hover:text-violet-500 dark:group-hover:text-violet-300" 
        />
      </button>
    </Transition>

    <div class="flex flex-col items-center gap-4 text-sm font-semibold text-slate-700 dark:text-slate-200">
      <div class="flex items-center gap-6">
        <a 
          :href="pkg.repository.url"
          target="_blank"
          rel="noopener noreferrer"
          class="glass-link inline-flex items-center justify-center p-1.5 rounded-full box-content"
        >
          <Icon icon="ri:github-line" class="w-5 h-5" />
        </a>
        <a 
          :href="pkg.url"
          target="_blank"
          rel="noopener noreferrer"
          class="glass-link inline-flex items-center justify-center p-1.5 rounded-full box-content"
        >
          <Icon icon="carbon:home" class="w-5 h-5" />
        </a>
        <a 
          :href="`mailto:${pkg.email}`"
          class="glass-link inline-flex items-center justify-center p-1.5 rounded-full box-content"
        >
          <Icon icon="carbon:email" class="w-5 h-5" />
        </a>
      </div>
      <div class="flex flex-col items-center gap-1">
        <div>
          <a
            :href="pkg.repositoryUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="glass-link font-semibold"
          >{{ pkg.name }}</a> {{ t('footer.version') }} {{ pkg.version }}
        </div>
        <div>
          {{ t('footer.poweredBy') }} <a
            href="https://uptimerobot.com"
            target="_blank"
            rel="noopener noreferrer"
            class="glass-link font-semibold"
          >{{ t('footer.uptimeRobot') }}</a> {{ t('footer.apiInterface') }} | {{ t('footer.checkFrequency') }}
        </div>
        <div>
          {{ t('footer.deploy') }} <a
            href="https://console.cloud.tencent.com/edgeone/zones"
            target="_blank"
            rel="noopener noreferrer"
            class="glass-link font-semibold"
          >{{ t('footer.EdgeOne') }}</a>
        </div>
        <div>
          © {{ pkg['start-year'] }} - {{ new Date().getFullYear() }} <a
            :href="pkg.url"
            target="_blank"
            rel="noopener noreferrer"
            class="glass-link font-semibold"
          >
           By {{ pkg.author }}
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { Icon } from '@iconify/vue'
import pkg from '../../package.json'

const { t } = useI18n()

/**
 * 控制返回顶部按钮的显示
 */
const showBackToTop = ref(false)
const SCROLL_THRESHOLD = 300

/**
 * 监听滚动事件
 */
const handleScroll = () => {
  showBackToTop.value = window.scrollY > SCROLL_THRESHOLD
}

/**
 * 平滑滚动到顶部
 */
const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script> 