# 个人介绍网站 — AI 工具使用说明

## 候选人：陈俊男

---

## 1. 使用了哪些 AI 工具

- **Cowork (Claude)**：主要 AI 编程助手，全程参与——从需求拆解、项目初始化、武侠风格设计、代码生成、文案撰写到部署指导。

---

## 2. AI 帮助完成了哪些工作

| 工作项 | 说明 |
|--------|------|
| 需求拆解 | 上传面试官题目截图后，AI 自动识别并整理出完整需求。随后通过多轮选项提问，确定了技术栈(Vue 3)、部署方式(GitHub Pages)、设计风格(经典多区块)。 |
| 项目搭建 | AI 生成了完整的 Vite + Vue 3 项目——package.json、vite.config.js、index.html、main.js、router、全局样式等。 |
| 个人信息填充 | 上传 PDF 简历后因解析失败，改为粘贴简历文字，AI 提取了姓名、技能、项目经历、实习经历并填入网站。 |
| 单页改分页 | 初始为单页锚点跳转，后续按需求改为 Vue Router 分页式——6 个独立路由 + 7 个视图组件，页面切换带横向翻页过渡动画。 |
| 武侠风格重构 | 对"风格个性化一点"的反馈，AI 将整个网站重构为武侠水墨主题：墨色/朱砂/宣纸配色，马善政毛笔字体，印章元素，文言文化文案，技能功力进度条。 |
| 双主题切换 | 对"按一下陈字可以切换风格"的需求，AI 实现了点击左上角「陈」印章，在武侠风格与现代风格之间一键切换——CSS 变量体系承载两套完整主题，导航名、页面文案、字体全部联动切换。 |
| Vibe Coding 历程 | 新增「问道」页面，以时间线形式展示从 2025 年豆包入门到 2026 年 Claude 桌面版的完整 AI 使用历程。 |
| 实习经历补充 | 发现漏写正数智慧的实习后，AI 补充了第二段实习卡片，并添加了时间段。 |
| 中文逗号替换 | AI 将全站中文标点(，。、)统一替换为英文逗号句号。 |
| 本文档 | AI 根据对话过程撰写了这份完整的说明文档。 |

---

## 3. 自己手动修改了哪些内容

- 上传 PDF 简历供 AI 提取信息（后因解析失败改为粘贴文字）
- 告知 AI 漏写的实习经历（正数智慧）和具体时间段
- 提出风格调整需求：从现代简约改为武侠风、再增加双主题切换
- 告知 AI 需要补充的 Vibe Coding 使用历程时间线
- 要求将中文标点统一替换为英文
- 部署阶段：用自己的 GitHub 账号创建仓库、推送代码、配置 GitHub Pages

---

## 4. 遇到的问题，以及如何通过 AI 解决

| 问题 | 解决方案 |
|------|----------|
| **初始方向不明确** | AI 通过结构化选项提问，快速锁定技术栈、部署方式、设计风格。 |
| **PDF 简历无法解析** | 改为直接粘贴简历文字，AI 手动提取关键信息。 |
| **单页结构不够清晰** | AI 重构为 Vue Router 分页式，每个模块独立文件。 |
| **设计风格太普通** | AI 将整站重构为武侠水墨风——配色、字体、文案、动画全部武侠化。 |
| **武侠风有时候看着累** | AI 实现了双主题切换机制——点击「陈」印章一键在现代与武侠之间切换，CSS 变量驱动全局变化。 |
| **漏写实习经历和 Vibe Coding 历程** | 对话中补充后 AI 即时更新页面内容和数据结构。 |
| **中文标点不够统一** | AI 批量替换全站中文逗号、句号为英文标点。 |
| **Vue 项目初始化繁琐** | AI 直接生成所有配置文件，本地只需 `npm install && npm run dev`。 |
| **Chrome 扩展/VM 环境不稳定导致无法通过浏览器自动化部署** | 改为提供手动部署命令, 用户在终端执行. |

---

## 5. 最终网站链接

- **GitHub 仓库**：https://github.com/Qiaozhi864/personal-site
- **线上访问地址**：https://Qiaozhi864.github.io/personal-site/

（部署完成后请替换为实际可访问的 URL）

---

## 部署步骤

在 VSCode 终端中依次执行：

```bash
cd personal-site
npm install
npm install gh-pages --save-dev
npm run build
npm run deploy
```

然后在 GitHub 仓库 Settings > Pages 中，Source 选择 "Deploy from a branch"，Branch 选择 `gh-pages`，点 Save。等待一两分钟即可通过 `https://[你的用户名].github.io/personal-site/` 访问。

---

## 项目结构

```
personal-site/
├── index.html
├── package.json
├── vite.config.js
├── readme.md
├── public/
│   └── vite.svg
└── src/
    ├── main.js
    ├── style.css           ← 双主题 CSS 变量 + 全局样式
    ├── App.vue             ← 导航 + 主题切换 + 路由 + 页脚
    ├── router/
    │   └── index.js        ← 7 条路由
    └── views/
        ├── Home.vue        ← 首页 Hero
        ├── About.vue       ← 关于我(生平)
        ├── Skills.vue      ← 技能(武艺)
        ├── Projects.vue    ← 项目(功绩)
        ├── Experience.vue  ← 实习(历练)
        ├── VibeCoding.vue  ← AI 使用历程(问道)
        └── Contact.vue     ← 联系方式(飞鸽)
```
