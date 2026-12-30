# 移动端架构与迁移原则

## 已确认的桌面版结构

基于桌面版 `wslzwliao/yuedu` 当前 main 分支审阅：

- 前端：React 19、Vite 8、TypeScript 7。
- 本地服务：Node.js + Express 4，服务端入口为 `server.ts`。
- 浏览器数据：IndexedDB（通过 `idb`），包含书籍、章节、资源、插图、章节记忆和键值设置。
- TwinTail：通过独立嵌入运行时加载；宿主存储目前使用 localStorage 适配。
- 业务核心包含 AI endpoint router、provider protocol、reader request adapter、TwinTail adapter、章节记忆、自动选段和图片队列。

桌面版默认服务端口在源码中为 3000。Termux 启动时应显式指定端口，避免依赖桌面脚本。

## 运行形态

### A. Termux（第一阶段验证目标）

先保持 Node.js + Express + Vite 架构。Android 设备直接运行本地服务，浏览器访问回环地址。

优点：
- 最大程度复用当前服务端代理、安全校验和生图队列。
- 不需要电脑或远程自建服务器。
- 可以先验证 Android 文件、存储、网络和后台运行限制。

边界：
- Termux 需要用户安装 Termux 并执行初始化命令。
- Android 可能限制后台进程；首版不承诺锁屏后持续执行长任务。
- 浏览器 IndexedDB 属于浏览器站点数据，清理浏览器数据会造成风险，需提供备份/导出方案。

### B. PWA / 浏览器安装

在移动网页布局和本地服务稳定后，补齐 manifest、service worker、图标和安装体验。PWA 不等于独立 APK，且本地 API 服务仍需运行。

### C. 独立 APK（后续阶段）

APK 不能简单把现有网页放进 WebView 就视为完成。现有功能依赖 Express 本地代理、文件系统、ZIP 处理、请求超时/重定向策略等 Node 服务端能力。必须明确处理本地服务运行时、WebView 到本机服务的通信、Android 文件选择器、存储权限、进程生命周期和升级。

优先评估 Capacitor WebView + Android 原生服务桥接。是否采用嵌入式 Node runtime，须通过 Android ABI、运行时维护状态、许可和真机兼容性验证后决定；不把未经验证的嵌入 Node 方案写成既定事实。

## 迁移规则

1. 桌面版 `yuedu` 是业务逻辑的上游参考，不在本仓库反向修改桌面版。
2. 不主动删减功能，不擅自改变默认值、策略、提示词或请求协议。
3. 先迁移/适配接口边界，再做移动 UI；保持服务商请求语义一致。
4. 本地数据迁移必须兼容旧数据结构，不能清空用户数据库来换取适配。
5. TwinTail 保留原版逻辑与开关语义；宿主能力差异通过 adapter 处理。
6. 每项迁移都加静态检查和回归测试；CI 通过不等于 Android 真机测试通过。
7. 任何需要真实 API key 或付费服务的测试，都标记为真实联调，不用模拟结果冒充。

## 首阶段验收

- Termux 当前稳定版 Node.js 可安装项目依赖。
- 服务可以绑定 127.0.0.1 并从 Android 浏览器访问。
- 前端构建与服务端生产启动成功。
- 浏览器 IndexedDB 可创建/读取测试数据，刷新后数据仍在。
- 上传 TXT/EPUB 的路径在 Android 浏览器可用。
- 服务停止/重启后，书籍、章节、设置和插图数据不丢失。
- 记录 Android 版本、设备型号、Termux/Node 版本和测试结果。

