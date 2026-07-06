<template>
  <div class="app">
    <!-- 顶部导航 -->
    <nav class="nav" :class="{ scrolled: isScrolled }">
      <div class="container nav-inner">
        <a href="#" class="nav-logo" @click.prevent="toggleTheme" :title="theme === 'wuxia' ? '切换现代风格' : '切换武侠风格'">
          <span class="logo-seal">陈</span>
        </a>
        <div class="nav-links">
          <router-link to="/">首页</router-link>
          <router-link to="/about">{{ theme === 'wuxia' ? '生平' : '关于' }}</router-link>
          <router-link to="/skills">{{ theme === 'wuxia' ? '武艺' : '技能' }}</router-link>
          <router-link to="/projects">{{ theme === 'wuxia' ? '功绩' : '项目' }}</router-link>
          <router-link to="/experience">{{ theme === 'wuxia' ? '历练' : '实习' }}</router-link>
          <router-link to="/vibe-coding">{{ theme === 'wuxia' ? '问道' : '历程' }}</router-link>
          <router-link to="/contact">{{ theme === 'wuxia' ? '飞鸽' : '联系' }}</router-link>
        </div>
      </div>
    </nav>

    <!-- 路由视图 -->
    <router-view v-slot="{ Component }">
      <transition name="scroll" mode="out-in">
        <component :is="Component" :key="$route.path" />
      </transition>
    </router-view>

    <!-- 底部 -->
    <footer class="footer">
      <div class="footer-line"></div>
      <p>{{ theme === 'wuxia' ? '江湖路远 · 后会有期' : '感谢访问' }} &copy; 2026 陈俊男</p>
      <p class="footer-sub">Built with Vue.js &amp; AI (Claude Code)</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  provide() {
    return { theme: () => this.theme }
  },
  data() {
    return {
      isScrolled: false,
      theme: 'wuxia'
    }
  },
  methods: {
    handleScroll() {
      this.isScrolled = window.scrollY > 50
    },
    toggleTheme() {
      this.theme = this.theme === 'wuxia' ? 'modern' : 'wuxia'
      document.documentElement.setAttribute('data-theme', this.theme)
      localStorage.setItem('theme', this.theme)
    }
  },
  mounted() {
    window.addEventListener('scroll', this.handleScroll)
    const saved = localStorage.getItem('theme')
    if (saved) {
      this.theme = saved
      document.documentElement.setAttribute('data-theme', saved)
    }
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.handleScroll)
  }
}
</script>

<style>
/* ── 导航栏 ── */
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 18px 0;
  transition: all 0.4s ease;
}

.nav.scrolled {
  background: rgba(245, 240, 232, 0.94);
  backdrop-filter: blur(10px);
  box-shadow: 0 1px 0 rgba(0, 0, 0, 0.06);
  padding: 10px 0;
}

[data-theme="modern"] .nav.scrolled {
  background: rgba(255, 255, 255, 0.94);
}

.nav-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* 朱砂印章 Logo */
.nav-logo {
  text-decoration: none;
}

.logo-seal {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border: 2.5px solid var(--cinnabar);
  color: var(--cinnabar);
  font-family: 'Ma Shan Zheng', cursive;
  font-size: 24px;
  border-radius: 50%;
  line-height: 1;
  transition: all 0.3s ease;
}

.logo-seal:hover {
  background: var(--cinnabar);
  color: var(--white);
}

.nav-links {
  display: flex;
  gap: 36px;
}

.nav-links a {
  font-size: 16px;
  font-weight: 400;
  color: var(--ink-light);
  letter-spacing: 4px;
  position: relative;
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 1px;
  background: var(--cinnabar);
  transition: width 0.3s ease;
}

.nav-links a:hover::after,
.nav-links a.router-link-active::after {
  width: 100%;
}

.nav-links a.router-link-active {
  color: var(--cinnabar);
}

/* ── 页面过渡 ── */
.scroll-enter-active {
  transition: all 0.4s ease;
}

.scroll-leave-active {
  transition: all 0.3s ease;
}

.scroll-enter-from {
  opacity: 0;
  transform: translateX(40px);
}

.scroll-leave-to {
  opacity: 0;
  transform: translateX(-40px);
}

/* ── 底部 ── */
.footer {
  padding: 48px 0 36px;
  text-align: center;
  background: var(--paper-dark);
  transition: background 0.4s ease;
}

.footer-line {
  width: 60px;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--cinnabar), transparent);
  margin: 0 auto 24px;
}

.footer p {
  font-size: 15px;
  color: var(--ink-fade);
  letter-spacing: 4px;
}

.footer-sub {
  font-size: 12px !important;
  color: #aaa !important;
  letter-spacing: 2px !important;
  margin-top: 8px;
}

@media (max-width: 900px) {
  .nav-links { gap: 18px; }
  .nav-links a { letter-spacing: 2px; font-size: 14px; }
}
</style>
