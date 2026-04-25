# Joan's Academic Hub — Frontend Reproduction Prompt

> **Version**: 2.0.0
> **Purpose**: 复现 Joan's Academic Hub 完整前端 + 自动部署到 EdgeOne Pages
> **Input**: 本 Prompt 文件
> **Output**: 一个可运行的 React 19 学术管理网站，已部署到 EdgeOne Pages

---

## 第一部分：项目规格

### 技术栈（严格遵循）

| 层级 | 技术 | 版本 |
|------|------|------|
| 框架 | React | ^19.2.5 |
| 语言 | TypeScript | ~6.0.2 |
| 构建工具 | Vite | ^8.0.10 |
| 路由 | react-router-dom (HashRouter) | ^7.0.0 |
| 样式 | Tailwind CSS | ^3.4.19 |
| UI 组件 | Radix UI + CVA (shadcn/ui 风格) | — |
| 动画 | Framer Motion | ^12.0.0 |
| 图标 | Lucide React | ^0.460.0 |
| 图表 | Recharts | ^2.12.0 |
| Toast | Sonner | ^1.7.0 |
| 字体 | @fontsource-variable/inter, @fontsource/playfair-display | ^5.0.0 |

### 设计系统

- **主色**: 深蓝灰 `#3d5a80` (hsl(213, 29%, 39%))
- **强调色**: 暖金 `#C9A04D` (hsl(42, 48%, 52%))
- **背景**: 象牙白 `#FAFAF8`
- **深色背景**: `#0f172a`
- **深色卡片**: `#1e293b`
- **字体**: Inter (正文) + Playfair Display (标题装饰)
- **圆角**: 4-8px (subtle, 不尖锐)
- **动画**: 300-500ms ease-out
- **深色模式**: Tailwind `class` 策略 + CSS 变量

### 认证系统

- 固定管理员: 用户名 `admin`, 密码 `123456`
- localStorage 持久化 (keys: `joan_auth_token`, `joan_academic_user`)
- `useEffect` 驱动登录后重定向（零竞态条件）
- Mock 模式: `IS_MOCK = import.meta.env.VITE_MOCK_MODE !== 'false'`

### 8 个页面

1. **LoginPage** — 登录表单 + Joan 主题装饰
2. **DashboardPage** — 统计卡片(4个) + 阅读热力图(Recharts Calendar) + 活动时间线 + Joan 语录
3. **LibraryPage** — 搜索框 + 筛选器(类别/年份/状态) + 排序 + 论文卡片网格
4. **PaperDetailPage** — 论文完整信息 + 标签 + 引用导出(BibTeX/IEEE/GB-T 7714-2015) + Joan 批注
5. **ResearchPage** — 项目列表 + 目标跟踪 + 进度条 + 关联论文
6. **SettingsPage** — 主题切换 + 引用格式偏好 + 个人信息
7. **AdminPage** — 用户管理 + 数据统计
8. **ImportExportPage** — 批量导入 + JSON/CSV 导出

### 布局结构

- **AppLayout**: 左侧边栏 (Logo + 导航 + 用户信息) + 顶栏 (搜索 + 主题切换) + 内容区
- **导航项**: 仪表盘、文献库、研究项目、设置、管理、导入导出
- **响应式**: 移动端边栏收起为汉堡菜单

### Mock 数据

内置 30+ 篇真实 GNN/HGNN/金融欺诈检测论文，包含：
- 论文标题、作者、年份、期刊/会议
- 摘要、关键词、类别(GNN/HGNN/欺诈检测/图表示学习)
- DOI、引用数
- Joan 的学术批注

### 关键实现细节

1. **ApiClient** (`src/lib/api.ts`): Mock/Real 双模式，`handleMockRequest()` 处理所有本地请求
2. **引用格式** (`src/lib/citationFormats.ts`): BibTeX、IEEE、GB/T 7714-2015 三种格式生成
3. **路由**: HashRouter（`/#/dashboard`, `/#/library` 等），无需服务端 URL 重写
4. **Toast**: Sonner 组件，消息风格为 Joan 主题（"欢迎回来，学者。"）
5. **页面切换**: Framer Motion `AnimatePresence` + `motion.div` fade-in/slide-in

