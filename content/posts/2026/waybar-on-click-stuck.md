---
title: 解决 niri msg 与 waybar 指针抢占问题
description: Waybar 的一个老 bug 导致后续点击反复执行旧命令，本文使用 on-click-*-release 与延迟触发两种方式解决。
date: 2026-12-01 12:45:27
updated: 2026-12-01 12:45:27
categories: [随笔]
tags: [Niri, Waybar]
---

在 Waybar 里使用 `niri msg action screenshot | wl-copy` 或 `niri msg pick-color | wl-copy` 等点击事件会导致 Waybar 一直占用该命令，导致之后点击其它模块按钮时重新触发被占用的命令。

## 使用 on-click-*-release

```jsonc
// 取色
"custom/colorpicker": {
  "tooltip-format": "左键：提取颜色",
  "format": "󱏜",
  "on-click-release": "niri msg pick-color | wl-copy"
},
```

用 `on-click-release` 代替 `on-click` 点击类型的操作。

## 使用 sleep 0.1

```jsonc
"custom/colorpicker": {
  "tooltip-format": "左键：提取颜色",
  "format": "󱏜",
  "on-click": "sleep 0.1; niri msg pick-color | wl-copy"
},
```

或至少延迟 100ms 再触发该事件。
