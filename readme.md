# 个人介绍网站 — AI 工具使用说明

## 候选人：陈俊男

---

## 1. 使用了哪些 AI 工具

- **Cowork (Claude)**：主要 AI 编程助手，完成了从需求分析、项目初始化、代码生成到部署指导的全部工作。
- **待补充**：如果在部署过程中还使用了其他 AI 工具（如 ChatGPT、GitHub Copilot 等），请在此补充。

---

## 2. AI 帮助完成了哪些工作

| 工作项 | 说明 |
|--------|------|
| 需求拆解 | AI 在开始前通过多轮选项提问，帮我快速确定了技术栈（Vue）、部署方式（GitHub Pages）、设计风格（经典多区块）等关键决策，避免方向性返工。 |
| 项目搭建 | AI 生成了完整的 Vite + Vue 3 项目结构，包括 package.json、vite.config.js、index.html、main.js 等初始化文件。 |
| 全局样式设计 | AI 设计了 CSS 变量体系（颜色、间距、圆角、阴影），定义了响应式断点和全局排版规则。 |
| 页面开发 | AI 将整个单页应用写在 App.vue 中，包含 7 个模块：顶部导航栏（含滚动毛玻璃效果）、Hero 区域（渐变标题 + 标签 + 装饰背景）、关于我（三列卡片——后端/前端/AI协作）、技术能力（四格标签云）、项目经历（高亮亮点卡片）、实习经历（列表 + 成果数据）、联系方式（四列卡片）+ 页脚。 |
| 个人信息填充 | 上传 PDF 简历后，AI 自动提取并替换了网站中的姓名（陈俊男）、技能栈、项目经历（服装网店 + 雾蓝记账）、实习经历（光鉴科技）、联系方式等全部内容。 |
| 交互效果 | AI 实现了：导航栏滚动变色 + 毛玻璃效果、卡片 hover 上浮 + 阴影、技能标签 hover 变色、平滑滚动锚点跳转。 |
| 配色与排版 | AI 选择了蓝色系主色调（#2563eb），浅灰背景（#f8fafc），白底卡片，整体风格干净现代。 |
| 部署指导 | AI 提供了完整的 GitHub Pages 部署步骤（见下方）。 |
| 本文档 | AI 帮助起草了这份说明文档的结构和内容。 |

---

## 3. 自己手动修改了哪些内容

在 AI 生成代码后，我做了以下手动修改：

- [x] 将 PDF 简历上传，让 AI 替换示例信息为真实信息
- [ ] 用自己的 GitHub 账号创建仓库并推送代码
- [ ] 配置 GitHub Pages 并验证线上链接可访问
- [ ] 替换联系方式中的 GitHub 地址和个人博客链接
- [ ] 检查页面在 Chrome/Firefox 下的最终显示效果
- [ ] 可能需要微调配色、字体大小等细节

---

## 4. 遇到的问题，以及如何通过 AI 解决

| 问题 | 解决方案 |
|------|----------|
| **初始方向不明确**：面对"搭建个人网站"这样宽泛的需求，不知道从何下手。 | AI 通过结构化的选项提问（技术栈、部署方式、设计风格、信息策略），帮我快速锁定了具体方案，缩小了决策范围。 |
| **需要自行构思整体布局**：不确定页面应该包含哪些区块、每个区块放什么内容。 | AI 根据"经典多区块"的设计偏好，自动设计了完整的 7 模块信息架构。后续又按需求改为 Vue Router 分页式结构（6 个独立路由页面）。 |
| **设计风格太普通**：初始版本偏向现代简约风，缺乏个性。 | AI 完整重构为武侠水墨风格——墨色+朱砂+宣纸配色，马善政毛笔字体，印章元素，右-左横向翻页过渡动画，文言文化文案，技能进度条，整站气质焕然一新。 |
| **PDF 简历无法直接读取**：VM 环境暂时不可用导致无法用 Python 解析 PDF。 | 改为直接粘贴简历文字内容，AI 手动提取关键信息并填入网页模板。 |
| **Vue 项目初始化繁琐**：手动创建 Vue + Vite 项目需要记住很多配置细节。 | AI 直接生成了所有初始化文件，只需要本地运行 `npm install && npm run dev` 即可。 |
| **页面信息量较大、数据不易维护**：多个项目经历和实习成果需要结构化展示。 | AI 设计了高亮卡片和成果数据卡片的组合布局，让技术细节和量化成果一目了然。 |

---

## 5. 最终网站链接

- **GitHub 仓库**：https://github.com/[你的用户名]/personal-site
- **线上访问地址**：https://[你的用户名].github.io/personal-site/

（部署完成后请将上面的占位链接替换为实际可访问的 URL）

---

## 部署步骤

以下为 GitHub Pages 部署的具体操作步骤（本地操作，需要你的 GitHub 账号）：

```bash
# 1. 进入项目目录，安装依赖
cd personal-site
npm install

# 2. 本地预览（可选）
npm run dev
# 浏览器打开 http://localhost:5173/personal-site/

# 3. 构建
npm run build

# 4. 初始化 Git 并推送
git init
git add .
git commit -m "feat: personal site with Vue 3 + Vite"
git branch -M main
git remote add origin https://github.com/[你的用户名]/personal-site.git
git push -u origin main

# 5. 在 GitHub 仓库 Settings > Pages 中：
#    - Source 选择 "Deploy from a branch"
#    - Branch 选择 "gh-pages" 或 "main" + "/docs" 或 "main" + "/ (root)"
#      推荐：将 build 后的 dist 目录部署到 gh-pages 分支
```

**推荐方式**（npm gh-pages）：
```bash
npm install gh-pages --save-dev
```

然后在 package.json 中添加：
```json
"scripts": {
  "deploy": "gh-pages -d dist"
}
```

```bash
npm run build
npm run deploy
```

---

## 项目结构

```
personal-site/
├── index.html
├── package.json
├── vite.config.js
├── readme.md          ← 本文档
├── public/
│   └── vite.svg
└── src/
    ├── main.js
    ├── style.css
    ├── App.vue
    ├── router/
    │   └── index.js
    └── views/
        ├── Home.vue
        ├── About.vue
        ├── Skills.vue
        ├── Projects.vue
        ├── Experience.vue
        └── Contact.vue
```
