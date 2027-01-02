<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import {
  fetchCategories,
  fetchNotes,
  fetchPosts,
  fetchTags,
  type Category,
  type Note,
  type Post,
  type Tag,
} from '@/api'
import ArtPlate from '@/components/ArtPlate.vue'
import CategoryDial from '@/components/CategoryDial.vue'
import HeroField from '@/components/HeroField.vue'
import NoteCard from '@/components/NoteCard.vue'
import SiteSignature from '@/components/SiteSignature.vue'
import SettleNumber from '@/components/SettleNumber.vue'
import SocialLinks from '@/components/SocialLinks.vue'
import { useImageViewer } from '@/composables/useImageViewer'
import { useMotion } from '@/composables/useMotion'
import { useSite } from '@/composables/useSite'
import { withBase } from '@/utils/asset'
import { formatBytes, formatDateDots, formatIndex } from '@/utils/format'
import { plateAlt, toPreview } from '@/utils/gallery'

const router = useRouter()
const { siteInfo } = useSite()
const { open: openViewer, isOpen: viewerOpen } = useImageViewer()
const { motionEnabled } = useMotion()

const posts = ref<Post[]>([])
const notes = ref<Note[]>([])
const categories = ref<Category[]>([])
const tags = ref<Tag[]>([])
const totalPosts = ref(0)
const totalNotes = ref(0)
const loading = ref(true)
const error = ref('')

const HERO_INTERVAL = 7000
const LAST_HERO = 'chibarie-last-hero'
const heroIndex = ref(0)
const nextIndex = ref(0)
let remaining: number[] = []
const userPaused = ref(false)
const heroVisible = ref(true)
const heroEl = ref<HTMLElement | null>(null)
const stage = ref<HTMLElement | null>(null)
const loadedFrames = ref<Set<number>>(new Set())
let heroTimer: ReturnType<typeof setInterval> | undefined
let heroObserver: IntersectionObserver | null = null

interface HeroFrame {
  src: string
  previewSrc: string
  no: number | null
  width: number | null
  height: number | null
  alt: string
}

const frames = computed<HeroFrame[]>(() => {
  const plates = siteInfo.value?.site.heroPlates ?? []
  if (plates.length) {
    return plates.map((item) => ({
      src: item.hero || item.src,
      previewSrc: item.src,
      no: item.no,
      width: item.width,
      height: item.height,
      alt: plateAlt(item),
    }))
  }
  const backgrounds = siteInfo.value?.site.heroBackgrounds ?? []
  const list = backgrounds.length ? backgrounds : [withBase('/images/bg-hero.jpg')]
  return list.map((src) => ({ src, previewSrc: src, no: null, width: null, height: null, alt: '站点头图' }))
})

const currentFrame = computed(() => frames.value[heroIndex.value] || null)
// 预加载下一张随机图和手动切换的相邻图；跳转时把正在淡出的那张保留住，
// 否则旧帧的 background 被清空、透明度还在，会先闪一块黑。
const artSources = computed(() => {
  const length = frames.value.length
  return frames.value.map((frame, index) => {
    if (index === nextIndex.value || loadedFrames.value.has(index)) return frame.src
    const distance = Math.min(
      Math.abs(index - heroIndex.value),
      length - Math.abs(index - heroIndex.value),
    )
    return distance <= 1 ? frame.src : ''
  })
})
const heroReady = computed(() => frames.value.length > 0)

const description = computed(() => siteInfo.value?.site.description || '')
const avatar = computed(() => siteInfo.value?.site.avatar || '')

const profileCells = computed(() => {
  const stats = siteInfo.value?.stats
  if (!stats) return []
  return [
    { label: '文章', value: stats.postCount },
    { label: '字数', value: stats.wordCount },
    { label: '图版', value: stats.galleryCount },
    { label: '标签', value: stats.tagCount },
  ]
})

