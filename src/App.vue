<template>
  <div class="app">
    <img class="backdrop" :src="bgSrc" alt="" aria-hidden="true" />
    <div class="veil"></div>

    <header>
      <div class="brand"><b>Picsum</b> <span>·</span> 随机图 <span>·</span> 免费开放 API</div>
      <div class="actions">
        <button type="button" @click="downloadCurrent">下载</button>
        <button type="button" @click="shareCurrent">分享</button>
        <button type="button" @click="toggleTheme">{{ theme === "dark" ? "浅色" : "深色" }}</button>
      </div>
    </header>

    <main>
      <div class="frame" :class="{ 'is-loading': loading }">
        <a-image
          v-if="mainSrc"
          :src="mainSrc"
          :preview="previewConfig"
          :preview-mask="false"
          :alt="current ? '随机图片 #' + current.id : '随机图片'"
        />
        <div class="loader"></div>
        <button class="nav prev" type="button" aria-label="上一张" :disabled="busy" @click="prev">←</button>
        <button class="nav next" type="button" aria-label="下一张" :disabled="busy" @click="next">→</button>
        <div class="error" :class="{ show: errorVisible }">{{ errorText }}</div>
      </div>
    </main>

    <footer>
      <div class="meta">
        <a :href="current ? current.link : '#'" target="_blank" rel="noopener noreferrer">{{ creditText }}</a>
        <span>{{ dimsText }}</span>
      </div>
      <div class="count">{{ pool.length ? index + 1 : "–" }} / {{ pool.length }} · 已载入 {{ pool.length }} 张</div>
      <div class="hint">键盘 <kbd>←</kbd> <kbd>→</kbd> 切换 · 点图全屏</div>
      <div class="node">Vue 3 · Ant Design Vue</div>
    </footer>

    <div class="toast" :class="{ show: toastVisible }">{{ toastText }}</div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount } from "vue";

const BATCH = 12;
const pool = ref([]);
const index = ref(0);
const busy = ref(false);
const loading = ref(true);
const failures = ref(0);
const theme = ref("dark");

const errorText = ref("");
const errorVisible = ref(false);
const toastText = ref("");
const toastVisible = ref(false);
const previewVisible = ref(false);
const viewportTick = ref(0);

let errorTimer = null;
let toastTimer = null;
let resizeTimer = null;
let loadToken = 0;

const current = computed(() => pool.value[index.value] || null);

function imageUrl(pic, width, height) {
  return "https://picsum.photos/id/" + pic.id + "/" + Math.round(width) + "/" + Math.round(height);
}

function pixelRatio() {
  return Math.min(window.devicePixelRatio || 1, 2);
}

function sidePadding() {
  return Math.min(44, Math.max(14, window.innerWidth * 0.04));
}

function frameWidthPx() {
  return Math.min(1120, Math.max(240, window.innerWidth - 2 * sidePadding()));
}

function mainImageUrl(pic) {
  const ratio = window.innerWidth <= 620 ? 1.25 : 0.625;
  const target = Math.max(480, Math.min(1600, Math.round(frameWidthPx() * pixelRatio())));
  return imageUrl(pic, target, Math.max(280, Math.round(target * ratio)));
}

function previewImageUrl(pic) {
  const edge = Math.max(720, Math.min(2400, Math.round(Math.max(window.innerWidth, window.innerHeight) * pixelRatio())));
  const ratio = pic.width && pic.height ? pic.height / pic.width : 0.75;
  if (ratio <= 1) {
    return imageUrl(pic, edge, Math.max(360, Math.round(edge * ratio)));
  }
  return imageUrl(pic, Math.max(360, Math.round(edge / ratio)), edge);
}

const mainSrc = computed(() => {
  void viewportTick.value;
  return current.value ? mainImageUrl(current.value) : "";
});

const bgSrc = computed(() => (current.value ? imageUrl(current.value, 320, 200) : ""));
const previewSrc = computed(() => (current.value ? previewImageUrl(current.value) : ""));
const creditText = computed(() => (current.value ? "© " + (current.value.author || "未知作者") : "加载中…"));
const dimsText = computed(() =>
  current.value && current.value.width ? "  ·  " + current.value.width + "×" + current.value.height : ""
);

function onPreviewChange(value) {
  previewVisible.value = value;
}

const previewConfig = computed(() => ({
  src: previewSrc.value || undefined,
  maskClosable: true,
  keyboard: true,
  onVisibleChange: onPreviewChange,
}));

