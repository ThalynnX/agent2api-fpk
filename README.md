# Agent2API · 飞牛 fnOS 原生应用包（fpk）构建工程

把上游 [aimod-cc/Agent2API](https://github.com/aimod-cc/Agent2API) 的**最新源码**在 GitHub Actions 上原生编译，打成飞牛应用中心可安装的 `.fpk`。产物挂在本仓库 Release。

不重打包 Docker 镜像，不套 Node 外壳：编译出来就是一个 `agent2api-server` 单文件二进制 + 面板静态资源。

## 一个包，怎么自动适配

| 维度 | 做法 |
| --- | --- |
| **多平台** | 一次构建同时出 amd64 / arm64 内核，三份包：`universal`（platform=all，双架构内核）、`x86_64`（platform=x86）、`arm64`（platform=arm） |
| **多内核（架构选核）** | 安装时读 `TRIM_SYS_ARCH`，把对应架构的内核复制到应用数据目录 `selected/`，主脚本只跑这一份 |
| **多内核（版本通道）** | 构建支持 `stable`（上游最新正式版）、`edge`（main 最新提交）、`manual`（指定 tag/分支）三个通道，版本号将写进包内 `BUILD-INFO` |
| **多内核（回滚）** | 每次安装/升级都把旧内核备份到 `rollback/`，启动自检失败自动回退；新内核起不来不会把应用弄挂 |
| **多端** | 一个进程同时提供 PC 面板（`/`）、移动端 PWA（`/m`）、OpenAI / Anthropic 兼容网关（`/v1`）与客户端配置接管 |
| **系统基线** | 在 `rust:1-bookworm` 容器里编译（glibc 2.36，与上游官方发行一致），x86-64 通用 CPU 基线，和老款 NAS 的 Celeron 也能对得上 |

## 安装

1. 到 [Releases](https://github.com/ThalynnX/agent2api-fpk/releases) 下载对应包：
   - 不确定架构 / 想在 x86 与 ARM 之间通用：`...-universal.fpk`
   - x86 NAS（N100、J4125、i3 等）：`...-x86_64.fpk`
   - ARM NAS（RK3588、RK3566 等）：`...-arm64.fpk`
2. 飞牛「应用中心 → 手动安装」，选 fpk，按向导走完。
3. 打开面板：`http://<NAS IP>:3065/`，注册管理员 → 建一把网关 Key。
4. 客户端 `base_url` 填 `http://<NAS IP>:3065/v1`，`api_key` 填刚建的那把。

> 没建 Key 之前 `/v1/*` 会拒绝服务（fail-closed），这是上游设计，不是装坏了。

## 目录与数据

| 内容 | 位置 |
| --- | --- |
| 程序与面板资源 | 应用 target 目录 `agent2api/` |
| 数据库、日志、当前内核 | 应用 var 目录：`data/` `logs/` `selected/` `rollback/` `kernel.conf` |
| 运行配置 | 应用 etc 目录 `agent2api.env` |

升级、重装不会动 var 与 etc；卸载也保留，重装即恢复。

## 自动构建

工作流：`.github/workflows/build-fpk.yml`

- **push 到 main**（改了 manifest / cmd / config / wizard / app / assets）→ 自动出包
- **每天 03:45（CST）** 检查上游是否发了新正式版；同版本已存在 Release 则自动跳过
- **手动 workflow_dispatch**：可选 `kernel` 通道、指定上游 tag、`force` 强制重出

版本号规则：上游 tag（如 `v3.0.0`）→ 包版本 `3.0.0`；非 tag 通道 → `<上游版本>-<通道><YYYYMMDD>`。

## 手动本地出包

```bash
# 需要：Rust 工具链（或直接用 Docker）、fnpack、librsvg2-bin
# 1. 拉源码
git clone --depth 1 https://github.com/aimod-cc/Agent2API.git src
# 2. 编译（amd64）
cd src/desktop-tauri/src-tauri && cargo build --locked --release -p agent2api-server
# 3. 丢进 app/agent2api/bin/amd64/ ，把 src/desktop-tauri/ui 丢进 app/agent2api/webui/
# 4. 出包
fnpack build --nosign
```

## 许可与合规

- 上游 Agent2API 为 **AGPL-3.0**。本仓库只做构建打包，**未修改任何上游源码**，对应源码即 Release 说明里标注的上游仓库与提交。
- 本仓库的打包脚本与模板以 MIT 发布（见 LICENSE）。
- 二进制按上游原样分发；面板与网关的服务条款、商标归属上游作者。

## 已知限制

- 端口固定 `3065`（面板与网关同端口）；要拆面板端口请在 etc 的 env 里加 `AGENT2API_PANEL_PORT` 后重启。
- 客户端接管需读写用户客户端的配置文件，需要时在「应用设置 → 授权目录」里放开对应路径。
- 首次打开面板要联网完成注册与人机验证；纯离线环境请先在 env 里预置管理员与网关 Key。
