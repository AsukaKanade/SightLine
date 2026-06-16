把传统的“打开翻译网站 -> 粘贴内容 -> 切回原界面”的流程，压缩成一条更适合桌面场景的交互链：

`快捷键唤起 -> 框选屏幕 -> 翻译结果落地`

和常见的轻量翻译工具相比，这个版本更强调两个点：

- 截图优先，而不是浏览器页面优先
- 常驻后台与全局快捷键，而不是一次性使用

## Showcase 版本特点

- 展示型主窗口 UI，适合仓库封面、演示录屏和打包展示
- 支持截图翻译、文本翻译、OCR 复制三条常用路径
- 支持系统托盘常驻与快捷键唤起
- 支持切换 Bing / LLM 文本翻译引擎
- 适合继续包装为你自己的桌面工具品牌

## 适合什么场景

Sightline 更适合以下展示或衍生用途：

- 作为作品集里的桌面工具项目
- 作为截图翻译产品原型
- 作为 Tauri + Rust + 原生前端的参考实现
- 作为后续接入正式 OCR / 翻译服务的壳项目

## 当前交互流程

### 1. 截图翻译

- 通过全局快捷键启动截图模式
- 框选屏幕任意区域
- 将选区内容送入 OCR / 图片翻译链路
- 将结果以覆盖层或主窗口结果形式展示

### 2. 文本翻译

- 在主窗口输入或粘贴文本
- 直接在右侧结果区查看翻译结果
- 可切换不同文本翻译引擎

### 3. OCR 复制

- 通过独立快捷键进入框选模式
- 识别文字后直接复制到剪贴板

## 技术结构

### Desktop shell

- `Tauri 2`
- `Rust`
- `tauri-plugin-global-shortcut`
- `tauri-plugin-autostart`
- `tauri-plugin-single-instance`

### Native capture layer

- `screenshots` 负责屏幕捕获
- `winit + softbuffer` 负责原生框选窗口
- macOS 额外处理窗口层级、Dock 可见性与多工作区行为

### Frontend layer

- 原生 `HTML / CSS / JavaScript`
- 无 React / Vue 依赖
- 主窗口、覆盖层、截图窗口分别独立组织

### Translation layer

- 图片翻译：第三方 OCR 图片翻译接口
- 文本翻译：Bing / LLM 双引擎

## 目录概览

```text
src-tauri/
├─ src/
│  ├─ main.rs
│  ├─ commands.rs
│  ├─ capture.rs
│  ├─ capture_window.rs
│  ├─ api.rs
│  ├─ bing_translate.rs
│  ├─ llm_translate.rs
│  ├─ config.rs
│  ├─ models.rs
│  └─ app_state.rs
├─ Cargo.toml
└─ tauri.conf.json

ui/
├─ index.html
├─ overlay.html
├─ capture.html
├─ app.js
├─ capture.js
└─ styles.css
```

## 本地运行

需要准备：

- Rust toolchain
- Tauri CLI
- 对应平台的 Tauri 依赖环境

安装 CLI：

```bash
cargo install tauri-cli --version "^2"
```

开发模式启动：

```bash
cargo tauri dev
```

构建安装包：

```bash
cargo tauri build
```


## License

MIT