const featurePlates = computed(() => (siteInfo.value?.site.heroPlates ?? []).slice(0, 5))
const galleryBytes = computed(() => siteInfo.value?.stats.galleryBytes ?? 0)
const topTags = computed(() =>
  [...tags.value]
    .filter((tag) => tag.postCount > 0)
    .sort((a, b) => b.postCount - a.postCount || a.id - b.id)
    .slice(0, 12),
)
const totalTags = computed(() => tags.value.length)

// 从本轮未展示的图中抽取，保持原图序号和手动前后切换的顺序。
function pickHero(previous: number) {
  if (!remaining.length) remaining = frames.value.map((_, index) => index)
  const choices = remaining.filter((index) => index !== previous)
  return choices[Math.floor(Math.random() * choices.length)] ?? 0
}

function showHero(index: number) {
  heroIndex.value = index
  remaining = remaining.filter((item) => item !== index)
  nextIndex.value = pickHero(index)
  try {
    sessionStorage.setItem(LAST_HERO, String(index))
  } catch {
    // 浏览器禁用存储时，本轮仍然不重复。
  }
}

function step(delta: number) {
  goTo((heroIndex.value + delta + frames.value.length) % frames.value.length)
}

function goTo(index: number) {
  showHero(index)
  restartTimer()
}

function restartTimer() {
  if (heroTimer) clearInterval(heroTimer)
  heroTimer = undefined
  if (!motionEnabled.value) return
  if (frames.value.length < 2) return
  if (userPaused.value || viewerOpen.value || document.hidden || !heroVisible.value) return
  heroTimer = setInterval(() => showHero(nextIndex.value), HERO_INTERVAL)
}

function toggleUserPause() {
  userPaused.value = !userPaused.value
}

function openCurrent() {
  if (!frames.value.length) return
  openViewer(
    frames.value.map((frame) => ({
      src: frame.previewSrc,
      alt: frame.alt,
      no: frame.no ?? undefined,
      width: frame.width ?? undefined,
      height: frame.height ?? undefined,
    })),
    heroIndex.value,
  )
}

function openFeature(index: number) {
  const plates = featurePlates.value
  if (!plates.length) return
  openViewer(plates.map(toPreview), index)
}

async function readRandom() {
  if (!totalPosts.value) return
  const page = Math.floor(Math.random() * totalPosts.value) + 1
  const { list } = await fetchPosts({ page, pageSize: 1 })
  if (list[0]) void router.push(`/post/${list[0].slug}`)
}

function panSky(event: PointerEvent) {
  if (!stage.value || !heroEl.value || !motionEnabled.value || event.pointerType !== 'mouse') return
  const rect = heroEl.value.getBoundingClientRect()
  const x = (event.clientX - rect.left) / rect.width - 0.5
  const y = (event.clientY - rect.top) / rect.height - 0.5
  stage.value.style.transform = `translate3d(${x * 18}px, ${y * 14}px, 0)`
}

function resetSky() {
  if (stage.value) stage.value.style.transform = ''
}

function startReading() {
  document.getElementById('latest')?.scrollIntoView({ behavior: motionEnabled.value ? 'smooth' : 'instant' })
}

function handleVisibility() {
  if (document.hidden) {
    if (heroTimer) clearInterval(heroTimer)
    heroTimer = undefined
    return
  }
  restartTimer()
}

async function load() {
  loading.value = true
  error.value = ''
  try {
    const [postPage, notePage, categoryList, tagList] = await Promise.all([
      fetchPosts({ page: 1, pageSize: 12 }),
      fetchNotes({ page: 1, pageSize: 3 }),
      fetchCategories(),
      fetchTags(),
    ])
    posts.value = postPage.list
    totalPosts.value = postPage.total
    notes.value = notePage.list
    totalNotes.value = notePage.total
    categories.value = categoryList
    tags.value = tagList
  } catch (err) {
    error.value = err instanceof Error ? err.message : '内容加载失败'
  } finally {
    loading.value = false
  }
}

