<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'

const tracks = [
  { id: '1892262016', title: '白菫の雪が降る中で (feat. nayuta) [2021 Remaster]', artist: 'Vivid Lila / nayuta' },
  { id: '3440655477', title: '月声尽，心灯明', artist: '鸣潮先约电台 / jixwang / Cassie Wei' },
  { id: '3342981041', title: '铁花飞', artist: 'Mili / 塞壬唱片-MSR' },
]
const audio = ref<HTMLAudioElement | null>(null)
const index = ref(0)
const track = computed(() => tracks[index.value])
const labels = { loading: '加载中', playing: '正在播放', paused: '已暂停', blocked: '点击播放', error: '暂时无法播放' }
const state = ref<keyof typeof labels>('paused')
const active = computed(() => state.value === 'playing' || state.value === 'loading')
const elapsed = ref(0)
const duration = ref(0)
const volume = ref(0.25)
let failed = 0

function clock(seconds: number) {
  return Math.floor(seconds / 60) + ':' + String(Math.floor(seconds % 60)).padStart(2, '0')
}

function setVolume(event: Event) {
  volume.value = (event.target as HTMLInputElement).valueAsNumber
  if (audio.value) audio.value.volume = volume.value
}

async function play(i = index.value) {
  const el = audio.value
  if (!el) return
  state.value = 'loading'
  if (i !== index.value || !el.src || el.error) {
    index.value = i
    elapsed.value = duration.value = 0
    el.src = `https://music.163.com/song/media/outer/url?id=${track.value.id}.mp3`
  }
  try {
    await el.play()
  } catch (error) {
    // 快速切歌或暂停会打断上一次 play()。媒体源错误由 error 事件统一处理。
    if (el.error || i !== index.value || (error instanceof DOMException && error.name === 'AbortError')) return
    state.value = error instanceof DOMException && error.name === 'NotAllowedError' ? 'blocked' : 'error'
  }
}

function step(delta: number) {
  void play((index.value + delta + tracks.length) % tracks.length)
}

function toggle() {
  if (active.value) {
    audio.value?.pause()
    state.value = 'paused'
  } else {
    failed = 0
    void play()
  }
}

function onError() {
  // 外链不可用时最多尝试一轮，避免无限请求。
  if (++failed < tracks.length && active.value) step(1)
  else state.value = 'error'
}

function onPlaying() {
  failed = 0
  state.value = 'playing'
}

function onPause() {
  const el = audio.value
  if (el?.paused && !el.ended && !el.error && state.value !== 'blocked') state.value = 'paused'
}

function retryAutoplay(event: MouseEvent) {
  if (state.value !== 'blocked' || !event.isTrusted) return
  if (event.target instanceof Element && event.target.closest('#music-panel')) return
  void play()
}

onMounted(() => {
  if (!audio.value) return
  audio.value.volume = volume.value
  void play()
  document.addEventListener('click', retryAutoplay, { capture: true, once: true })
})

onUnmounted(() => document.removeEventListener('click', retryAutoplay, true))
</script>

<template>
  <audio
    ref="audio"
    preload="none"
    @playing="onPlaying"
    @pause="onPause"
    @ended="step(1)"
    @error="onError"
    @loadedmetadata="duration = audio?.duration || 0"
    @timeupdate="elapsed = audio?.currentTime || 0"
  />
  <button
    type="button"
    class="cmd-tool music-toggle"
    popovertarget="music-panel"
    aria-label="音乐播放器"
    :title="state === 'playing' ? '正在播放 · ' + track.title : '网易云音乐 · 打开播放器'"
  >
    <span v-if="state === 'playing'" class="equalizer" aria-hidden="true"><i /><i /><i /><i /></span>
    <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" aria-hidden="true">
      <path d="M9 18V5l12-2v13M9 9l12-2" />
      <ellipse cx="6" cy="18" rx="3" ry="2.5" /><ellipse cx="18" cy="16" rx="3" ry="2.5" />
    </svg>
  </button>
  <section id="music-panel" class="music-panel" popover="auto" aria-label="网易云音乐">
    <header>
      <strong>网易云音乐</strong>
      <span role="status">{{ labels[state] }}</span>
      <button type="button" popovertarget="music-panel" popovertargetaction="hide" aria-label="收起播放器">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m5 9 7 7 7-7" /></svg>
      </button>
    </header>

    <div class="now">
      <div class="vinyl" :class="{ spinning: state === 'playing' }" aria-hidden="true" />
      <div>
        <h2>{{ track.title }}</h2>
        <p>{{ track.artist }}</p>
      </div>
    </div>
    <p v-if="state === 'error'">外链暂不可用，可点击歌单右侧的箭头在网易云收听。</p>
    <div class="timeline">
      {{ clock(elapsed) }}
      <input type="range" min="0" :max="duration || 1" :value="elapsed" step="0.1" aria-label="播放进度"
        :disabled="!duration" @input="audio && (audio.currentTime = ($event.target as HTMLInputElement).valueAsNumber)">
      {{ clock(duration) }}
    </div>
    <div class="transport">
      <button type="button" aria-label="上一首" @click="step(-1)">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 5v14m14 0L8 12l11-7z" fill="currentColor" /></svg>
      </button>
      <button type="button" class="play" :aria-label="active ? '暂停音乐' : '播放音乐'" @click="toggle">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path v-if="active" d="M8 5v14m8-14v14" stroke-width="4" />
          <path v-else d="M7 4v16l13-8Z" fill="currentColor" />
        </svg>
      </button>
      <button type="button" aria-label="下一首" @click="step(1)">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19 5v14M5 5l11 7-11 7z" fill="currentColor" /></svg>
      </button>
      <label>
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 9h4l5-4v14l-5-4H3zM16 9q3 3 0 6m3-9q6 6 0 12" /></svg>
        <input :value="volume" type="range" min="0" max="1" step="0.01" aria-label="音乐音量" @input="setVolume">
      </label>
    </div>

    <ol aria-label="播放列表">
      <li v-for="(song, i) in tracks" :key="song.id">
        <button type="button" :aria-current="index === i ? 'true' : undefined" @click="index === i ? toggle() : play(i)">
          <span>{{ index === i && state === 'playing' ? '▶' : '0' + (i + 1) }}</span>
          <span>{{ song.title }}</span>
        </button>
        <a :href="`https://music.163.com/song?id=${song.id}`" target="_blank" rel="noopener noreferrer"
          :aria-label="`在网易云音乐打开《${song.title}》`" title="在网易云音乐打开">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 17 17 7M7 7h10v10" /></svg>
        </a>
      </li>
    </ol>
  </section>
