<template>
  <section class="intro">
    <div class="bio">
      <h1>你好，我是 <span>Yuan</span>。</h1>
      <p>平时研究 Windows 内核，偶尔写点小工具。<br />这里记下我踩过的坑，还有那些折腾到深夜才想通的问题。</p>
      <div class="actions">
        <a href="/pages/about">认识我 <span>↗</span></a>
        <a :href="theme.siteMeta.author.link" target="_blank">
          GitHub ↗
        </a>
      </div>
    </div>
    <div class="portrait">
      <img :src="theme.siteMeta.author.cover" width="224" height="224" alt="Yuan 的 GitHub 头像" />
      <span aria-hidden="true">✦</span>
    </div>
  </section>
</template>

<script setup>
const { theme } = useData();
</script>

<style scoped lang="scss">
.intro {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: clamp(40px, 5vw, 78px) 9% clamp(40px, 5vw, 78px) 7%;
  margin: 1rem 0 2.5rem;
  border-radius: 28px;
  color: #253453;
  background: radial-gradient(ellipse at 90% -10%, #ffe3d0, transparent 55%),
    linear-gradient(115deg, #e8efff, #f2efff 55%, #d5e2ff);
  h1 { margin: 0; font-size: clamp(36px, 4vw, 58px); letter-spacing: -.04em; line-height: 1.28; }
  h1 span { color: #5069aa; }
  p { margin: 18px 0 28px; font-size: 17px; line-height: 1.95; color: #455375; }
  .actions {
    display: flex;
    gap: 12px;
    a {
      display: flex;
      align-items: center;
      gap: 9px;
      border-radius: 30px;
      padding: 11px 21px;
      background: #ffffffb3;
      color: #34466b;
      font-weight: 600;
      transition: transform .2s;
      &:first-child { background: #465e98; color: white; }
      &:hover { transform: translateY(-3px); }
    }
  }
}
.portrait {
  position: relative;
  flex: none;
  width: clamp(176px, 19vw, 235px);
  img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 50%;
    border: 7px solid #ffffffcf;
    box-shadow: 0 16px 35px #5266a124;
  }
  &::before {
    content: "";
    position: absolute;
    inset: -8%;
    border-radius: 50%;
    border: 1px dashed #657ab16b;
  }
  span {
    position: absolute;
    right: 0;
    top: -6%;
    font-size: 46px;
    color: #ffe48d;
    text-shadow: 0 1px 3px #aa7924;
    transform: rotate(12deg);
  }
}
:global(html.dark) .intro {
  background: radial-gradient(ellipse at 90% -10%, #55404f, transparent 60%), linear-gradient(115deg, #202c48, #303657);
  color: #fafaff;
  h1 span { color: #b0c6ff; }
  p { color: #d5dcf2; }
}
@media (max-width: 760px) {
  .intro {
    flex-direction: column-reverse;
    padding: 36px 20px 30px;
    margin: 0 0 2rem;
    text-align: center;
    h1 { font-size: clamp(26px, 7vw, 36px); }
    p { font-size: 15px; margin: 12px auto 22px; text-wrap: balance; }
    .actions { justify-content: center; font-size: 14px; }
    .actions a { padding: 10px 15px; }
  }
  .portrait { width: 124px; }
  .portrait span { font-size: 30px; }
}
</style>
