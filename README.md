# KTouch

独立的假面骑士 K-Touch 触屏变身器玩具 App（iOS）。

同人重制，非官方作品，与 Bilibili 的 Toy 小程序无关。Bilibili 原版只能在 B 站 App 内登录后使用，
本 App 是独立重制版：点骑士卡装入卡槽，点 TOUCH 触发最终形态驾驭 / 召唤。

## 玩法

- 顶部切换 **DECADE（帝骑）/ DIEND（帝骑）** 两种模式
  - Decade：FINAL FORM RIDE（最终形态驾驭）
  - Diend：KAMEN RIDE（召唤骑士）
- 点一张骑士卡装入卡槽，再点 TOUCH（或点屏幕）变身
- 11 张卡：空我、亚极陀、龙骑、555、剑、响鬼、甲斗、电王、月骑、帝骑、帝骑
- 自带合成音效（右上角可开关），变身记录保留在页面下方

## 构建

- `KTouch/`：Swift + WKWebView 壳，加载本地 `ktouch.html`
- `ktouch.html`：玩具本体（单文件 HTML/CSS/JS，离线可用）
- GitHub Actions（macos-26 + Xcode）编出未签名 IPA

## 安装

IPA 未签名，装机前需自签（开发者证书 / AltStore / TrollStore 等）。
包名 `com.doimty.ktouch`，最低 iOS 15.0。
