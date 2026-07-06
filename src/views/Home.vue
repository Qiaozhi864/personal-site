<template>
  <section class="hero">
    <div class="ink-stain ink-stain-1"></div>
    <div class="ink-stain ink-stain-2"></div>
    <div class="ink-stain ink-stain-3"></div>

    <div class="container">
      <div class="hero-content">
        <div class="hero-label">
          <span class="label-line"></span>
          <span class="label-text">{{ isWuxia ? '后 端 开 发 工 程 师' : 'Backend Developer' }}</span>
          <span class="label-line"></span>
        </div>

        <h1 class="hero-name">
          <span class="name-char">陈</span>
          <span class="name-char">俊</span>
          <span class="name-char">男</span>
        </h1>

        <p class="hero-desc" v-if="isWuxia">
          弱冠之年, 习软件之术于温州. 善使 Spring Boot 长剑, Vue 3 为盾,
          以 AI 为奇兵. 先后铸就网店系统,记账小筑二器,
          今欲寻一方天地, 以代码为笔墨, 书江湖新篇.
        </p>
        <p class="hero-desc" v-else>
          21岁, 软件技术专业应届毕业生. 具备扎实的前后端开发能力,
          熟练使用 Spring Boot, MyBatis-Plus, Vue 3 等主流框架,
          有丰富的 AI 编程工具使用经验, 独立完成过网店系统和记账小程序等多个完整项目.
        </p>

        <div class="hero-tags">
          <span class="tag">📍 杭州</span>
          <span class="tag">🎓 温州科技职业学院</span>
          <span class="tag">{{ isWuxia ? '💰 求薪 3-7K' : '💼 期望薪资 3-7K' }}</span>
        </div>

        <div class="hero-actions">
          <router-link to="/projects" class="btn btn-primary">{{ isWuxia ? '览吾功绩' : '查看项目' }}</router-link>
          <router-link to="/contact" class="btn btn-ghost">{{ isWuxia ? '飞鸽传书' : '联系我' }}</router-link>
        </div>
      </div>

      <div class="hero-seal" v-if="isWuxia">
        <div class="seal">俊男</div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Home',
  inject: ['theme'],
  computed: {
    isWuxia() { return this.theme() === 'wuxia' }
  }
}
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  padding: 160px 0 120px;
  background:
    linear-gradient(180deg, var(--paper) 0%, var(--paper-dark) 100%);
  transition: background 0.4s ease;
}

.container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 60px;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 620px;
}

.hero-label {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 24px;
}

.label-line {
  width: 40px;
  height: 1px;
  background: var(--cinnabar);
}

.label-text {
  font-size: 13px;
  color: var(--cinnabar);
  letter-spacing: 8px;
  font-weight: 400;
}

.hero-name {
  display: flex;
  gap: 12px;
  margin-bottom: 28px;
}

.name-char {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 90px;
  height: 90px;
  font-family: var(--font-display);
  font-size: 64px;
  font-weight: 400;
  color: var(--ink);
  background: var(--white);
  border: 1px solid #d0c8b8;
  transition: all 0.3s ease;
  border-radius: var(--radius);
}

.name-char:hover {
  color: var(--cinnabar);
  border-color: var(--cinnabar);
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}

.hero-desc {
  font-size: 16px;
  color: var(--ink-fade);
  line-height: 2;
  letter-spacing: 1px;
  margin-bottom: 28px;
  text-indent: 2em;
}

.hero-tags {
  display: flex;
  gap: 16px;
  margin-bottom: 44px;
}

.tag {
  font-size: 13px;
  color: var(--ink-fade);
  background: var(--paper-dark);
  padding: 6px 18px;
  border: 1px solid #d0c8b8;
  letter-spacing: 1px;
  border-radius: 20px;
}

.hero-actions {
  display: flex;
  gap: 20px;
}

.btn {
  display: inline-flex;
  align-items: center;
  padding: 14px 36px;
  font-family: var(--font-body);
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 4px;
  transition: all 0.3s;
  cursor: pointer;
  border: none;
  text-decoration: none;
  border-radius: 8px;
}

.btn-primary {
  background: var(--cinnabar);
  color: var(--white);
  box-shadow: var(--shadow);
}

.btn-primary:hover {
  background: var(--cinnabar-light);
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
  color: var(--white);
}

.btn-ghost {
  background: transparent;
  color: var(--ink);
  border: 1px solid var(--ink);
}

.btn-ghost:hover {
  border-color: var(--cinnabar);
  color: var(--cinnabar);
}

.hero-seal {
  position: relative;
  z-index: 2;
  flex-shrink: 0;
}

.ink-stain {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
  z-index: 0;
}

.ink-stain-1 {
  width: 500px;
  height: 500px;
  top: -100px;
  right: -150px;
  background: radial-gradient(circle, rgba(26, 26, 26, 0.04) 0%, transparent 70%);
}

.ink-stain-2 {
  width: 300px;
  height: 300px;
  bottom: 50px;
  left: -80px;
  background: radial-gradient(circle, rgba(184, 134, 11, 0.05) 0%, transparent 70%);
}

.ink-stain-3 {
  width: 200px;
  height: 200px;
  top: 40%;
  right: 20%;
  background: radial-gradient(circle, rgba(192, 64, 64, 0.04) 0%, transparent 70%);
}

@media (max-width: 900px) {
  .name-char {
    width: 70px;
    height: 70px;
    font-size: 48px;
  }
  .hero-seal { display: none; }
  .hero-desc { font-size: 14px; }
}
</style>
