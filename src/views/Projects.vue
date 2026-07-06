<template>
  <section class="page" :class="isWuxia ? 'page-dark' : 'page-modern'">
    <div class="container">
      <h2 class="section-title">{{ isWuxia ? '功绩' : '项目经历' }}</h2>
      <p class="section-subtitle">{{ isWuxia ? '铸 器 有 痕 · 不 负 江 湖' : 'AI 协助下独立完成的项目' }}</p>

      <div class="projects-grid">
        <!-- 项目一 -->
        <div class="project-card">
          <div class="project-seal">{{ isWuxia ? '壹' : '01' }}</div>
          <div class="project-body">
            <div class="project-header">
              <h3>服装网店系统</h3>
              <span class="project-subtitle-text">全栈电商 · 2026.03-04</span>
            </div>
            <p class="project-desc" v-if="isWuxia">
              以 Spring Boot 为骨, Vue 3 为面, 铸就一整套电商法器. 商品流转, 购物车策, 订单交割, 尽在其中.
            </p>
            <p class="project-desc" v-else>
              基于 Spring Boot + Vue 3 的全栈电商系统, 涵盖商品浏览, 购物车, 下单, 订单管理等完整购物链路. 技术栈: Spring Boot / Spring Security / JWT / Redis / MySQL / Vue 3 / Docker / Nginx / Swagger.
            </p>

            <div class="highlights">
              <div class="hl-item">
                <span class="hl-badge badge-red">{{ isWuxia ? '安' : '安' }}</span>
                <span v-if="isWuxia">Spring Security + JWT 无相认证, BCrypt 秘法加密, API 限流护体, 十步一岗</span>
                <span v-else>引入 Spring Security + JWT 实现无状态认证, 密码采用 BCrypt 加密存储, 接入 API 限流(10req/s)防止接口滥用</span>
              </div>
              <div class="hl-item">
                <span class="hl-badge badge-gold">{{ isWuxia ? '修' : '修' }}</span>
                <span v-if="isWuxia">斩杀购物车扣库存误伤, 收货少件等数处暗疾, 补全异常处理与统一返式</span>
                <span v-else>修复购物车删除误扣库存, 确认收货只扣1件, 加入购物车不检查库存等多项逻辑缺陷, 补充全局异常处理和统一Result返回格式</span>
              </div>
              <div class="hl-item">
                <span class="hl-badge badge-green">{{ isWuxia ? '疾' : '疾' }}</span>
                <span v-if="isWuxia">引 Redis 缓存之术, 商品十刻, 详情三刻, 分类一时, 身法倍增</span>
                <span v-else>接入 Redis 缓存(商品列表10min / 商品详情30min / 分类1h), 数据库使用连接池优化</span>
              </div>
            </div>

            <div class="tech-row">
              <span>Spring Boot</span>
              <span>Vue 3</span>
              <span>Redis</span>
              <span>MySQL</span>
              <span>Docker</span>
              <span>Nginx</span>
              <span>JWT</span>
              <span>Swagger</span>
            </div>
          </div>
        </div>

        <!-- 项目二 -->
        <div class="project-card">
          <div class="project-seal">{{ isWuxia ? '贰' : '02' }}</div>
          <div class="project-body">
            <div class="project-header">
              <h3>雾蓝记账</h3>
              <span class="project-subtitle-text">微信小程序 · 2025</span>
            </div>
            <p class="project-desc" v-if="isWuxia">
              借微信云开发之势, 锻此记账小筑. 多账本分治, 收支明录, 预算警戒, 数图并呈, 借 Claude Code 之力速成.
            </p>
            <p class="project-desc" v-else>
              功能完整的个人财务管理微信小程序, 采用微信云开发技术栈, 实现了多账本管理, 收支记录, 预算控制, 数据统计等核心功能. 前后端一体化的云开发模式, 使用 Claude Code 实现快速开发.
            </p>

            <div class="highlights">
              <div class="hl-item">
                <span class="hl-badge badge-gold">{{ isWuxia ? '治' : '治' }}</span>
                <span v-if="isWuxia">多账本分庭而治, 各掌收支预算, 数据井河不犯</span>
                <span v-else>支持创建, 切换, 重命名, 删除多个账本, 每个账本独立管理收支和预算, 数据隔离</span>
              </div>
              <div class="hl-item">
                <span class="hl-badge badge-red">{{ isWuxia ? '警' : '警' }}</span>
                <span v-if="isWuxia">月预环图直观展, 余支总额实时算, 阈值触发警报传</span>
                <span v-else>月度预算设置与健康环形图可视化, 实时计算剩余/已支出/总额, 支持自定义提醒阈值</span>
              </div>
              <div class="hl-item">
                <span class="hl-badge badge-green">{{ isWuxia ? '观' : '观' }}</span>
                <span v-if="isWuxia">月汇饼图分占比, 年趋柱图相对比, Canvas 自绘天机</span>
                <span v-else>月度收支汇总, 分类支出/收入占比饼图, 年度月度趋势柱状图对比, Canvas 自定义图表绘制</span>
              </div>
            </div>

            <div class="tech-row">
              <span>微信小程序</span>
              <span>微信云开发</span>
              <span>Canvas</span>
              <span>JavaScript</span>
              <span>Claude Code</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'Projects',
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

