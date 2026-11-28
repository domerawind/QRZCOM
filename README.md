# BG8LXU · QSL Database Homepage

qrz.com/db/BG8LXU 的完整版 QSL 数据库主页（自建托管版）。

- **在线地址**：https://domerawind.github.io/QRZCOM/
- **QRZ Bio 预览**：https://domerawind.github.io/QRZCOM/qrz-bio.html
- **QRZ 呼号页**：https://www.qrz.com/db/BG8LXU

## 这是什么

呼号 **BG8LXU**（ZHENG Xinyu · 重庆 · OL39do · CQ 24 / ITU 43）的个人 QSL 数据库主页，中英双语，单页呈现，包含：

- 呼号主视觉与个人简介（中英双语）
- 电台设备与天线系统（协谷 G90S、UV-K6、BF-5RH、RTL-SDR V4；5.6 m GP / 1.08 m GP / 拉杆天线）
- 常用频段与模式（FT8 14/18/21 MHz、V/UHF 模拟语音与卫星 SSTV/SSDV）
- 卫星图像接收奖状存档（共 5 张）：
  - 纪念中国航天 70 周年 SSTV/SSDV 接收荣誉证书（No. 2026100800000185 · JAMX01 / ASRTU-1）
  - ARISS SSTV Award（No. 231195 / No. 24074 / No. 331053 [SWL] / No. 330722）
- QSL 换卡地址（国内直邮 / 国际地址，支持一键复制，建议直邮避免走卡片局）
- 通联日志政策说明与 QRZ Logbook 实时通联统计

## 目录结构

```
.
├── index.html          # 页面本体（单页，中英双语）
├── styles.css          # 样式
├── app.js              # 交互：一键复制地址 / 图片灯箱 / 实时 UTC 时钟
├── qrz-bio.html        # QRZ.com Biography 用的派生单段版（无 JS）
├── assets/             # 图片（QSL 卡片、5 张奖状及其 440px 缩略图、头像）
└── .nojekyll           # 让 GitHub Pages 跳过 Jekyll 处理
```

## 本地预览

直接双击 `index.html` 即可（`file://` 下复制地址、灯箱、时钟均已做兼容）。
或起一个本地服务：

```bash
python -m http.server 8791
# 浏览 http://127.0.0.1:8791/
```

## 部署说明

仓库采用 GitHub Pages **分支部署**（Settings → Pages → Source = `Deploy from a branch`，分支 `main`，目录 `/ (root)`）。
更新根目录真源并由 `build-qrz2.py` 重新派生 `qrz-bio.html` 后，同步到本仓库并推送到 `main` 即可自动发布（约 30–60 秒）：

```bash
git add -A
git commit -m "update"
git push origin main
```

## 技术说明

- **零依赖**：无框架、无 CDN、无外部字体，离线可用
- **无障碍**：语义化标签、`lang` 标注、skip link、表格 `caption` + `th scope`、灯箱 `role="dialog"` + Esc 关闭 + 焦点归位
- **动效降级**：遵循 `prefers-reduced-motion`
- **打印样式**：可直接"打印为 PDF"存档

## 版权

QSL 卡片摄影 © 2021 霜风DomeraWind · All rights reserved.
页面信息结构参考 [QRZ.com](https://www.qrz.com/db/BI3AR) 呼号页。