watch(
  frames,
  (list) => {
    loadedFrames.value = new Set()
    remaining = []
    if (list.length > 1) {
      let previous = -1
      try {
        previous = Number(sessionStorage.getItem(LAST_HERO) ?? -1)
      } catch {
        // 无法读取上次的头图时，直接随机起播。
      }
      showHero(pickHero(previous))
    } else {
      heroIndex.value = 0
    }
    restartTimer()
  },
  { immediate: true },
)

watch(heroIndex, (_next, previous) => {
  if (typeof previous !== 'number') return
  const next = new Set(loadedFrames.value)
  next.add(previous)
  loadedFrames.value = next
})

watch(motionEnabled, resetSky)
watch([userPaused, heroVisible, motionEnabled, viewerOpen], restartTimer)

onMounted(() => {
  void load()
  document.addEventListener('visibilitychange', handleVisibility)
  if (heroEl.value) {
    heroObserver = new IntersectionObserver(
      (entries) => {
        heroVisible.value = entries.some((entry) => entry.isIntersecting)
      },
      { threshold: 0.05 },
    )
    heroObserver.observe(heroEl.value)
  }
})

onUnmounted(() => {
  if (heroTimer) clearInterval(heroTimer)
  heroObserver?.disconnect()
  document.removeEventListener('visibilitychange', handleVisibility)
})
</script>

