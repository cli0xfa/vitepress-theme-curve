<template>
  <section class="s-card profile">
    <img :src="theme.siteMeta.author.cover" alt="Yuan" width="106" height="106" />
    <h1>你好，我是 Yuan。</h1>
    <p>我喜欢研究 Windows 内核，也喜欢写些自己用得上的小工具。在 GitHub 上，我用的是 <a :href="theme.siteMeta.author.link">{{ handle }}</a>。</p>
    <p>有些问题解决以后，过几个月又得从头查一遍。于是有了这间小栈，留给自己翻笔记，也留给碰到同样问题的人。</p>
    <p>小栈从 {{ theme.since }} 开始营业，使用 VitePress 和 Curve 主题，托管在 Cloudflare Pages。</p>
    <a href="/rss.xml" target="_blank">订阅 RSS ↗</a>
  </section>
</template>
<script setup>
const { theme } = useData();
const handle = theme.value.siteMeta.author.link.split("/").pop();
</script>
<style scoped>
.profile { max-width: 760px; margin: 2rem auto; padding: clamp(24px, 6vw, 72px); }
img { border-radius: 50%; }
h1 { margin: 20px 0; font-size: 30px; }
p { line-height: 2; margin-bottom: 1em; }
a { color: var(--main-color); }
</style>
