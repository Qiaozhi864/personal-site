<template>
  <section class="page" :class="isWuxia ? 'page-dark' : 'page-modern'">
    <div class="container">
      <h2 class="section-title">{{ isWuxia ? '问道' : 'Vibe Coding 历程' }}</h2>
      <p class="section-subtitle">{{ isWuxia ? '以 AI 为剑 · 步步为营' : '与 AI 工具共同成长的旅程' }}</p>

      <div class="timeline">
        <div class="timeline-line"></div>

        <div class="tl-item" v-for="(item, idx) in timeline" :key="idx" :class="{ right: idx % 2 === 1 }">
          <div class="tl-dot">
            <span class="dot-inner"></span>
          </div>
          <div class="tl-card">
            <div class="tl-date">{{ item.date }}</div>
            <h3>{{ item.title }}</h3>
            <p>{{ isWuxia ? item.desc_wuxia : item.desc_modern }}</p>
            <div class="tl-tags">
              <span v-for="tag in item.tags" :key="tag">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'VibeCoding',
  inject: ['theme'],
  computed: {
    isWuxia() { return this.theme() === 'wuxia' }
  },
  data() {
    return {
      timeline: [
        {
          date: '2025',
          title: '初窥门径',
          desc_wuxia: '初识 AI 编程之道, 以豆包为引, 探人机协作之妙. 虽技艺尚浅, 然已窥见奇门之无穷.',
          desc_modern: '初次接触 AI 编程工具, 从豆包开始, 学习使用 AI 辅助完成基础编程任务, 打开了 AI 协作开发的大门.',
          tags: ['豆包', 'AI 入门'],
        },
        {
          date: '2026.01',
          title: '小有所成',
          desc_wuxia: '得遇 DeepSeek 神兵, 借其力铸毕业之作. 从需求至交付, 人机合力, 初现锋芒.',
          desc_modern: '接触 DeepSeek, 借助其强大能力从零开始完成毕业设计. 涵盖需求分析, 架构设计, 编码实现全流程.',
          tags: ['DeepSeek', '毕业设计'],
        },
        {
          date: '2026.02',
          title: '博采众长',
          desc_wuxia: '先以 SeedDream 绘制 AI 动漫画卷, 复借 ChatGPT 生成海报图样. 纵横图像与文字之间, 技艺日益精进.',
          desc_modern: '使用 SeedDream 制作 AI 动漫风格图像, 同时接触 ChatGPT 生成宣传海报. 从纯代码领域拓展到 AI 图像生成, 视野进一步拓宽.',
          tags: ['SeedDream', 'ChatGPT', 'AI 动漫', '海报生成'],
        },
        {
          date: '2026.03',
          title: '登堂入室',
          desc_wuxia: '获 Claude CLI 利器, 独自铸就微信小程序. 往日需数周之功, 今数日可成, 始悟 AI 开发之真谛.',
          desc_modern: '开始使用 Claude CLI, 在其协助下独立完成微信小程序的完整开发. 从页面设计到后端逻辑, 效率大幅提升, 深刻体会到 AI 驱动开发的威力.',
          tags: ['Claude CLI', '微信小程序', '自主开发'],
        },
        {
          date: '2026.04',
          title: '炉火纯青',
          desc_wuxia: '得 Claude 桌面版, 重铸毕业设计, 删繁就简, 去芜存菁. 至此四器皆通: 豆包启蒙, DeepSeek 建功, Claude CLI 铸器, Claude 桌面版收官. 江湖路远, 此心不倦.',
          desc_modern: '接触 Claude 桌面版(Cowork), 对毕业设计进行全面重构与优化. 代码质量, 架构设计均有显著提升. 从豆包到 Claude, 一年之间, AI 工具已成开发利器.',
          tags: ['Claude Desktop', 'Cowork', '重构优化', '毕业设计'],
        },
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

.page-dark { background: var(--paper-dark); }
.page-modern { background: var(--paper-dark); }

/* ── 时间线 ── */
.timeline {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px 0;
}

.timeline-line {
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(180deg, var(--cinnabar), var(--gold), var(--cinnabar));
  transform: translateX(-50%);
}

.tl-item {
  position: relative;
  display: flex;
  align-items: flex-start;
  margin-bottom: 48px;
}

.tl-item:last-child { margin-bottom: 0; }

.tl-item.right {
  flex-direction: row-reverse;
}

.tl-dot {
  position: absolute;
  left: 50%;
  top: 28px;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 20px;
  border: 3px solid var(--cinnabar);
  border-radius: 50%;
  background: var(--white);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
}

.dot-inner {
  width: 8px;
  height: 8px;
  background: var(--cinnabar);
  border-radius: 50%;
}

.tl-card {
  width: 44%;
  background: var(--white);
  border: var(--border-style);
  padding: 28px;
  transition: all 0.3s;
  border-radius: var(--radius);
}

.tl-card:hover {
  border-color: var(--cinnabar);
  box-shadow: var(--shadow-lg);
  transform: translateY(-3px);
}

.tl-date {
  display: inline-block;
  font-family: var(--font-display);
  font-size: 20px;
  color: var(--cinnabar);
  letter-spacing: 3px;
  margin-bottom: 8px;
  transition: font-family 0.4s ease;
}

.tl-card h3 {
  font-family: var(--font-display);
  font-size: 22px;
  font-weight: 400;
  letter-spacing: 4px;
  margin-bottom: 12px;
  color: var(--ink);
  transition: font-family 0.4s ease;
}

.tl-card p {
  font-size: 14px;
  color: var(--ink-fade);
  line-height: 1.9;
  letter-spacing: 0.5px;
  margin-bottom: 16px;
}

.tl-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.tl-tags span {
  display: inline-block;
  padding: 3px 10px;
  font-size: 11px;
  color: var(--cinnabar);
  background: rgba(192, 64, 64, 0.06);
  border: 1px solid rgba(192, 64, 64, 0.2);
  letter-spacing: 1px;
  border-radius: 10px;
}

@media (max-width: 768px) {
  .timeline-line { left: 20px; }

  .tl-item,
  .tl-item.right {
    flex-direction: row;
    padding-left: 50px;
  }

  .tl-dot {
    left: 20px;
  }

  .tl-card {
    width: 100%;
  }
}
</style>