<template>
  <div>
    <section
      ref="heroEl"
      class="hero"
      @pointermove="panSky"
      @pointerleave="resetSky"
      :class="{ 'hero--right': [25, 47, 52, 59, 60].includes(currentFrame?.no ?? 0) }"
    >
      <div ref="stage" class="hero__stage" aria-hidden="true">
        <div
          v-for="(frame, index) in frames"
          :key="frame.src"
          class="hero__art"
          :data-frame="frame.no"
          :data-on="index === heroIndex ? 'true' : 'false'"
          :style="artSources[index] ? { backgroundImage: `url(${artSources[index]})` } : undefined"
        />
      </div>
      <div class="hero__veil" aria-hidden="true" />
      <HeroField />
      <p class="sr-only" :aria-live="userPaused || !motionEnabled ? 'polite' : 'off'">
        第 {{ heroIndex + 1 }} 张，共 {{ frames.length }} 张<template v-if="currentFrame?.no">，图版 No.{{ formatIndex(currentFrame.no, 3) }}</template>
      </p>

      <div class="hero__inner shell">
        <div class="hero__titleblock">
          <p class="hero__kana" lang="en"><span aria-hidden="true">✦</span> chibarie's blog</p>
          <SiteSignature />
          <p class="hero__quote" lang="ja">
            <span v-for="(phrase, i) in description.split(' ')" :key="i">{{ phrase }}</span>
          </p>
          <div class="hero__actions">
            <button type="button" class="hero__action hero__action--read" @click="startReading">
              <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 6q-4-3-10-1v14q6-2 10 1 4-3 10-1V5q-6-2-10 1v14" /></svg>
              开始阅读
            </button>
            <button type="button" class="hero__action" :disabled="!totalPosts" @click="readRandom">
              <svg viewBox="0 0 24 24" aria-hidden="true"><g transform="rotate(15 12 12)"><rect x="3" y="3" width="18" height="18" rx="4"/><path d="M8 8h.1M16 8h.1M12 12h.1M8 16h.1M16 16h.1" stroke-width="2.8"/></g></svg>
              随机一篇
            </button>
          </div>
        </div>

        <div class="hero__foot">
          <SocialLinks class="hero__socials" />
          <button class="hero__scroll" type="button" aria-label="滚动到最新记录" @click="startReading">
            SCROLL
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m5 9 7 7 7-7" /></svg>
          </button>
          <div class="hero__ctrl">
            <button
              v-if="frames.length > 1"
              type="button"
              class="hero__btn"
              aria-label="上一张图版"
              @click="step(-1)"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="m15 5-7 7 7 7" />
              </svg>
            </button>
            <span class="hero__counter" aria-hidden="true">{{ formatIndex(heroIndex + 1) }}</span>
            <div v-if="frames.length > 1" class="hero__ticks">
              <button
                v-for="(frame, index) in frames"
                :key="`tick-${frame.src}`"
                type="button"
                class="hero__tick"
                :aria-current="index === heroIndex ? 'true' : 'false'"
                :aria-label="`第 ${index + 1} 张图版`"
                @click="goTo(index)"
              >
                <span aria-hidden="true" />
              </button>
            </div>
            <span class="hero__count" aria-hidden="true">{{ formatIndex(frames.length) }}</span>
            <button
              v-if="frames.length > 1"
              type="button"
              class="hero__btn"
              aria-label="下一张图版"
              @click="step(1)"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="m9 5 7 7-7 7" />
              </svg>
            </button>
            <button
              type="button"
              class="hero__btn"
              :aria-label="!motionEnabled || userPaused ? '开启自动切换图版' : '暂停自动切换图版'"
              :title="motionEnabled ? (userPaused ? '开启自动切换图版' : '暂停自动切换图版') : '界面动效已关闭'"
              :disabled="frames.length < 2 || !motionEnabled"
              @click="toggleUserPause"
            >
              <svg v-if="userPaused || !motionEnabled" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round" aria-hidden="true">
                <path d="M8 5.5 19 12 8 18.5z" />
              </svg>
              <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true">
                <path d="M9 5v14M15 5v14" />
              </svg>
            </button>
            <button
              type="button"
              class="hero__btn"
              aria-label="查看当前图版大图"
              :disabled="!heroReady"
              @click="openCurrent"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M4 9V4h5M15 4h5v5M20 15v5h-5M9 20H4v-5" />
              </svg>
            </button>
          </div>
        </div>
      </div>
    </section>

    <section id="latest" class="section">
      <div class="shell home-latest">
        <div>
          <header class="arc-head">
            <svg width="26" height="26" viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20 12a6 6 0 0 0-8-9l-8 9v8h8zM2 22 15 9M9 15h8" />
            </svg>
            <h2 class="arc-head__cn">最新记录</h2>
            <span class="arc-head__en">Latest Posts</span>
            <RouterLink to="/archive" class="arc-head__more">
              全部归档
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M5 12h14M13 6l6 6-6 6" />
              </svg>
            </RouterLink>
          </header>
          <div v-if="loading" aria-hidden="true">
            <div v-for="i in 5" :key="i" class="skeleton skeleton--row" />
          </div>

          <div v-else-if="error" class="arc-empty">
            <span class="arc-empty__en">// Offline</span>
            <p>{{ error }}。请刷新页面重试。</p>
          </div>

          <div v-else-if="posts.length === 0" class="arc-empty">
            <span class="arc-empty__en">// Empty</span>
            <p>这里还没有文章。第一篇写好后会出现在这条记录里。</p>
          </div>

          <div v-else class="home-list">
            <RouterLink
              v-for="(post, index) in posts"
              :key="post.id"
              :to="`/post/${post.slug}`"
              class="post-preview"
            >
              <div class="post-preview__image">
                <img :src="post.cover || withBase('/gallery/thumb/042.webp')" alt="" :loading="index ? 'lazy' : 'eager'">
              </div>
              <div class="post-preview__body">
                <div class="post-preview__meta">
                  <span v-if="post.category">{{ post.category.name }}</span>
                  <time :datetime="post.publishedAt || post.createdAt">{{ formatDateDots(post.publishedAt || post.createdAt) }}</time>
                  <span>{{ post.readingTime }} 分钟阅读</span>
                </div>
                <h3>{{ post.title }}</h3>
                <p>{{ post.summary }}</p>
              </div>
            </RouterLink>
          </div>

          <div v-if="!loading && posts.length" class="home-list__more">
            <RouterLink to="/archive" class="arc-btn">
              全部归档
              <span aria-hidden="true">→</span>
            </RouterLink>
          </div>
        </div>

        <aside class="home-rail" aria-label="站点资料">
          <div class="arc-plate profile">
            <img class="profile__sky" :src="withBase('/gallery/thumb/046.webp')" alt="">
            <div class="profile__top">
              <div class="profile__avatar">
                <img v-if="avatar" :src="avatar" alt="chibarie 的头像">
                <img v-else :src="withBase('/images/bg-hero.jpg')" alt="">
              </div>
              <div>
                <RouterLink class="profile__name" to="/about">ChibaRie</RouterLink>
                <p class="profile__desc">{{ description }}</p>
                <SocialLinks class="profile__socials" />
              </div>
            </div>
            <div v-if="profileCells.length" class="profile__stats">
              <div v-for="cell in profileCells" :key="cell.label" class="profile__stat">
                <b><SettleNumber :value="cell.value" /></b>
                <span>{{ cell.label }}</span>
              </div>
            </div>
          </div>

          <div class="arc-plate arc-plate--tab">
            <p class="arc-plate__label"><b>Sections</b><span>分类</span></p>
            <CategoryDial v-if="categories.length" :categories="categories" />
          </div>

          <div class="arc-plate">
            <p class="arc-plate__label"><b>Tags</b><span>标签</span></p>
            <div class="tag-index">
              <RouterLink
                v-for="tag in topTags"
                :key="tag.id"
                :to="`/tags?slug=${tag.slug}`"
                class="arc-tag"
              >
                {{ tag.name }}
                <span class="arc-tag__count">{{ tag.postCount }}</span>
              </RouterLink>
              <RouterLink v-if="totalTags > topTags.length" to="/tags" class="tag-index__more">
                全部 {{ totalTags }} 个标签 →
              </RouterLink>
            </div>
          </div>
        </aside>
      </div>
    </section>

    <section v-if="featurePlates.length" class="section pt-0">
      <div class="shell">
        <header class="arc-head">
          <span class="arc-head__en">Gallery</span>
          <h2 class="arc-head__cn">图库</h2>
          <span class="arc-head__count">
            {{ siteInfo?.stats.galleryCount }} 张 / {{ formatBytes(galleryBytes) }}
          </span>
          <RouterLink to="/gallery" class="arc-head__more">
            进入图库
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M5 12h14M13 6l6 6-6 6" />
            </svg>
          </RouterLink>
        </header>

        <div class="stills-feature mt-8">
          <button
            v-for="(plate, index) in featurePlates"
            :key="plate.no"
            type="button"
            class="stills-feature__cell"
            :class="{ 'stills-feature__cell--wide': index === 0 }"
            :aria-label="`查看${plateAlt(plate)}`"
            @click="openFeature(index)"
          >
            <ArtPlate :item="plate" :eager="index === 0" />
          </button>
        </div>
        <p class="stills-note">
          <span>个人收藏，全部原图保存在图库；编号与尺寸来自文件本身。</span>
          <RouterLink to="/gallery" class="arc-head__more">浏览 {{ siteInfo?.stats.galleryCount }} 张 →</RouterLink>
        </p>
      </div>
    </section>

    <section class="section pt-0">
      <div class="shell">
        <header class="arc-head">
          <span class="arc-head__en">Notes</span>
          <h2 class="arc-head__cn">说说</h2>
          <span v-if="totalNotes" class="arc-head__count">共 {{ totalNotes }} 条</span>
          <RouterLink to="/notes" class="arc-head__more">
            全部说说
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M5 12h14M13 6l6 6-6 6" />
            </svg>
          </RouterLink>
        </header>

        <div v-if="!loading && notes.length" class="log-stream mt-8">
          <NoteCard v-for="note in notes" :key="note.id" :note="note" />
        </div>
        <div v-else-if="!loading" class="arc-empty mt-8">
          <span class="arc-empty__en">// Empty</span>
          <p>说说会记录日常里值得写一句的片段，还没有内容。</p>
        </div>
      </div>
    </section>
  </div>
</template>
