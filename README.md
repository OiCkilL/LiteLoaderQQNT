# LiteLoaderQQNT（macOS 优化 fork）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Upstream](https://img.shields.io/badge/upstream-LiteLoaderQQNT-blue?logo=github)](https://github.com/LiteLoaderQQNT/LiteLoaderQQNT)

> 基于 [LiteLoaderQQNT](https://github.com/LiteLoaderQQNT/LiteLoaderQQNT) 的社区 fork，**优先打磨 macOS（App Sandbox）** 下的安装、路径与多进程稳定性。  
> 插件 API、`local://` 协议与上游保持兼容。

LiteLoaderQQNT（简称 LiteLoader）是 QQNT 的插件加载器，可为 QQ 增加主题、功能扩展等。上游官网：<https://liteloaderqqnt.github.io>。

<!-- prettier-ignore -->
> [!CAUTION]
> QQ 安全中心可能将 LiteLoader 视为「非法外挂」，导致设备下线或账号风险。**请自行评估后再使用。**  
> 本项目仅供学习与研究，使用后果自负。

## 本 fork 做了什么

在兼容上游插件生态的前提下，针对 **macOS 官方 QQ（沙盒版）** 做了入口与路径加固：

| 能力 | 说明 |
|------|------|
| 沙盒可读安装位 | 推荐把本体放在 QQ 容器目录内，避免 `EPERM` 读不到 `~/Developer` 等路径 |
| 显式入口 | `require(.../src/main.js)`，不再 `require(目录)` |
| fail-open | 加载失败时回退官方入口，尽量不把整个 QQ 打挂 |
| QQEX* 子进程 | `QQEXDOC` / `QQEXGuild` 等 helper **不注入** LiteLoader，只走主 QQ 的 stock 入口，消除弹窗 |
| 路径中心化 | `src/main/path.js`：`root` / `profile` / 主包 `Resources/app` 解析 |
| 安装脚本 | `scripts/install-macos.sh` 写入 `ml_install.js` 并备份 `package.json` |
| `local://` | 主进程 `fs.readFile` + MIME；兼容 POSIX 绝对路径与 Chromium 折叠 host；404 空 body |

上游 Windows / 通用文档仍以 [原仓库](https://github.com/LiteLoaderQQNT/LiteLoaderQQNT) 为准；本 README 以 **macOS** 为主。

## 致谢

本 fork 的分析、改造与排障离不开以下支持，**特别感谢**：

- **[Grok Build](https://x.ai)**（xAI）  
  在 macOS 沙盒、`resourcesPath` 多进程、入口 fail-open 与路径模型上的结对实现与调试。
- **[Linux.do](https://linux.do) 论坛**  
  社区里关于 **Vibe coding**（与 AI 结对编程、工作流与工程实践）的讨论与氛围，让这次改造能以更高效的方式推进。

同时感谢：

- **[LiteLoaderQQNT](https://github.com/LiteLoaderQQNT/LiteLoaderQQNT)** 原作者与维护者，以及全体插件开发者  
- 上游文档、Telegram 频道与插件列表的贡献者  

没有上游项目与社区，就不会有这个 fork。

## 风险与前置条件

1. **文件完整性与签名校验**  
   修改 `package.json` 的 `main` 会使 `codesign --verify` 报告 `a sealed resource is missing or invalid`。  
   在 macOS QQ `6.9.96` ~ `7.0.5` 实测中，Electron Fuses 未开启 `OnlyLoadAppFromAsar` / `EnableEmbeddedAsarIntegrityValidation`，**无需额外二进制绕过补丁**即可启动，真正容易触发拦截的是 macOS Gatekeeper / `com.apple.provenance` 的首次放行顺序（详见下文安装步骤）。  
   如果未来腾讯新版或 Windows 端启用了更严格的拦截，仍需自行准备可用的绕过方案。**本仓库不包含、也不分发任何校验绕过二进制。**

2. **账号与合规**  
   使用插件加载器可能违反 QQ 用户协议，存在封号 / 设备下线风险。

3. **版本**  
   已在 macOS QQ `7.0.5`（`55173`，Electron 40 / Chrome 144）与 `7.0.2`（`53644`，Electron 40 / Chrome 144）官方完整包上实测通过主路径、QQEX helper、设置页，以及 list-viewer / scriptio / transitio 的 `local://` 设置 HTML。此前 `6.9.96` 一带同样可用。大版本升级后请重新检查入口与脚本。

## macOS 安装（推荐）

### 1. 准备 QQ（关键：先原版首次启动放行，再改包）

请使用**官网完整 DMG 安装包**将 `QQ.app` 拖入最终位置（如 `/Applications/QQ.app`），确认此时未做任何修改：

<!-- prettier-ignore -->
> [!IMPORTANT]
> **必须严格按以下顺序操作，切勿先改 `package.json` 再首次打开：**
> 1. **先用原版启动一次**：拖入 `/Applications/QQ.app` 后，先直接打开未修改的原版 `QQ.app`（看到登录界面后完全退出：`pkill -x QQ`），让 macOS Gatekeeper / `syspolicyd` 完成首次评估放行。
> 2. **为什么不能跳过这步**：macOS 15/26+ 会给下载文件打上受 SIP 保护的 `com.apple.provenance` 属性，普通 `xattr -cr` 无法清除它。若在原版尚未放行前就修改 `package.json`，系统会直接报错“**QQ 已损坏，无法打开**”或静默 `SIGKILL` 退出，且可能缓存该路径的失败记录（即使事后还原文件也可能继续被拦）。
> 3. **避开热更新旧壳与并发副本**：请勿在从旧版本热更新上来的 `QQ.app`（实际代码在容器 `versions/` 目录）上直接测试，也不要在日用 QQ 未退出时启动共用同一容器的独立副本。
> 4. **禁止重签 `QQ.app`**：切勿执行 `codesign --force --deep --sign -` 重签。QQ 开启了 App Sandbox 并绑定了腾讯 TeamID 与 Application Groups，重签会破坏沙盒容器与登录态权限。

如需清理下载隔离属性（`com.apple.quarantine`），可在首次放行前或就地修改后执行：

```bash
sudo xattr -cr /Applications/QQ.app
```

### 2. 放置 LiteLoader 本体（必须在沙盒内）

QQ 开启 App Sandbox 后，**不能**从 `~/Developer` 等容器外路径 `require` 本体（会 `EPERM`）。

推荐目录：

```text
~/Library/Containers/com.tencent.qq/Data/Documents/LiteLoaderQQNT
```

示例：把本仓库同步到该目录（保留已有 `plugins` / `data`）：

```bash
DEST="$HOME/Library/Containers/com.tencent.qq/Data/Documents/LiteLoaderQQNT"
mkdir -p "$DEST"
rsync -a --delete \
  --exclude '.git' --exclude 'reference' --exclude 'plugins' --exclude 'data' \
  ./ "$DEST/"
```

### 3. 就地注入入口

确保上面第 1 步的原版 QQ 已正常启动并完全退出后，在最终路径就地注入（注入后**不要移动或拷贝 `QQ.app`**）：

```bash
# 在本仓库根目录执行；第二个参数指向「沙盒内」本体路径
sudo ./scripts/install-macos.sh \
  /Applications/QQ.app \
  "$HOME/Library/Containers/com.tencent.qq/Data/Documents/LiteLoaderQQNT"
```

脚本会：

- 备份 `Resources/app/package.json` → `package.json.liteloader-backup`
- 写入 `Resources/app/app_launcher/ml_install.js`
- 将 `package.json` 的 `main` 设为 `./app_launcher/ml_install.js`

### 4. 完整性与阻断说明

在 macOS `6.9.96` ~ `7.0.5` 上按上述顺序完成原版首次放行并就地注入后，实测无需额外二进制补丁即可正常启动；若后续腾讯更新版本开启了 Electron Fuses 校验或触发 `CheckNTIntegrity` 阻断，再按社区可用方案处理（切勿 ad-hoc 重签）。

### 5. 验证（含登录前自检）

1. 完全退出 QQ 后重新打开（`open /Applications/QQ.app` 或点击图标）。  
2. 打开 **设置**，侧栏出现 **LiteLoaderQQNT**。  
3. 打开文档等能力时 **不应** 再弹出 `QQEXDOC...application.asar` 找不到模块。

**登录前自检（排查“只有进程无界面”或确认加载器是否已执行）：**

- 终端直启并打开 Electron 日志（将 `TEMP` 指到沙盒内可写目录）：

```bash
TEMP="$HOME/Library/Containers/com.tencent.qq/Data/Documents/LiteLoaderQQNT" \
ELECTRON_ENABLE_LOGGING=1 \
/Applications/QQ.app/Contents/MacOS/QQ
```

- 另开终端检查渲染进程命令行参数：

```bash
ps aux | grep "QQ Helper (Renderer)"
```

  若参数中出现 `--standard-schemes=local` 与 `--fetch-schemes=...,local`，即证明 `src/main.js` 与 `LiteLoader` 核心已在主进程成功执行。
- 检查容器目录 `~/Library/Containers/com.tencent.qq/Data/Documents/LiteLoaderQQNT/` 下是否生成 `ll_main.log`、`ll_hook.log`、`ll_shell.log`（`ll_main.log` 中的 `require stock entry ok` 表示已成功链回 QQ 主入口）。

## 路径与环境变量

| 变量 | 含义 |
|------|------|
| `LITELOADERQQNT_ROOT` | 框架代码根（含 `package.json` 与 `src/`） |
| `LITELOADERQQNT_PROFILE` | 可写数据根（其下为 `plugins/`、`data/`） |

未设置时：

- `root`：由入口钉死的路径，或自动探测  
- `profile`：优先沿用已有容器内数据目录；否则与 `root` 相同（与上游习惯兼容）

开发时在 git 仓库改代码后，再 `rsync` 到容器内路径即可，无需把 git 放进容器。

## 插件

- 设置页可安装 / 管理插件。  
- 手动：插件目录放到 `profile/plugins/<slug>/`，数据在 `profile/data/<slug>/`。  
- 寻找插件：上游官网、[插件列表](https://github.com/LiteLoaderQQNT/Plugin-List/blob/v4/plugins.json)、GitHub 搜索。

插件 `manifest` 与 `LiteLoader.api` / `local://root` · `local://profile` 与上游一致，原有插件一般可直接使用。

## `local://` 协议

设置页 HTML、插件图标、主题资源走自定义协议 `local://`。主进程用 `fs.readFile` 按扩展名返回 MIME，**不要**用 `net.fetch(file://)` 读用户目录（Electron 40 / QQ 7 上经常 `FILE_NOT_FOUND`）。

| URL | 解析到 |
|-----|--------|
| `local://root/...` | LiteLoader 安装根 |
| `local://profile/...` | 可写 profile |
| `local:///abs/...` 或 `local:////abs/...` | POSIX 绝对路径。list-viewer / scriptio / transitio 常用 `` local:///${pluginPath}/assets/view.html `` |
| `local://Users/...` / `local://users/...` | Chromium 把多余斜杠折进 host，并把 host 小写后的形态 |

404 必须返回**空 body**。失败文本一旦进 `innerHTML`（例如 `appropriateIcon()`），侧栏会出现截断的 `ocol error: FILE_NOT_FOUND`。

新代码优先写 `local://root/...`。解析实现在 `src/main/local_url.js`。自测：

```bash
node scripts/test-local-url.js
```

MISS 日志写在安装根下的 `ll_local_protocol.log`（沙盒内可读；写失败则回退 `TEMP`）。

## 开发

- 插件开发文档见 [上游介绍](https://liteloaderqqnt.github.io/docs/introduction.html)。  
- 本 fork 关键改动文件：  
  - `src/main/path.js` — 路径解析  
  - `src/main/local_url.js` / `src/main/api.js` / `src/main.js` — 启动与 `local://`  
  - `scripts/ml_install.template.js` / `scripts/install-macos.sh` — macOS 入口  
  - `scripts/test-local-url.js` — `local://` 解析用例  

同步上游：

```bash
git fetch upstream
git merge upstream/main
```

## 与上游的关系

| | 上游 LiteLoaderQQNT | 本 fork |
|--|---------------------|---------|
| 定位 | 全平台插件加载器 | 同左 + **macOS 加固** |
| 安装文档 | Win / 通用为主 | **macOS 沙盒流程** 为主 |
| 插件协议 | manifest v4 等 | **兼容** |
| 维护 | 官方组织 | 社区 fork（[OiCkilL/LiteLoaderQQNT](https://github.com/OiCkilL/LiteLoaderQQNT)） |

欢迎把可合并的修复以 PR 形式回馈上游（若适用）。

## 许可证

与上游相同，采用 [MIT License](./LICENSE)。

再次感谢 **Grok Build**、**Linux.do** 与 **LiteLoaderQQNT** 社区。
