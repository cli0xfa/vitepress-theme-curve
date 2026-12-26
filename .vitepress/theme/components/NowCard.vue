<template>
  <aside class="now s-card">
    <h2>最近在做</h2>
    <p>刚把小栈部署到 Cloudflare Pages。最近在调手机上的排版，也在琢磨第一篇写些什么。</p>
    <a :href="theme.siteMeta.author.link + '/vitepress-theme-curve'" target="_blank">看看小栈的源码 ↗</a>
  </aside>
</template>

<script setup>
const { theme } = useData();
</script>

<style scoped>
.now { width: min(100%, 340px); padding: 25px; align-self: flex-start; }
h2 { margin: 0; font-size: 19px; display: flex; align-items: center; gap: 12px; }
h2::before { content: ""; width: 8px; height: 8px; border-radius: 50%; background: #40ac8d; box-shadow: 0 0 0 5px #40ac8d1c; }
p { margin: 14px 0; color: var(--main-font-second-color); line-height: 1.85; }
a { color: var(--main-color); font-size: 14px; }
@media (max-width: 800px) { .now { width: 100%; } }
</style>
