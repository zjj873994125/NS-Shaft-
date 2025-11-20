# 真男人就下100层 - H5 Demo

一个基于 Vue 3 + Canvas 开发的平台跳跃小游戏，目标是通过控制角色在平台上移动，成功下到第 100 层。

## 🎮 游戏介绍

这是一个经典的"下100层"游戏，玩家需要控制角色在随机生成的平台上移动，通过重力下落，尽可能多地通过层数。游戏难度会随着层数增加而逐渐提升。

### 游戏目标
- 成功下到第 **100 层** 即可通关
- 如果角色掉出屏幕底部，游戏结束
- 挑战自己的最高纪录！

## 🚀 快速开始

### 环境要求
- Node.js >= 16.0.0
- pnpm / npm / yarn

### 安装依赖

```bash
# 使用 pnpm（推荐）
pnpm install

# 或使用 npm
npm install

# 或使用 yarn
yarn install
```

### 开发运行

```bash
pnpm dev
```

项目将在 `http://localhost:5173` 启动（具体端口以终端输出为准）

### 构建生产版本

```bash
pnpm build
```

构建产物将输出到 `dist` 目录

### 预览生产版本

```bash
pnpm preview
```

## 🎯 游戏操作

### 键盘控制
- **←** 或 **A**：向左移动
- **→** 或 **D**：向右移动

### 游戏功能
- **开始**：开始新游戏
- **暂停/继续**：暂停或继续游戏
- **重置**：重置游戏状态

## 📁 项目结构

```
NS-Shaft/
├── src/
│   ├── main.ts              # 应用入口
│   ├── App.vue              # 根组件
│   ├── components/
│   │   └── Game.vue         # 核心游戏组件（Canvas + 游戏逻辑）
│   └── styles/
│       └── global.css       # 全局样式
├── index.html               # HTML 入口
├── vite.config.ts          # Vite 配置
├── tsconfig.json           # TypeScript 配置
├── package.json            # 项目依赖
└── README.md              # 项目说明
```

## 🛠️ 技术栈

- **Vue 3** - 渐进式 JavaScript 框架
- **TypeScript** - 类型安全的 JavaScript 超集
- **Vite** - 下一代前端构建工具
- **Element Plus** - 基于 Vue 3 的组件库
- **Canvas API** - 2D 图形渲染

## 🎨 游戏特性

- ✅ 流畅的物理引擎（重力、碰撞检测）
- ✅ 随机生成的平台
- ✅ 难度递增机制
- ✅ 实时层数统计
- ✅ 最高纪录保存
- ✅ 游戏暂停/继续功能
- ✅ 通关提示和失败提示

## 🎮 游戏机制

1. **重力系统**：角色会受到重力影响持续下落
2. **平台碰撞**：站在平台上可以阻止下落
3. **滚动机制**：平台会向上滚动，模拟"下楼"效果
4. **难度递增**：随着层数增加，滚动速度会逐渐加快
5. **平台生成**：当平台移出屏幕顶部时，会在底部生成新平台

## 📝 开发说明

### 核心文件说明

- `src/components/Game.vue`：包含所有游戏逻辑
  - 玩家控制
  - 平台生成和管理
  - 碰撞检测
  - 游戏循环（update + render）
  - 游戏状态管理

### 自定义配置

可以在 `Game.vue` 中调整以下参数：

```typescript
const canvasWidth = 400      // 画布宽度
const canvasHeight = 600     // 画布高度
const gravity = 0.15         // 重力加速度
const moveSpeed = 3          // 左右移动速度
const scrollSpeedBase = 1.5   // 基础滚动速度
```

## 📄 许可证

本项目仅供学习交流使用。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**祝游戏愉快！** 🎉