### Vite 配置要点

```typescript
export default defineConfig({
  plugins: [react()],
  resolve: { alias: { '@': path.resolve(__dirname, './src') } },
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('react') || id.includes('react-dom')) return 'react-vendor'
          if (id.includes('framer-motion')) return 'animation'
          if (id.includes('recharts')) return 'charts'
          if (id.includes('lucide-react') || id.includes('@radix-ui')) return 'ui'
        },
        chunkFileNames: 'assets/js/[name]-[hash].js',
        entryFileNames: 'assets/js/[name]-[hash].js',
        assetFileNames: (info) => {
          if (info.name?.endsWith('.css')) return 'assets/css/[name]-[hash][extname]'
          if (/\.(woff2?|ttf|otf)$/.test(info.name || '')) return 'assets/fonts/[name]-[hash][extname]'
          return 'assets/[name]-[hash][extname]'
        }
      }
    },
    chunkSizeWarningLimit: 600
  }
})
```

### Tailwind 配置要点

```javascript
module.exports = {
  darkMode: 'class',
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: { DEFAULT: 'hsl(213, 29%, 39%)', foreground: 'hsl(0, 0%, 98%)' },
        gold: { DEFAULT: 'hsl(42, 48%, 52%)' },
        ivory: '#FAFAF8',
        'slate-deep': '#1e293b'
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        serif: ['Playfair Display', 'Georgia', 'serif'],
      }
    }
  }
}
```

---

## 第二部分：自动部署到 EdgeOne Pages

### 前置条件检查

在生成项目后，执行以下步骤部署到 EdgeOne Pages：

#### 步骤 1: 构建

```bash
npm install
npm run build
```

#### 步骤 2: 安装 EdgeOne CLI（如未安装）

```bash
npm install -g edgeone
```

#### 步骤 3: 登录 EdgeOne

```bash
edgeone login
```

#### 步骤 4: 部署

```bash
npx edgeone pages deploy -n academic-hub
```

### EdgeOne Pages 控制台导入方式

如果用户希望直接从 GitHub 导入：

1. 登录 [EdgeOne 控制台](https://console.cloud.tencent.com/edgeone/pages)
2. 点击「导入项目」
3. 选择「GitHub 仓库」
4. 仓库地址：`https://github.com/zixilee666-svg/academic-hub`
5. 构建命令：`npm run build`
6. 输出目录：`dist`
7. 点击「部署」

### 注意事项

- Mock 模式为默认模式（`VITE_MOCK_MODE` 未设置时），无需后端即可运行
- HashRouter 路由，无需配置服务端重写规则
- 构建产物输出到 `dist/` 目录，包含 HTML/CSS/JS/字体
- `node_modules/`、`dist/`、`.edgeone/`、`.env` 不应提交到 Git

---

## 第三部分：Prompt 使用说明

### 在 WorkBuddy 中使用

1. 打开 WorkBuddy 对话
2. 将本 PROMPT.md 的全部内容发送给 AI 助手
3. AI 助手将根据规格自动生成完整项目
4. 生成完成后，按第二部分步骤部署到 EdgeOne Pages

### 在其他 AI 编程助手使用

1. 打开 Cursor / GitHub Copilot Chat / Claude 等
2. 新建项目目录
3. 粘贴本 PROMPT.md 内容
4. AI 将生成完整项目代码
5. 运行 `npm install && npm run dev` 预览
6. 运行 `npm run build && npx edgeone pages deploy -n academic-hub` 部署

### 预期输出

- 62+ 个源代码文件
- 16349+ 行代码
- 8 个完整页面
- 30+ 篇内置论文数据
- Mock 模式可直接运行
- 一键部署到 EdgeOne Pages

---

*May the light of knowledge guide your path.* ⚖️