function normalize(list) {
  return list.map((pic) => ({
    id: pic.id,
    author: pic.author,
    width: pic.width,
    height: pic.height,
    link: pic.url || "https://unsplash.com/photos/" + pic.id,
  }));
}

async function fetchBatch() {
  const page = 1 + Math.floor(Math.random() * 85);
  const response = await fetch("https://picsum.photos/v2/list?page=" + page + "&limit=" + BATCH);
  if (!response.ok) throw new Error("picsum " + response.status);
  return normalize(await response.json());
}

async function fetchPhoto(id) {
  try {
    const response = await fetch("https://picsum.photos/id/" + encodeURIComponent(id) + "/info");
    if (!response.ok) return null;
    const data = await response.json();
    return { id: data.id, author: data.author, width: data.width, height: data.height, link: data.url };
  } catch (error) {
    return null;
  }
}

function preload(pic) {
  if (!pic) return;
  const img = new Image();
  img.src = imageUrl(pic, 600, 375);
}

function showError(message) {
  errorText.value = message;
  errorVisible.value = true;
  clearTimeout(errorTimer);
  errorTimer = setTimeout(() => {
    errorVisible.value = false;
  }, 4200);
}

function toast(message) {
  toastText.value = message;
  toastVisible.value = true;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => {
    toastVisible.value = false;
  }, 3200);
}

function syncUrl(pic) {
  try {
    history.replaceState(null, "", "/?id=" + encodeURIComponent(pic.id));
  } catch (error) {}
}

function handleImageFailure() {
  loading.value = false;
  failures.value += 1;
  if (failures.value > 3) {
    showError("图片加载失败，点下一张继续。");
    return;
  }
  showError("这张没加载出来，自动换下一张。");
  next();
}

watch(mainSrc, (src) => {
  loading.value = true;
  if (!src) return;
  const token = (loadToken += 1);
  const img = new Image();
  img.onload = () => {
    if (token !== loadToken) return;
    failures.value = 0;
    loading.value = false;
  };
  img.onerror = () => {
    if (token !== loadToken) return;
    handleImageFailure();
  };
  img.src = src;
});

watch(current, (pic) => {
  if (!pic) return;
  syncUrl(pic);
  preload(pool.value[index.value + 1]);
  preload(pool.value[index.value - 1]);
});

async function go(direction) {
  if (busy.value) return;
  busy.value = true;
  try {
    if (direction > 0 && index.value + 1 >= pool.value.length) {
      const batch = await fetchBatch();
      pool.value = pool.value.concat(batch);
    }
    if (direction < 0 && index.value - 1 < 0) {
      const batch = await fetchBatch();
      pool.value = batch.concat(pool.value);
      index.value = batch.length - 1;
      return;
    }
    const target = index.value + direction;
    if (target >= 0 && target < pool.value.length) {
      index.value = target;
    }
  } catch (error) {
    showError("获取图片失败：" + (error && error.message ? error.message : error));
  } finally {
    busy.value = false;
  }
}

function next() {
  return go(1);
}

function prev() {
  return go(-1);
}

async function downloadCurrent() {
  const pic = current.value;
  if (!pic) return;
  const name = "picsum-" + pic.id + ".jpg";
  const source = imageUrl(pic, 1600, 1000);
  try {
    const response = await fetch(source);
    if (!response.ok) throw new Error("image " + response.status);
    const blob = await response.blob();
    const objectUrl = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = objectUrl;
    link.download = name;
    document.body.appendChild(link);
    link.click();
    link.remove();
    setTimeout(() => URL.revokeObjectURL(objectUrl), 10000);
    toast("开始下载 · " + name);
  } catch (error) {
    window.open(source, "_blank", "noopener");
    toast("已在新标签打开图片，可右键保存");
  }
}

async function shareCurrent() {
  const pic = current.value;
  if (!pic) return;
  const url = location.origin + "/?id=" + encodeURIComponent(pic.id);

  if (navigator.share) {
    try {
      await navigator.share({
        title: "随机图 · Picsum #" + pic.id,
        text: pic.author ? "来自 Picsum 的随机图片，摄影 " + pic.author : "来自 Picsum 的随机图片",
        url: url,
      });
      return;
    } catch (error) {
      if (error && error.name === "AbortError") return;
    }
  }

  try {
    await navigator.clipboard.writeText(url);
    toast("图片链接已复制");
  } catch (error) {
    toast("复制失败，请手动复制：" + url);
  }
}

