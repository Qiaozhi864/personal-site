<template>
  <section class="page" :class="isWuxia ? 'page-dark' : 'page-modern'">
    <div class="container">
      <h2 class="section-title">{{ isWuxia ? '生平' : '关于我' }}</h2>
      <p class="section-subtitle">{{ isWuxia ? '往 事 如 烟 · 技 艺 随 身' : '后端开发 | AI 工具深度用户 | 持续学习' }}</p>

      <div class="about-grid">
        <div class="about-card">
          <div class="card-seal">{{ isWuxia ? '后' : '☕' }}</div>
          <h3>{{ isWuxia ? '后端功法' : '后端开发' }}</h3>
          <p>{{ isWuxia ? '擅使 IDEA 利刃, 修习 Spring Boot 心法,MyBatis-Plus 剑诀,JPA 内功. 以 Lombok 化繁为简, 一招一式皆有章法, 增删改查游刃有余.' : '熟练使用 IDEA 进行 Java 开发, 掌握 Spring Boot, MyBatis-Plus, JPA 等后端主流框架. 善于利用 Lombok 简化代码结构, 结合 JPA 实现高效增删改查, 具备良好的代码规范意识.' }}</p>
          <div class="card-line"></div>
          <div class="card-tags">
            <span>Spring Boot</span>
            <span>MyBatis-Plus</span>
            <span>JPA</span>
            <span>Lombok</span>
          </div>
        </div>

        <div class="about-card">
          <div class="card-seal">{{ isWuxia ? '前' : '🎨' }}</div>
          <h3>{{ isWuxia ? '前端身法' : '前端开发' }}</h3>
          <p>{{ isWuxia ? 'Vue 3 为盾, HTML/CSS 为根基, Element UI 如暗器般轻巧. 亦涉猎微信小程序之道, 以 VSCode 为随身短刃, 前后贯通.' : '熟悉 Vue 3 框架, 接触过 HTML5 + CSS 布局和微信小程序开发. 习惯使用 VSCode 配合 Element UI 组件库完成界面构建, 能够独立完成前后端联调.' }}</p>
          <div class="card-line"></div>
          <div class="card-tags">
            <span>Vue 3</span>
            <span>Element UI</span>
            <span>小程序</span>
            <span>VSCode</span>
          </div>
        </div>

        <div class="about-card">
          <div class="card-seal">{{ isWuxia ? '智' : '🤖' }}</div>
          <h3>{{ isWuxia ? 'AI 奇门' : 'AI 协作开发' }}</h3>
          <p>{{ isWuxia ? '通晓 Claude Code,Codex 等神兵利器, 借 AI 之力铸就网店系统与记账小筑. 人机合力, 事半功倍, 此乃新时代武者必备之术.' : '有丰富的 Claude Code, Codex 等 AI 编程工具使用经验. 在 AI 协助下独立完成了网店系统和记账小程序两个完整项目, 具备高效的问题排查与调试能力.' }}</p>
          <div class="card-line"></div>
          <div class="card-tags">
            <span>Claude Code</span>
            <span>Codex</span>
            <span>AI 协作</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'About',
  inject: ['theme'],
  computed: {
    isWuxia() { return this.theme === 'wuxia' }
  }
}
</script>

<style scoped>
.page {
  padding: 160px 0 100px;
  min-height: 100vh;
  transition: background 0.4s ease;
}

.page-dark {
  background: var(--paper-dark);
}

.page-modern {
  background: var(--paper-dark);
}

.about-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}

.about-card {
  background: var(--white);
  border: var(--border-style);
  padding: 36px 28px;
  transition: all 0.4s ease;
  position: relative;
  text-align: center;
  border-radius: var(--radius);
}

.about-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: var(--cinnabar);
}

.card-seal {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 50px;
  height: 50px;
  border: 2px solid var(--cinnabar);
  color: var(--cinnabar);
  font-family: var(--font-display);
  font-size: 24px;
  border-radius: 50%;
  margin-bottom: 16px;
  transition: all 0.4s ease;
}

.about-card h3 {
  font-family: var(--font-display);
  font-size: 24px;
  font-weight: 400;
  margin-bottom: 14px;
  color: var(--ink);
  letter-spacing: 3px;
  transition: font-family 0.4s ease;
}

.about-card p {
  font-size: 14px;
  color: var(--ink-fade);
  line-height: 1.9;
  letter-spacing: 0.5px;
  margin-bottom: 20px;
}

.card-line {
  width: 30px;
  height: 1px;
  background: var(--cinnabar);
  margin: 0 auto 16px;
  opacity: 0.5;
}

.card-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
}

.card-tags span {
  font-size: 12px;
  color: var(--ink-fade);
  background: var(--paper);
  padding: 3px 12px;
  border: 1px solid #e0d8c8;
  letter-spacing: 1px;
  border-radius: 4px;
}

@media (max-width: 900px) {
  .about-grid { grid-template-columns: 1fr; }
}
</style>
