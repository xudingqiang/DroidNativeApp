# DroidNative 新手入门指南

> 这套文档面向**第一次接触 DroidNative 源码的人**（无论你是 Android 新手还是
> 老手），从"这个项目到底是干嘛的"讲起，一路深入到每一行关键代码。
> 读完这套文档，你将能读懂并上手修改这个项目。

---

## 1. 这个项目到底是什么？

**DroidNative 让 Android 手机直接运行真正的 Linux 桌面程序。**

不是远程桌面、不是模拟器，而是在**未 root、原生 Android** 上，把一个完整的
**Void Linux（glibc）发行版**跑起来：GTK / Qt / SDL / X11 程序原样运行，
带 GPU 加速、声音、输入法、摄像头、麦克风、传感器。

一句话概括它的技术本质：

> DroidNative 把自己**伪装成一个进程沙箱 + 一个 Wayland 显示服务器**，
> 让 Linux 程序以为自己在真机上运行，而实际底层是 Android 的进程模型、
> Surface 和 GLES 渲染。

三个最核心的"魔法"：

| 魔法 | 解决的问题 | 核心技术 |
|---|---|---|
| **无 root 跑 Linux** | Android 不允许应用直接 exec Linux 程序、不允许 chroot / setuid | [PRoot](01-运行原理.md#2-无-root-运行-linux-的魔法proot)（ptrace 用户态加载器） |
| **有自己的屏幕** | Linux 程序要 Wayland/X11 显示，Android 没有 | [自研 Wayland 合成器](01-运行原理.md#3-为什么-droidnative-要自己写一个-wayland-合成器)（C 语言，`app/src/main/cpp`） |
| **GPU 加速** | Linux 侧 Mesa 无法直接用 Android 的 GPU 驱动 | [Turnip / Zink / virgl / llvmpipe](01-运行原理.md#4-gpu-图形栈为什么有四套后端) 四套图形后端 |

---

## 2. 文档地图（建议按顺序读）

| 文档 | 内容 | 适合谁 |
|---|---|---|
| [01-运行原理.md](01-运行原理.md) | **原理篇**：无 root 运行 Linux 的机制、Wayland 合成器、图形栈、GUI 与音频原理 | 所有人，必读 |
| [02-架构总览.md](02-架构总览.md) | **架构篇**：分层架构、进程/线程模型、目录结构、组件依赖 | 必读 |
| [03-源码流程.md](03-源码流程.md) | **流程篇**：环境安装 → 启动 → 启动应用 → 渲染 → 输入 → 桥接 → 关闭，七条完整调用链 | 想真正读懂代码的人 |
| [04-模块源码导读.md](04-模块源码导读.md) | **导读篇**：`env/` `display/` `apps/` `bridge/` `devices/` `cpp/` 逐文件讲解 | 想改代码 / 写新功能的人 |

### 已有的进阶文档（读完入门系列再看）

源码根目录的 `docs/` 下还有一批**深入某一方面**的文档，与入门系列互补：

- [docs/architecture.md](../architecture.md) —— 官方架构文档，覆盖全部高级细节（含诸多"为什么这么做"的踩坑记录）
- [docs/bridge-protocol.md](../bridge-protocol.md) —— 客机（guest）与 App 之间的 JSON 桥接协议
- [docs/device-passthrough.md](../device-passthrough.md) —— 摄像头/麦克风/传感器/定位透传
- [docs/on-screen-buttons.md](../on-screen-buttons.md) —— 屏幕虚拟按键布局
- [docs/per-app-settings.md](../per-app-settings.md) —— 每个应用单独的画面/输入/旋转设置
- [docs/testing.md](../testing.md) —— 测试体系

---

## 3. 建议的学习路径（新手 30 分钟上手）

1. **建立整体直觉**：读完 [01-运行原理.md](01-运行原理.md) 的第 1~3 节，
   知道"PRoot + 自研合成器"这两个词就够了。
2. **跟一条完整链路**：打开 [03-源码流程.md](03-源码流程.md) 的
   **"启动一个 Linux 应用"** 一节，对照代码从头读一遍：
   `OverviewScreen` → `LaunchActivity` → `LinuxApps.launch` → `EnvService.compositor`
   → `WindowActivity`。这是理解整个项目最快的捷径。
3. **看目录地图**：对照 [02-架构总览.md](02-架构总览.md) 的目录表，把
   `app/src/main/kotlin/app/droidnative/` 下的 7 个包和 4 个入口 Activity 认全。
4. **动手实验**：改一行代码（比如改窗口标题），在 `WindowActivity` 里加一行日志，
   重新构建观察行为，再回头看文档印证。

---

## 4. 源码目录速查（对照手册）

```
DroidNativeApp/
├── app/                              # Android 应用（Kotlin + Compose + NDK C）
│   └── src/
│       ├── main/
│       │   ├── kotlin/app/droidnative/
│       │   │   ├── MainActivity.kt        # 主界面：Overview/Install/Buttons/Settings 四个 Tab
│       │   │   ├── LaunchActivity.kt      # Linux 应用的"加载屏 + 启动器"
│       │   │   ├── env/                   # ★ 环境管理层：PRoot 启动、rootfs 安装、会话
│       │   │   ├── display/               # ★ 显示层：Kotlin 侧合成器、窗口、输入
│       │   │   │   └── desktop/           #   桌面模拟模式（无 freeform 的设备）
│       │   │   ├── apps/                  # 应用管理：.desktop 解析、xbps/flatpak/appimage
│       │   │   ├── bridge/                # 与客机守护进程的 JSON socket 桥接
│       │   │   ├── devices/               # 摄像头/麦克风/传感器/定位透传
│       │   │   ├── overlay/               # 屏幕虚拟按键
│       │   │   └── ui/                    # Compose 界面
│       │   ├── cpp/                       # ★ 原生 Wayland 合成器（C99）
│       │   │   ├── compositor/            #   server.c surface.c xdg.c seat.c ... 
│       │   │   ├── protocol/              #   Wayland 协议 XML 定义
│       │   │   └── jni/                   #   JNI 桥（jni_compositor.c）
│       │   ├── assets/guest/              # 客机内运行的 shell 脚本/配置
│       │   └── res/                       # 资源、图标、字符串
│       ├── test/                          # JVM 单元测试
│       └── androidTest/                   # 仪器测试
├── native-host/                          # ★ 编译宿主侧二进制：proot/libffi/libwayland/virgl
│   ├── build.sh                           #   全局一键构建脚本（关键！）
│   └── patches/                           #   各种补丁
├── guest-tools/                          # ★ 客机工具源码：dn-gl dn-xwm dn-appenv dn-appimage
├── docs/                                 # 文档（本目录就在里面）
└── tests/                                # PC 与设备侧测试脚本 + C 测试程序
```

> **[!TIP] 入门先看这三个文件**，它们是理解全局的钥匙：
> 1. [`env/EnvService.kt`](../../app/src/main/kotlin/app/droidnative/env/EnvService.kt) —— 环境服务，一切的总调度
> 2. [`display/Compositor.kt`](../../app/src/main/kotlin/app/droidnative/display/Compositor.kt) —— Kotlin 侧合成器，窗口/输入的入口
> 3. [`cpp/compositor/dnc.h`](../../app/src/main/cpp/compositor/dnc.h) —— C 侧合成器的"头文件 + 说明书"

---

## 5. 术语表（新人必备）

| 术语 | 含义 | 在本项目中的角色 |
|---|---|---|
| **rootfs** | Linux 根文件系统（整个 `/`） | Void Linux 的解压结果，位于 App 私有目录 `files/rootfs` |
| **guest（客机）** | 被模拟运行的 Linux 系统 | 安装在 rootfs 里的系统 |
| **host（宿主）** | Android 侧 | 本 App |
| **PRoot** | 用 ptrace 模拟 root/chroot/mount 的用户态工具 | 让 Linux 程序无 root 运行 |
| **Wayland** | 新一代 Linux 显示协议（客户端/服务器模型） | 项目自研 server 端；Linux 程序是 client |
| **compositor（合成器）** | Wayland 服务器，负责把各窗口合成到屏幕 | `cpp/compositor/` 全部代码 |
| **toplevel** | Wayland 里一个"顶层窗口" | 对应一个 Android `WindowActivity` |
| **wl_surface / buffer** | 一个窗口的内容画布 / 一帧像素 | 客户端提交，C 合成器读取 |
| **dmabuf** | 零拷贝共享内存方式传帧（GPU 常用） | `compositor/dmabuf.c` |
| **shm** | 共享内存方式传帧（CPU 常用） | `compositor/surface.c` |
| **xdg-shell** | 管理顶层窗口的 Wayland 协议（打开/关闭/最大化等） | `compositor/xdg.c` |
| **Xwayland** | 在 Wayland 里跑 X11 程序的兼容层 | 客机里的 X11 应用走这里 |
| **virgl** | GPU 虚拟化：把 GL 命令转发给宿主渲染 | `env/Virgl.kt` + `libvirgl-server.so` |
| **Turnip** | Mesa 的 Adreno GPU Vulkan 驱动 | 高通 GPU 的硬件 Vulkan |
| **Zink** | 用 Vulkan 实现 OpenGL 的驱动 | 在高通上让 GL 走硬件 |
| **dn-xwm** | 客机里的 X11 窗口管理器（配合 Xwayland） | `guest-tools/dn-xwm.c` |
| **dn-notifyd** | 客机守护进程：把通知/媒体/输入法桥接到 App | C 程序，走 `bridge.sock` |
| **box64/box86** | x86 程序在 ARM 上的动态翻译器 | 让 x86 AppImage/Steam 跑起来 |
| **freeform** | Android 的自由窗口模式（可拖动/缩放） | `display/WindowLauncher.kt` 依赖它开窗口 |
| **renderFactor** | 每应用的分辨率缩放（如 50%） | 降低渲染分辨率提升性能 |

---

## 6. 常见问题（新手最关心）

**Q：需要 root 吗？** 不需要。整个项目就是为了"no root, stock Android"（见 README）。

**Q：代码量多大？** Kotlin 约 1.2 万行（核心逻辑），C 合成器约 7000 行，guest 工具若干。

**Q：我想先看最简单的入口？** 从 `MainActivity.kt` 看 UI 骨架，从
`EnvService.kt` 看服务调度，从 `LinuxApps.kt` 的 `launch()` 看应用启动。

**Q：改代码后怎么构建？** 见 [02-架构总览.md](02-架构总览.md#7-构建体系)：
先跑 `native-host/build.sh` 编译原生依赖（有现成 `.cache` 可跳过），
再 `./gradlew assemblePlayDebug` 或 `assembleFdroidDebug`。

**Q：跟 Termux / Waydroid / Anbox 有什么区别？** Termux 只能在终端里跑
命令，没有桌面；Waydroid/Anbox 用容器+内核模块（要 root 或自定义内核）。
DroidNative 是 **纯用户态、无 root、带完整桌面** 的方案。

---

## 7. 继续阅读

- 想深入**原理**：→ [01-运行原理.md](01-运行原理.md)
- 想深入**架构**：→ [02-架构总览.md](02-架构总览.md)
- 想深入**源码流程**：→ [03-源码流程.md](03-源码流程.md)
- 想深入**每个模块**：→ [04-模块源码导读.md](04-模块源码导读.md)