function applyTheme(value) {
  theme.value = value;
  document.documentElement.dataset.theme = value;
  try {
    localStorage.setItem("random-images-theme", value);
  } catch (error) {}
}

function toggleTheme() {
  applyTheme(theme.value === "dark" ? "light" : "dark");
}

function handleKeydown(event) {
  if (event.target && /^(INPUT|TEXTAREA)$/.test(event.target.tagName)) return;
  if (previewVisible.value) return;
  if (event.key === "ArrowRight") {
    event.preventDefault();
    next();
  }
  if (event.key === "ArrowLeft") {
    event.preventDefault();
    prev();
  }
}

function handleResize() {
  clearTimeout(resizeTimer);
  resizeTimer = setTimeout(() => {
    viewportTick.value += 1;
  }, 320);
}

async function init() {
  busy.value = true;
  try {
    pool.value = await fetchBatch();
    const wanted = new URLSearchParams(location.search).get("id");
    if (wanted && /^\d+$/.test(wanted)) {
      const at = pool.value.findIndex((pic) => pic.id === wanted);
      if (at >= 0) {
        index.value = at;
      } else {
        const single = await fetchPhoto(wanted);
        if (single) {
          pool.value.unshift(single);
          index.value = 0;
        } else {
          index.value = Math.floor(Math.random() * pool.value.length);
        }
      }
    } else {
      index.value = Math.floor(Math.random() * pool.value.length);
    }
  } catch (error) {
    showError("初始化失败：" + (error && error.message ? error.message : error));
  } finally {
    busy.value = false;
  }
}

onMounted(() => {
  let stored = null;
  try {
    stored = localStorage.getItem("random-images-theme");
  } catch (error) {}
  applyTheme(stored || (window.matchMedia("(prefers-color-scheme: light)").matches ? "light" : "dark"));

  window.addEventListener("keydown", handleKeydown);
  window.addEventListener("resize", handleResize);

  init();
});

onBeforeUnmount(() => {
  window.removeEventListener("keydown", handleKeydown);
  window.removeEventListener("resize", handleResize);
  clearTimeout(errorTimer);
  clearTimeout(toastTimer);
  clearTimeout(resizeTimer);
});
</script>

<style>
:root {
  color-scheme: dark;
  --bg: #0a0b0d;
  --fg: #eef2f6;
  --dim: #9aa7b4;
  --glass: rgba(16, 20, 25, 0.58);
  --stroke: rgba(255, 255, 255, 0.14);
  --accent: #7dd3fc;
  --shadow: 0 24px 70px -30px rgba(0, 0, 0, 0.85);
  --veil: rgba(6, 8, 10, 0.55);
}
html[data-theme="light"] {
  color-scheme: light;
  --bg: #f2f0ea;
  --fg: #10151a;
  --dim: #5c6a76;
  --glass: rgba(255, 255, 255, 0.64);
  --stroke: rgba(10, 14, 18, 0.14);
  --accent: #0369a1;
  --shadow: 0 24px 60px -34px rgba(16, 24, 32, 0.5);
  --veil: rgba(242, 240, 234, 0.5);
}
* {
  box-sizing: border-box;
}
html {
  height: 100%;
}
body {
  margin: 0;
  height: 100vh;
  height: 100dvh;
  overflow: hidden;
  background: var(--bg);
  color: var(--fg);
  font: 15px/1.55 ui-sans-serif, system-ui, -apple-system, "Segoe UI", "Noto Sans SC", sans-serif;
  touch-action: manipulation;
}
#app {
  height: 100%;
}
.app {
  position: relative;
  height: 100%;
  display: flex;
  flex-direction: column;
  padding-top: max(20px, env(safe-area-inset-top, 0px));
  padding-bottom: max(22px, env(safe-area-inset-bottom, 0px));
  padding-left: max(clamp(14px, 4vw, 44px), env(safe-area-inset-left, 0px));
  padding-right: max(clamp(14px, 4vw, 44px), env(safe-area-inset-right, 0px));
}
.backdrop {
  position: fixed;
  inset: -60px;
  width: calc(100% + 120px);
  height: calc(100% + 120px);
  object-fit: cover;
  filter: blur(44px) saturate(1.25) brightness(0.6);
  opacity: 0.5;
  z-index: -2;
  transition: opacity 0.4s ease;
}
.veil {
  position: fixed;
  inset: 0;
  background: var(--veil);
  z-index: -1;
  pointer-events: none;
}
header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding-bottom: 16px;
  flex: none;
}
.brand {
  font-size: 11.5px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--dim);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.brand b {
  color: var(--fg);
  font-weight: 600;
  letter-spacing: 0.12em;
}
.brand span {
  color: var(--accent);
}
.actions {
  display: flex;
  gap: 8px;
  flex: none;
}
button {
  font: inherit;
  color: var(--fg);
  background: var(--glass);
  border: 1px solid var(--stroke);
  border-radius: 11px;
  padding: 8px 13px;
  cursor: pointer;
  backdrop-filter: blur(16px) saturate(1.2);
  -webkit-backdrop-filter: blur(16px) saturate(1.2);
  transition: border-color 0.18s ease, color 0.18s ease, transform 0.12s ease, opacity 0.18s;
}
button:active:not(:disabled) {
  transform: scale(0.97);
}
button:disabled {
  opacity: 0.35;
  cursor: default;
}
@media (hover: hover) and (pointer: fine) {
  button:hover:not(:disabled) {
    border-color: var(--accent);
    color: var(--accent);
  }
  footer a:hover {
    color: var(--accent);
    border-color: var(--accent);
  }
}
main {
  flex: 1;
  display: grid;
  place-items: center;
  min-height: 0;
}
.frame {
  position: relative;
  width: min(1120px, 100%);
  max-height: 100%;
  aspect-ratio: 8 / 5;
  border-radius: 20px;
  overflow: hidden;
  border: 1px solid var(--stroke);
  background: var(--glass);
  box-shadow: var(--shadow);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}
