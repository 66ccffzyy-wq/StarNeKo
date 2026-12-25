<div align="center">

<img src="./app_icon.png" width="112" height="112" alt="StarNeKo Logo" />

# ✦ StarNeKo

**原生纯血鸿蒙（HarmonyOS NEXT）多形态代理客户端**

基于 **ArkTS / ArkUI** 与 **Rust Concord** 内核打造，专为鸿蒙手机与平板设计，<br/>
融合沉浸光感交互、星穹紫金视觉体系、IP 纯净度评估与远程更新能力。

[![Release](https://img.shields.io/github/v/release/66ccffzyy-wq/StarNeKo?style=flat-square&color=818CF8&label=Latest%20Release)](https://github.com/66ccffzyy-wq/StarNeKo/releases/latest)
[![Platform](https://img.shields.io/badge/HarmonyOS%20NEXT-API%2026-5B52F0?style=flat-square)](https://developer.huawei.com/)
[![Devices](https://img.shields.io/badge/Devices-Phone%20%26%20Tablet-38BDF8?style=flat-square)](#核心特性)
[![UI](https://img.shields.io/badge/UI-Pure%20ArkTS-F472B6?style=flat-square)](#核心特性)

[下载最新版](https://github.com/66ccffzyy-wq/StarNeKo/releases/latest) · [安装与更新](#下载与安装) · [功能亮点](#核心特性) · [常见问题](#常见问题)

</div>

---

## ✨ 核心特性

### 🌌 鸿蒙原生美学与多形态适配
- **专属星穹紫金设计**：鸿蒙原生**分层视差猫耳星环图标**、星穹紫金等 6 套主题色、深浅色自适应、沉浸式全屏无白边体验。
- **手机 & 平板双形态布局**：
  - **手机端**：支持流体滑动与线性马达反馈的沉浸光感底部 Dock；
  - **平板端**：自动切换悬浮左侧边栏与双栏 Bento 仪表盘，适配自由多窗与键鼠悬停高亮，自动屏蔽震动避免误触手写笔马达。
- **高度可定制动效**：支持自由调节 Dock 玻璃质感与模糊度、极光背景强度、弹簧动效手感与国旗填充动画。

### ⚡ 仪表盘与深度网络探测
- **实时状态总览**：动态上传/下载速率折线图、运行计时、活跃连接数与地区国旗填充动效；支持 `规则 / 全局 / 直连` 一键切换，断开 VPN 保留节点记忆。
- **IP 纯净度评估**：内置多数据源两阶段交叉评估引擎，自动识别出口 IP 类型（`家宽住宅 / 移动蜂窝 / 商业宽带 / 机房托管`）并给出 0–100 纯净度评分与扣分详情。
- **AI & 流媒体解锁检测**：一键探测 Gemini、ChatGPT、Claude、YouTube、Netflix、Disney+ 可用状态。

### 🧩 强大的配置、节点与规则控制
- **多方式配置管理**：支持订阅链接导入（自动识别机场名称与流量进度）、扫码导入、剪贴板识别、本地 `.yaml` 导入/导出、节点分享链接解码及定时自动更新。
- **高效节点筛选**：支持关键字搜索、地区快捷筛选、延迟/名称排序、单节点与并发测速以及「⚡ 选最快」。
- **自定义分流规则覆写**：在「工具 → 自定义分流规则」一键添加 `DOMAIN-SUFFIX / DOMAIN / DOMAIN-KEYWORD / IP-CIDR` 强制直连、走代理或拦截，**切换配置或更新订阅均不会丢失**，支持热重载生效。
- **全能网络工具箱**：分应用代理（黑/白名单）、局域网共享代理、绕过局域网、TUN MTU 调节、内核运维（清 DNS / 刷 Fake-IP / 更新 Geo）以及统一「网络诊断中心（连接 / 规则 / 日志）」。

### 📡 鸿蒙生态联动与远程更新
- **星穹桌面服务卡片**：支持 `2×2` 与 `2×4` 桌面状态卡片，实时展示地区与速率并可一键启停 VPN。
- **置顶状态通知**：高优先级服务通道展示实时节点与速率，附带「断开 VPN」快捷按钮。
- **应用内远程更新**：默认对接本仓库 GitHub Releases，支持国内镜像加速（`gh-proxy` / `ghfast` / 自定义前缀），可应用内流式下载 `.hap` 并一键保存至「文件管理」供侧载覆盖升级。

---

## 📦 下载与安装

### 1. 首次安装
1. 前往 [**Releases 页面**](https://github.com/66ccffzyy-wq/StarNeKo/releases/latest) 下载最新的 `StarNeKo-v*-unsigned.hap` 安装包；
2. 使用鸿蒙第三方侧载 / 重签名安装工具（或 `hdc` 配合个人调试签名）安装到 HarmonyOS NEXT 设备；
3. 打开 **StarNeKo**，在「配置」页导入你的订阅链接或本地 `.yaml` 文件即可开始使用。

### 2. 后续远程更新（数据无损保留）
1. 打开 **StarNeKo → 工具与设置 → 应用版本与远程更新**，点击 **「检查更新」**（也可开启启动时自动检查）；
2. 若国内直连下载较慢，可在同一页面切换 `gh-proxy` / `ghfast` 加速镜像；
3. 点击 **「应用内下载 .hap 并保存」**（或使用浏览器下载 / 复制直链），将新包保存到系统「文件管理」；
4. 使用与首次安装相同的侧载工具/签名直接覆盖安装即可，**所有订阅、节点记录与个性化设置都会完整保留**。

---

## ❓ 常见问题

- **Q：覆盖更新会丢失订阅和设置吗？**
  只要使用同一个重签名证书覆盖安装（包名保持 `com.katla.flclash.harmony`），所有本地配置、节点选择与自定义规则都会 100% 保留。
- **Q：为什么平板端设置里提示「平板端无震动」？**
  主流鸿蒙平板机身无内置震动马达，系统马达服务会映射到配对的 M-Pencil 手写笔上，因此平板端已主动禁用震动以避免误触笔身马达；手机端线性马达触感不受影响。
- **Q：如何让状态通知不被折叠？**
  可在系统「设置 → 通知与状态栏 → StarNeKo」中确认已开启允许通知与锁屏显示。

---

## 🙏 致谢与声明

- 交互理念与部分功能设计致敬开源项目 [FlClash](https://github.com/concord-net/FlClash) 与 Concord 核心引擎。
- 本项目仅供个人学习、HarmonyOS NEXT 原生开发技术交流及合规网络调试使用，请遵守当地法律法规，切勿用于任何违规用途。
