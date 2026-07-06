<template>
  <section class="page" :class="isWuxia ? 'page-light' : 'page-modern'">
    <div class="container">
      <h2 class="section-title">{{ isWuxia ? '武艺' : '技术能力' }}</h2>
      <p class="section-subtitle">{{ isWuxia ? '十 八 般 技 艺 · 样 样 精 通' : '掌握的技术栈与工具' }}</p>

      <div class="skills-grid">
        <div class="skill-card" v-for="cat in categories" :key="cat.wuxia">
          <div class="skill-header">
            <span class="skill-icon">{{ cat.icon }}</span>
            <h3>{{ isWuxia ? cat.wuxia : cat.modern }}</h3>
          </div>
          <div class="skill-tags">
            <span v-for="tag in cat.tags" :key="tag">{{ tag }}</span>
          </div>
        </div>
      </div>

      <div class="skill-bars">
        <div class="bar-item" v-for="bar in bars" :key="bar.name">
          <div class="bar-header">
            <span class="bar-name">{{ bar.name }}</span>
            <span class="bar-level">{{ isWuxia ? bar.level + '成' : bar.level * 10 + '%' }}</span>
          </div>
          <div class="bar-track">
            <div class="bar-fill" :style="{ width: bar.level * 10 + '%' }"></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Skills',
  inject: ['theme'],
  computed: {
    isWuxia() { return this.theme() === 'wuxia' }
  },
  data() {
    return {
      categories: [
        { wuxia: '后端功法', modern: '后端', icon: '⚔️', tags: ['Java', 'Spring Boot', 'MyBatis-Plus', 'JPA', 'Spring Security', 'JWT', 'RESTful API', 'Swagger'] },
        { wuxia: '前端身法', modern: '前端', icon: '🛡️', tags: ['Vue 3', 'HTML5 / CSS3', 'JavaScript', 'Element UI', '微信小程序', 'Lombok'] },
        { wuxia: '丹房器皿', modern: '数据库 & 运维', icon: '🏺', tags: ['MySQL', 'Redis', 'Docker', 'Nginx', 'Git', 'Postman'] },
        { wuxia: '奇门遁甲', modern: '工具 & 其他', icon: '🔮', tags: ['IDEA', 'VSCode', 'Claude Code', 'Codex', 'PR / PS', 'Python'] },
      ],
      bars: [
        { name: 'Java / Spring Boot', level: 8 },
        { name: 'Vue 3 / 前端', level: 7 },
        { name: 'MySQL / Redis', level: 7 },
        { name: 'Docker / Nginx', level: 6 },
        { name: 'AI 工具协作', level: 9 },
        { name: '微信小程序', level: 6 },
      ]
    }
  }
}
</script>

<style scoped>
.page {
  padding: 160px 0 100px;
  min-height: 100vh;
  transition: background 0.4s ease;
}

.page-light { background: var(--paper); }
.page-modern { background: var(--paper-dark); }

.skills-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  margin-bottom: 60px;
}

.skill-card {
  background: var(--white);
  border: var(--border-style);
  padding: 28px;
  transition: all 0.3s;
  border-radius: var(--radius);
}

.skill-card:hover {
  border-color: var(--gold);
  box-shadow: var(--shadow);
}

.skill-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 18px;
  padding-bottom: 14px;
  border-bottom: 1px solid #e8e0d0;
}

.skill-icon { font-size: 24px; }

.skill-header h3 {
  font-family: var(--font-display);
  font-size: 22px;
  font-weight: 400;
  letter-spacing: 3px;
  transition: font-family 0.4s ease;
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-tags span {
  display: inline-block;
  padding: 5px 14px;
  background: var(--paper);
  border: 1px solid #e0d8c8;
  font-size: 12px;
  color: var(--ink-light);
  letter-spacing: 1px;
  transition: all 0.2s;
  border-radius: 20px;
}

.skill-tags span:hover {
  border-color: var(--cinnabar);
  color: var(--cinnabar);
  background: rgba(192, 64, 64, 0.04);
}

.skill-bars {
  max-width: 700px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.bar-item {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.bar-header {
  display: flex;
  justify-content: space-between;
}

.bar-name {
  font-size: 14px;
  color: var(--ink);
  letter-spacing: 2px;
}

.bar-level {
  color: var(--cinnabar);
  font-family: var(--font-display);
  font-size: 16px;
  transition: font-family 0.4s ease;
}

.bar-track {
  height: 6px;
  background: var(--paper-dark);
  border: 1px solid #e0d8c8;
  border-radius: 3px;
}

.bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--cinnabar), var(--gold));
  transition: width 1.2s ease;
  border-radius: 3px;
}

@media (max-width: 900px) {
  .skills-grid { grid-template-columns: 1fr; }
}
</style>