</template>

<style scoped>
.music-panel {
  position: fixed;
  inset: calc(var(--hdr) + 10px) calc(max(0px, (100vw - var(--page-max)) / 2) + var(--gutter)) auto auto;
  margin: 0;
  width: min(360px, 100vw - 24px);
  max-height: calc(100dvh - var(--hdr) - 22px);
  overflow: auto;
  overscroll-behavior: contain;
  padding: 8px 20px 12px;
  border-radius: 20px;
  border: 1px solid rgb(var(--c-line) / 0.15);
  background: rgb(var(--c-plate) / 0.97);
  color: rgb(var(--c-ink));
  box-shadow: 0 14px 55px #03062042;
  text-shadow: none;
}
.music-panel :is(header, .now, .transport, label, li) { display: flex; align-items: center; }
.music-panel :is(button, a) { display: grid; place-items: center; min-width: 44px; min-height: 44px; }
.music-panel svg { width: 19px; fill: none; stroke: currentColor; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }
.music-panel header { gap: 12px; font-size: 14px; }
.music-panel header span, .music-panel p { font-size: 12px; color: rgb(var(--c-ink3)); }
.music-panel header button { margin: 0 -12px 0 auto; }
.now { gap: 16px; padding-block: 12px; }
.now h2 { font-size: 16px; line-height: 1.45; overflow-wrap: anywhere; }
.now p { margin-top: 4px; }
.vinyl {
  flex: none;
  width: 74px;
  aspect-ratio: 1;
  border-radius: 50%;
  background:
    radial-gradient(circle, #0d1124 5%, rgb(var(--c-accent)) 6% 31%, transparent 32%),
    repeating-radial-gradient(#ffffff0d 0 1px, transparent 1px 3px),
    conic-gradient(#080b19, #485578 13%, #090c19 25% 50%, #374564 63%, #090c19 75%);
}
.timeline {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  font-variant-numeric: tabular-nums;
  color: rgb(var(--c-ink3));
}
.music-panel input { width: 100%; height: 32px; min-width: 0; accent-color: rgb(var(--c-accent-text)); cursor: pointer; }
.transport { gap: 6px; margin: 2px -8px 14px; }
.transport .play { border-radius: 50%; background: rgb(var(--c-accent)); color: rgb(var(--c-accent-ink)); }
.transport label { margin-inline: auto 8px; gap: 8px; width: 40%; color: rgb(var(--c-ink3)); }
.transport label svg { flex: none; }
.music-panel ol { border-top: 1px solid rgb(var(--c-line) / 0.14); padding-top: 6px; }
.music-panel li { margin-right: -12px; }
.music-panel li button { flex: 1; min-width: 0; grid-template-columns: 28px minmax(0, 1fr); justify-items: start; font-size: 13px; }
.music-panel li span:first-child { font-size: 11px; font-variant-numeric: tabular-nums; }
.music-panel li span:last-child { overflow: hidden; white-space: nowrap; text-overflow: ellipsis; max-width: 100%; }
.music-panel a { color: rgb(var(--c-ink3)); }
.music-panel :is([aria-current], a:hover, button:not(.play):hover) { color: rgb(var(--c-accent-text)); }
.equalizer { display: flex; gap: 3px; align-items: center; height: 21px; }
.equalizer i { width: 3px; height: 18px; border-radius: 2px; background: rgb(var(--c-accent)); }
.equalizer i:first-child, .equalizer i:last-child { height: 11px; }
@media (prefers-reduced-motion: no-preference) {
  html[data-motion='on'] .vinyl { animation: spin 9s linear infinite paused; }
  html[data-motion='on'] .spinning { animation-play-state: running; }
  html[data-motion='on'] .equalizer i { animation: pulse 620ms ease-in-out infinite alternate; }
  html[data-motion='on'] .equalizer i:nth-child(even) { animation-delay: -460ms; }
  html[data-motion='on'] .equalizer i:nth-child(3) { animation-delay: -830ms; }
}
@keyframes spin { to { transform: rotate(1turn); } }
@keyframes pulse { to { transform: scaleY(0.35); } }
@media (max-width: 520px) {
  .music-panel { right: 12px; padding-inline: 16px; }
}
</style>
