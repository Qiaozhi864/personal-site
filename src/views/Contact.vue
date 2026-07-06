<template>
  <section class="page" :class="isWuxia ? 'page-dark' : 'page-modern'">
    <div class="container">
      <h2 class="section-title">{{ isWuxia ? '飞鸽' : '联系方式' }}</h2>
      <p class="section-subtitle">{{ isWuxia ? '若 有 高 见 · 盼 赐 音 书' : '欢迎交流与合作' }}</p>

      <div class="contact-grid">
        <a href="tel:19518688259" class="contact-card">
          <div class="contact-seal"><span>📞</span></div>
          <span class="contact-label">{{ isWuxia ? '万里传音' : '电话' }}</span>
          <span class="contact-value">19518688259</span>
        </a>

        <div class="contact-card">
          <div class="contact-seal"><span>💻</span></div>
          <span class="contact-label">{{ isWuxia ? '洞府门庭' : 'GitHub / 博客' }}</span>
          <span class="contact-value">个人博客 & Git</span>
        </div>

        <div class="contact-card">
          <div class="contact-seal"><span>📍</span></div>
          <span class="contact-label">{{ isWuxia ? '欲往之地' : '期望城市' }}</span>
          <span class="contact-value">杭州</span>
        </div>

        <div class="contact-card">
          <div class="contact-seal"><span>🎓</span></div>
          <span class="contact-label">{{ isWuxia ? '师承何处' : '学历' }}</span>
          <span class="contact-value">软件技术</span>
        </div>
      </div>

      <div class="contact-poem" v-if="isWuxia">
        <p>山 不 厌 高 · 海 不 厌 深</p>
        <p class="poem-sub">周公吐哺 · 天下归心</p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Contact',
  inject: ['theme'],
  computed: {
    isWuxia() { return this.theme() === 'wuxia' }
  }
}
</script>

<style scoped>
.page {
  padding: 160px 0 100px;
  min-height: 100vh;
  transition: background 0.4s ease;
}

.page-dark { background: var(--paper-dark); }
.page-modern { background: var(--paper-dark); }

.contact-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}

.contact-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  background: var(--white);
  border: var(--border-style);
  text-align: center;
  transition: all 0.4s;
  text-decoration: none;
  color: inherit;
  border-radius: var(--radius);
}

.contact-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: var(--cinnabar);
}

.contact-seal {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  border: 2px solid var(--cinnabar);
  border-radius: 50%;
  margin-bottom: 16px;
  font-size: 24px;
}

.contact-label {
  font-size: 13px;
  color: var(--cinnabar);
  letter-spacing: 4px;
  margin-bottom: 8px;
}

.contact-value {
  font-size: 15px;
  font-weight: 400;
  color: var(--ink);
  letter-spacing: 1px;
}

.contact-poem {
  margin-top: 64px;
  text-align: center;
}

.contact-poem p {
  font-family: var(--font-display);
  font-size: 28px;
  color: var(--ink-fade);
  letter-spacing: 8px;
  transition: font-family 0.4s ease;
}

.poem-sub {
  color: var(--cinnabar) !important;
  margin-top: 8px;
}

@media (max-width: 900px) {
  .contact-grid { grid-template-columns: repeat(2, 1fr); }
}
</style>