.frame .ant-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}
.frame .ant-image .ant-image-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  background: #0d1013;
}

.frame .ant-image-mask {
  display: none !important;
}
.loader {
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.25s ease;
  background: linear-gradient(100deg, transparent 18%, rgba(255, 255, 255, 0.13) 42%, transparent 66%);
  background-size: 220% 100%;
  animation: sheen 1.35s linear infinite;
  pointer-events: none;
}
.frame.is-loading .loader {
  opacity: 1;
}
@keyframes sheen {
  from {
    background-position: 130% 0;
  }
  to {
    background-position: -30% 0;
  }
}
.nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 48px;
  height: 48px;
  padding: 0;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 19px;
  line-height: 1;
  z-index: 3;
}
.nav.prev {
  left: 14px;
}
.nav.next {
  right: 14px;
}
.error {
  position: absolute;
  left: 50%;
  bottom: 16px;
  transform: translateX(-50%);
  display: none;
  max-width: min(90%, 520px);
  padding: 9px 14px;
  border-radius: 10px;
  background: var(--glass);
  border: 1px solid var(--stroke);
  color: var(--fg);
  font-size: 13px;
  text-align: center;
  backdrop-filter: blur(14px);
  z-index: 4;
}
.error.show {
  display: block;
}
footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 20px;
  padding: 14px 2px 0;
  font-size: 12.5px;
  color: var(--dim);
  font-variant-numeric: tabular-nums;
  flex: none;
}
footer a {
  color: var(--fg);
  text-decoration: none;
  border-bottom: 1px solid var(--stroke);
}
.hint kbd {
  font: inherit;
  font-size: 11.5px;
  padding: 1px 5px;
  border-radius: 5px;
  border: 1px solid var(--stroke);
  background: var(--glass);
}
.count {
  color: var(--fg);
}
.toast {
  position: fixed;
  left: 50%;
  bottom: max(26px, calc(env(safe-area-inset-bottom, 0px) + 8px));
  transform: translate(-50%, 14px);
  z-index: 1200;
  max-width: min(90vw, 560px);
  padding: 10px 16px;
  border-radius: 11px;
  border: 1px solid var(--stroke);
  background: var(--glass);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  color: var(--fg);
  font-size: 13px;
  text-align: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.22s ease, transform 0.22s ease;
  overflow-wrap: anywhere;
}
.toast.show {
  opacity: 1;
  transform: translate(-50%, 0);
}
@media (max-width: 620px) {
  .hint {
    display: none;
  }
  .nav {
    width: 44px;
    height: 44px;
  }
  .frame {
    aspect-ratio: 4 / 5;
    border-radius: 16px;
  }
  header {
    padding-bottom: 12px;
  }
  .actions button {
    padding: 8px 11px;
    font-size: 13px;
  }
  .brand {
    font-size: 10.5px;
    letter-spacing: 0.12em;
  }
  .node {
    display: none;
  }
}
@media (max-width: 620px) and (orientation: landscape) {
  .frame {
    aspect-ratio: 16 / 9;
  }
}
</style>