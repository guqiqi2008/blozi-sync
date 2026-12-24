# BLOZI · 2.13 寸三色墨水屏蓝牙工作台

2.13 寸黑白红三色墨水屏（日历 / 月历 / 课表 / 图片 / 文字模式）的 Web Bluetooth 控制台与固件发布仓库。
纯前端静态站点：不含账号、密钥或个人信息，设置只保存在浏览器本地。

**picktime 4.2**（4.2 寸 400×300 黑白红，TLSR8359 + SSD1683）已拆为**独立项目**：独立仓库 [`guqiqi2008/picktime-42`](https://github.com/guqiqi2008/picktime-42)、独立站点 https://pt42.picktime.cc.cd/ ，不在本仓库发布；本仓库 `/picktime-4.2/` 仅保留一个跳转页。

> 本仓库公开是 GitHub Pages / Cloudflare Pages 免费部署的要求。

## 在线地址

| 用途 | 地址 |
|---|---|
| 主域（Cloudflare Pages，推荐） | https://picktime.cc.cd/ |
| 备用（GitHub Pages，同构部署） | https://guqiqi2008.github.io/blozi-sync/ |
| 固件独立下载页 | https://picktime.cc.cd/firmware/ |
| 最新固件 raw 直链 | https://raw.githubusercontent.com/guqiqi2008/blozi-sync/main/firmware/BLOZI_BWR213_calendar_v33.bin |
| picktime 4.2 独立站点（不在本仓库） | https://pt42.picktime.cc.cd/ |
| picktime 4.2 独立仓库 | https://github.com/guqiqi2008/picktime-42 |

必须用 Chrome / Edge 打开（Web Bluetooth 需 HTTPS 安全上下文），iOS 不支持；安卓首次使用需开启蓝牙与定位服务并授权。

## 目录结构（仓库根 = 站点根）

两个部署（Cloudflare Pages 项目 `blozi-console-git` 与 GitHub Pages）都发布仓库根，路径完全一致：

| 路径 | 说明 |
|---|---|
| `index.html` | 控制台本体（单文件，build 40 · 固件 v33） |
| `_headers` | Cloudflare Pages 缓存头（`/presets/*` `/fonts/*` `/faces/*` `/firmware/*` 7 天） |
| `faces/` | 表盘资源清单（BFP1，v33 起）与预览图 |
| `presets/` | 壁纸库 20 张 SVG + `manifest.json` |
| `fonts/` | 7 个 woff2 字体子集（文字模式 @font-face 按需加载） |
| `firmware/` | 固件唯一真源：`BLOZI_BWR213_calendar_v23~v33` 的 `.bin/.zip`、`月历字库_v28.bin`、`index.html` 独立下载页 |
| `archive/` | 旧「时间与天气同步」手机版归档（不对外入口） |
| `picktime-4.2/` | 仅一个跳转页 `index.html`（旧 4.2 链接重定向到 https://pt42.picktime.cc.cd/ ；4.2 本体已迁到独立仓库 `picktime-42`） |
| `uart_flasher.html`、`console-v26~v30.html`、`控制台.html` 等 | 历史兜底页 |

## 发布

本地在 `blozi-213-蓝牙控制台/` 修改控制台后，运行：

```bash
python 同步控制台到Pages.py --status   # 先看差异
python 同步控制台到Pages.py            # 一次 commit 推送到 main
```

- 推送后 Cloudflare Pages 与 GitHub Pages 自动部署，通常 1 分钟内生效；
- 控制台静态资源（`faces/ presets/ fonts/`）与 `firmware/` 固件真源由同一脚本同步；
- Cloudflare Pages 项目 `blozi-console-git` 的 Build output directory 为空（仓库根），不要改回子目录。

### picktime 4.2 已独立

picktime 4.2 不再由本仓库发布：独立仓库 `guqiqi2008/picktime-42`（GitHub 根 = 站点根）→ Cloudflare Pages 项目 `picktime-42` → `https://pt42.picktime.cc.cd/`。发布用工作区的独立脚本（只推 `picktime-42`，不碰本仓库）：

```bash
python 同步picktime42到GitHub.py --status   # 先看差异（含固件 CRC/控制台品牌自检）
python 同步picktime42到GitHub.py            # 镜像 picktime-4.2/ 到 picktime-42 仓库根
```

## 变更记录

- **2026-12-20**：控制台从 `console/` 迁到仓库根，两处部署同构；删除 `console/` 目录（旧 `/console/` 地址作废）；旧「时间与天气同步」手机页归档到 `archive/`；`firmware/` 不再有镜像副本。
- **2026-12-24**：`picktime-4.2/` 曾作为子站上线（picktime 品牌控制台 pt-1 + 固件镜像 `picktime-42-v1.1.0.bin`，141390 B，整文件 CRC32 `0x8760A573`；原版 WZBZ v1.1.0 仅替换广播名/日期并同步迁移字符串与长度/CRC，协议与 ABI 18 未变）；**当天随后拆为独立项目**：独立仓库 `guqiqi2008/picktime-42`、独立 Cloudflare Pages 项目 `picktime-42`、独立域名 `pt42.picktime.cc.cd`，旧 `/picktime-4.2/` 仅留跳转页（旧副本 3 文件已删）。