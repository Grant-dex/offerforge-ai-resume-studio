# OfferForge AI Resume Studio

[![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite 6](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages%20%26%20D1-F38020?logo=cloudflare&logoColor=white)](https://pages.cloudflare.com/)
[![DeepSeek API](https://img.shields.io/badge/AI-DeepSeek%20API-4D6BFE)](https://www.deepseek.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **AI 驱动的在线简历工作台** — 支持多模板 A4 实时分页预览、5 维度 AI 评分与精准改写、JD 匹配度分析、PDF/Word 一键导出与 Cloudflare 边缘部署。
>
> **An AI-powered online resume builder & optimization studio** built with **React 18 + TypeScript + Vite + Tailwind CSS + Cloudflare Pages Functions & D1**, featuring multi-template live A4 pagination preview, 5-dimension AI scoring, JD match analysis, diff-based inline revision with undo, and one-click PDF/Word export.

**Live Demo：** https://offerforge-ai-resume-studio.pages.dev

---

## 产品预览 (Product Preview)

| 暖纸衬线模板 (Editorial) | 墨绿商务模板 (Deep Business) |
| :---: | :---: |
| ![Editorial Template](design/app-shots/1-editorial.png) | ![Deep Business Template](design/app-shots/3-deep.png) |

**多模板与版式一键切换（切换保留全部内容）**

![Template Picker](design/app-shots/4-template-picker.png)

---

## 系统架构 (Architecture)

```mermaid
flowchart LR
    User["Browser / Mobile"] <--> SPA["React 18 + TypeScript + Zustand\n(Live A4 Preview · PDF/Word Export)"]
    SPA <-->|HTTPS / JWT| Edge["Cloudflare Pages Functions\n(functions/api/)"]
    Edge --> Auth["Auth & Quota Gate\n(PBKDF2 + JOSE JWT · AI Trial Quota)"]
    Edge --> AI["AI Proxy Layer\n(functions/api/ai/)"]
    AI --> DeepSeek["DeepSeek API\n(Server-side Secret Key)"]
    Edge --> D1[("Cloudflare D1\nSQLite Edge DB")]
    Admin["Admin Console\n(/admin/)"] <--> Edge
```

---

## 核心特性 (Key Features)

- **AI 简历诊断与 JD 匹配**：基于后端安全代理调用 DeepSeek API（API Key 不暴露到前端），提供 5 维度打分、逐条精准替换建议（支持确认与撤销）以及目标 JD 匹配度分析；支持按 IP / 全站原子配额控制的匿名公开 AI 试用。
- **所见即所得 A4 分页预览**：内置暖纸衬线、冷灰网格、墨绿商务 3 套排版模板与经典/项目优先/教育优先 3 种结构，支持 75% / 100% / 125% 与适应宽度缩放，预览与导出共用 10mm 页边距和行级分页规则。
- **多格式导出与隐私分享**：按需加载 `html2canvas + jsPDF`（A4 PDF）与 `docx`（可编辑 Word），支持本地 JSON 草稿备份导入，以及可选择隐藏联系方式与头像的只读分享链接。
- **全栈边缘认证与管理后台**：基于 Cloudflare Pages Functions + D1 实现邮箱验证码登录、PBKDF2 (100,000 rounds) + JOSE JWT 鉴权、PRO 会员门禁以及后台统计与审计日志。

---

## 技术栈 (Tech Stack)

| 层级 | 技术选型 |
| :--- | :--- |
| **前端 Frontend** | React 18, TypeScript 5.7, Vite 6, Tailwind CSS 3, Zustand, React Router, html2canvas + jsPDF, docx |
| **后端与边缘计算 Backend** | Cloudflare Pages Functions, Cloudflare D1 (SQLite), JOSE JWT, PBKDF2-SHA256, Resend (可选) |
| **AI 集成 AI Layer** | DeepSeek API (Anthropic-compatible proxy), 模型分级路由 (`DEEPSEEK_MODEL_FLASH` / `DEEPSEEK_MODEL_PRO`) |
| **测试 Testing** | Node.js 原生测试 (`npm test`)，覆盖 AI 建议定位、防覆盖、撤销保护、鉴权门禁、存储兼容与 PDF 分页边界 |

---

## 项目结构 (Project Structure)

```text
offerforge-ai-resume-studio/
├── index.html                    # HTML 入口 + CSP 安全策略
├── src/
│   ├── pages/                    # 简历分步编辑页、预览导出页与分享页
│   ├── components/               # LivePreview、AIAnalysisPanel、Sidebar、TopBar 等
│   ├── store/resumeStore.ts      # Zustand 状态与 localStorage 多草稿持久化
│   ├── utils/                    # ai.ts、auth.ts、proGate.ts、pdf.ts、exportWord.ts
│   └── types/resume.ts           # TypeScript 类型定义
├── functions/api/                # Cloudflare Pages Functions（登录 / AI 代理 / 管理后台）
├── cloudflare/                   # D1 建表语句与迁移脚本
├── design/app-shots/             # 产品界面与模板预览截图
├── tests/                        # 自动化单元与回归测试套件
├── vite.config.ts
└── wrangler.toml
```

---

## 本地运行与测试 (Local Development & Testing)

需要 **Node.js 22.6+**。

```bash
# 1. 安装依赖
npm install

# 2. 配置本地 AI 代理密钥（服务端变量，勿加 VITE_ 前缀）
cp .env.example .env.local
# 在 .env.local 中填入 AI_API_KEY

# 3. 启动本地开发服务器
npm run dev
# 访问 http://127.0.0.1:5173/
```

构建与运行自动化测试：

```bash
npm run build
npm test
```

---

## Cloudflare 部署指南 (Deployment)

```bash
# 1. 安装并登录 Wrangler CLI
npm install -g wrangler
wrangler login

# 2. 创建并初始化 D1 数据库（将 database_id 填入 wrangler.toml）
wrangler d1 create offerforge-db
wrangler d1 execute offerforge-db --remote --file cloudflare/schema.sql
npx wrangler d1 execute offerforge-db --remote --file cloudflare/migrations/20261031_ai_trial.sql

# 3. 配置服务端 Secrets
wrangler pages secret put JWT_SECRET
wrangler pages secret put AI_API_KEY
wrangler pages secret put ADMIN_PASSWORD
wrangler pages secret put PRO_EMAILS        # 可选：自动开通 PRO 的邮箱，逗号分隔
wrangler pages secret put RESEND_API_KEY    # 可选：邮件验证码服务

# 4. 构建并发布到生产环境（production 分支）
npm run deploy
```

---

## License

MIT License. See [LICENSE](LICENSE) for details.