.projects-grid {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.project-card {
  display: flex;
  gap: 28px;
  background: var(--white);
  border: var(--border-style);
  padding: 36px 32px;
  transition: all 0.4s;
  border-radius: var(--radius);
}

.project-card:hover {
  border-color: var(--cinnabar);
  box-shadow: var(--shadow-lg);
  transform: translateX(4px);
}

.project-seal {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border: 2px solid var(--cinnabar);
  color: var(--cinnabar);
  font-family: var(--font-display);
  font-size: 24px;
  flex-shrink: 0;
  margin-top: 4px;
  transition: font-family 0.4s ease;
}

.project-body { flex: 1; }

.project-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 14px;
}

.project-header h3 {
  font-family: var(--font-display);
  font-size: 26px;
  font-weight: 400;
  letter-spacing: 4px;
  transition: font-family 0.4s ease;
}

.project-subtitle-text {
  font-size: 13px;
  color: var(--ink-fade);
  letter-spacing: 2px;
}

.project-desc {
  font-size: 15px;
  color: var(--ink-fade);
  line-height: 1.9;
  letter-spacing: 0.5px;
  margin-bottom: 20px;
}

.highlights {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
  padding: 20px;
  background: var(--paper);
  border: 1px solid #e8e0d0;
  border-radius: 8px;
}

.hl-item {
  display: flex;
  gap: 12px;
  font-size: 14px;
  line-height: 1.7;
  color: var(--ink-light);
}

.hl-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  font-family: var(--font-display);
  font-size: 16px;
  flex-shrink: 0;
  border-radius: 50%;
  transition: font-family 0.4s ease;
}

.badge-red {
  background: rgba(192, 64, 64, 0.1);
  color: var(--cinnabar);
  border: 1px solid rgba(192, 64, 64, 0.3);
}

.badge-gold {
  background: rgba(184, 134, 11, 0.1);
  color: var(--gold);
  border: 1px solid rgba(184, 134, 11, 0.3);
}

.badge-green {
  background: rgba(91, 140, 90, 0.1);
  color: var(--jade);
  border: 1px solid rgba(91, 140, 90, 0.3);
}

.tech-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tech-row span {
  display: inline-block;
  padding: 4px 12px;
  font-size: 12px;
  color: var(--ink-fade);
  border: 1px solid #e0d8c8;
  letter-spacing: 1px;
  border-radius: 12px;
}

@media (max-width: 900px) {
  .project-card { flex-direction: column; }
}
</style>
