<template>
  <section class="page" :class="isWuxia ? 'page-light' : 'page-modern'">
    <div class="container">
      <h2 class="section-title">{{ isWuxia ? '历练' : '实习经历' }}</h2>
      <p class="section-subtitle">{{ isWuxia ? '初 入 江 湖 · 小 试 牛 刀' : '实践出真知' }}</p>

      <template v-for="(exp, idx) in experiences" :key="exp.company">
        <div class="exp-card">
          <div class="exp-top">
            <div class="exp-left">
              <h3>{{ exp.company }}</h3>
              <span class="exp-role">{{ exp.role }}</span>
              <span class="exp-period">{{ exp.period }}</span>
            </div>
            <div class="exp-stamp">
              <span>{{ exp.seal }}</span>
            </div>
          </div>

          <div class="exp-section">
            <h4>{{ isWuxia ? '· 所司之事 ·' : '工作内容' }}</h4>
            <ul>
              <li v-for="(duty, di) in (isWuxia ? exp.duties_wuxia : exp.duties_modern)" :key="di">{{ duty }}</li>
            </ul>
          </div>

          <div class="exp-section" v-if="exp.results">
            <h4>{{ isWuxia ? '· 所成之功 ·' : '实习成果' }}</h4>
            <div class="results">
              <div class="result-card" v-for="(res, ri) in (isWuxia ? exp.results_wuxia : exp.results_modern)" :key="ri">
                <span class="result-num">{{ res.num }}</span>
                <span class="result-desc">{{ res.desc }}</span>
              </div>
            </div>
          </div>
        </div>
      </template>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Experience',
  inject: ['theme'],
  computed: {
    isWuxia() { return this.theme() === 'wuxia' }
  },
  data() {
    return {
      experiences: [
        {
          company: '光鉴科技',
          role: '数据采集工程师',
          period: '2026.05 - 2026.06',
          seal: '历',
          duties_wuxia: [
            '持光鉴算法之器, 于虚幻三境中采游戏数据, 检场景画面, 以为 AI 训练之资',
            '以 Python 脚本行分类之法, 筛拣脏数据, 净化数据之源',
            '司采集场景之发放修缮, 归档有方',
            '撰自动化脚本, 化繁为简, 事半功倍',
            '为新入弟子讲授设备用法, 传道解惑',
            '临高并发之局, 筹最优采集之策与人员之配',
          ],
          duties_modern: [
            '使用光鉴科技算法对游戏数据进行采集, 在虚幻引擎3中检查场景及采集画面质量, 最终作为AI训练数据',
            '使用Python脚本及算法对采集数据进行分类, 分拣并清理脏数据',
            '负责采集场景的发放, 问题修复及归档管理',
            '编写自动化脚本简化重复性工作流程',
            '对新员工进行设备使用培训',
            '在高并发场景下制定最高效的采集方案与人员安排',
          ],
          results: true,
          results_wuxia: [
            { num: '+10%', desc: '千人采集大役, 献策改良插件, 均效提十之一成, 误率降二成.' },
            { num: '⚡', desc: '创谬数据速删之法与个体数据瞬移之策, 清洗之效大增.' },
          ],
          results_modern: [
            { num: '+10%', desc: '千人数据采集项目中, 针对现有采集插件提出优化建议, 成功提升平均采集效率10%, 出错率降低20%.' },
            { num: '⚡', desc: '提出错误数据的快速删除方案和个别数据的快速转移方案, 大幅提升数据清洗效率.' },
          ],
        },
        {
          company: '正数智慧',
          role: '数据质检员',
          period: '2025.09 - 2026.01',
          seal: '智',
          duties_wuxia: [
            '司游戏数据采集之事, 于虚幻三境中查场景与画面之瑕, 甄别良莠, 终馈于 AI 以为训练之资',
            '掌采集场景之发放与修缮, 定其优劣, 归入档阁',
            '撰自动化之脚本, 减重复之劳, 增流转之效',
          ],
          duties_modern: [
            '主要负责游戏数据的采集, 同时在虚幻引擎3中对场景及采集画面进行检查, 最后喂给AI作为训练数据',
            '负责对采集场景的发放和简单修复, 最后进行归档',
            '编写自动化脚本使对应的工作更加简化',
          ],
          results: false,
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

.page-light { background: var(--paper); }
.page-modern { background: var(--paper-dark); }

.exp-card {
  background: var(--white);
  border: var(--border-style);
  padding: 40px 36px;
  margin-bottom: 32px;
  border-radius: var(--radius);
}

.exp-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 32px;
  padding-bottom: 24px;
  border-bottom: 1px solid #e8e0d0;
}

.exp-left h3 {
  font-family: var(--font-display);
  font-size: 32px;
  font-weight: 400;
  letter-spacing: 6px;
  transition: font-family 0.4s ease;
}

.exp-role {
  display: inline-block;
  margin-top: 8px;
  font-size: 14px;
  color: var(--cinnabar);
  letter-spacing: 3px;
  padding: 3px 16px;
  border: 1px solid rgba(192, 64, 64, 0.3);
  border-radius: 12px;
}

.exp-period {
  display: inline-block;
  margin-top: 8px;
  margin-left: 12px;
  font-size: 13px;
  color: var(--ink-fade);
  letter-spacing: 2px;
}

.exp-stamp {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  border: 2.5px solid var(--cinnabar);
  border-radius: 50%;
  transform: rotate(-10deg);
}

.exp-stamp span {
  font-family: var(--font-display);
  font-size: 28px;
  color: var(--cinnabar);
  transition: font-family 0.4s ease;
}

.exp-section {
  margin-bottom: 28px;
}

.exp-section:last-child { margin-bottom: 0; }

.exp-section h4 {
  font-size: 16px;
  font-weight: 600;
  color: var(--cinnabar);
  letter-spacing: 4px;
  margin-bottom: 16px;
}

.exp-section ul {
  list-style: none;
  padding: 0;
}

.exp-section ul li {
  position: relative;
  padding-left: 24px;
  margin-bottom: 10px;
  font-size: 14px;
  color: var(--ink-light);
  line-height: 1.9;
  letter-spacing: 0.5px;
}

.exp-section ul li::before {
  content: '·';
  position: absolute;
  left: 8px;
  color: var(--cinnabar);
  font-weight: bold;
}

.results {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
}

.result-card {
  background: var(--paper);
  padding: 24px;
  border: 1px solid #e8e0d0;
  border-radius: 8px;
}

.result-num {
  display: block;
  font-family: var(--font-display);
  font-size: 32px;
  color: var(--cinnabar);
  margin-bottom: 10px;
  transition: font-family 0.4s ease;
}

.result-desc {
  font-size: 13px;
  color: var(--ink-fade);
  line-height: 1.8;
  letter-spacing: 0.5px;
}

@media (max-width: 900px) {
  .results { grid-template-columns: 1fr; }
}
</style>
