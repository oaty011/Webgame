# Tesla Web Game Frontend

一个面向 Tesla 车机浏览器的 WebGame 前端骨架项目，使用 `React + TypeScript + Vite` 搭建，当前阶段只包含前端框架、暗色主题、触控友好的页面结构和本地 mock 数据，不接入真实模拟器内核。

## 特性

- Tesla 横屏优先的布局，默认按 16:9 大屏触控交互设计
- 页面齐全：首页、游戏详情页、游戏运行页、设置页、手柄测试页
- 轻量依赖：仅保留 React、React DOM 与 React Router
- 内置暗色/亮色主题切换，默认适合车内环境
- 本地 mock 数据驱动，方便快速演示和后续替换真实接口
- 预留 `emulatorBridge` 接口层，便于接入 EmulatorJS / libretro wasm

## 启动方式

```bash
npm install
npm run dev
```

默认开发地址由 Vite 提供，通常是 [http://localhost:5173](http://localhost:5173)。

## EmulatorJS 本地样板

本项目当前已经接入一条最小可行的 `EmulatorJS iframe + arcade/fbneo` 运行路线，但只先用于本地样板验证。

当前只支持：

- `KOF 98`
- `Street Fighter III: 3rd Strike`
- `Red Earth`

### ROM 放置目录

请把本地 ROM 文件放到：

```text
public/roms/kof98.zip
public/emulator/neogeo.zip
```

运行页会在进入时检查这个文件是否存在：

- 存在：先进入 `ready`，随后自动挂载 EmulatorJS iframe 并尝试启动
- 不存在：不会崩溃，页面会显示“缺少本地 ROM 文件”

## CPS3 测试条目

当前 CPS3 测试条目使用：

```text
/roms/sfiii3.zip
```

对应项目目录：

```text
public/roms/sfiii3.zip
```

这个条目不依赖 `neogeo` BIOS。

如果启动失败，优先检查：

- 当前 `sfiii3.zip` 是否为 FBNeo 可识别的 `sfiii3` romset
- 资源组织是否符合 FBNeo 对 CPS3 romset 的期望

## Red Earth 测试条目

当前 Red Earth 使用：

```text
/roms/redearth.zip
```

对应项目目录：

```text
public/roms/redearth.zip
```

它复用当前已经打通的 `CPS3 / FBNeo / EmulatorJS iframe` 链路。

### 接入说明

- 运行页通过 [`src/services/emulatorBridge.ts`](/Users/wuge/Desktop/CodeX/Teslawebgame/src/services/emulatorBridge.ts) 统一管理 emulator session
- 真实运行壳通过 [`public/emulator/arcade-shell.html`](/Users/wuge/Desktop/CodeX/Teslawebgame/public/emulator/arcade-shell.html) 挂载 EmulatorJS iframe
- 当前只做最小本地链路，不包含上传、云端存储、账号或存档系统

## 项目结构

```text
src/
  components/     可复用 UI 组件
  hooks/          主题、手柄状态等自定义 hooks
  pages/          页面级路由组件
  services/       mock 数据、设置存储、模拟器桥接层
  types/          TypeScript 类型定义
  utils/          路由与通用工具
  App.tsx         路由入口
  main.tsx        应用挂载入口
  index.css       全局样式与主题变量
```

## 当前页面说明

- `/`：首页 / 游戏列表页
- `/games/:gameId`：游戏详情页
- `/play/:gameId`：游戏运行页，预留 emulator canvas 区域
- `/settings`：设置页
- `/gamepad`：手柄测试页

## 后续扩展点

### 1. 接入真实模拟器内核

建议优先从 [`src/services/emulatorBridge.ts`](/Users/wuge/Desktop/CodeX/Teslawebgame/src/services/emulatorBridge.ts) 开始：

- 保留页面层对 `create session / mount canvas / destroy session` 的调用方式
- 在 service 内替换 `mock-shell` 为 EmulatorJS 或 libretro wasm 适配器
- 后续可新增 ROM 加载、存档、性能状态、输入映射等能力

### 2. 替换 mock 数据

当前游戏数据来自 [`src/services/gameService.ts`](/Users/wuge/Desktop/CodeX/Teslawebgame/src/services/gameService.ts)。

- 可以先替换为本地 JSON
- 再逐步升级为 API 请求
- 页面层基本不需要调整

### 3. 强化 Tesla 场景适配

- 增加离线缓存和资源预加载
- 处理车机浏览器的输入权限、全屏和媒体策略差异
- 针对不同屏幕缩放比增加 UI density 配置

## 命名与维护约定

- 组件统一使用 PascalCase 命名
- 页面、服务、类型、hook 按职责分层
- 样式集中在全局主题变量和语义 class，方便后续继续迭代
- 保持结构简单，适合继续交给 Codex 增量开发
