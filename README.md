# KTouch

独立的假面骑士 K-Touch 触屏变身器玩具 App（iOS）。

同人重制，非官方作品，与 Bilibili 的 Toy 小程序无关。

## 界面

横屏，按剧中 / CSM 实物的 K-Touch 面板还原：

- 品红黑条纹机身、左侧卡槽、右侧绿灯
- 屏幕顶部状态栏：`IIII▶`（背景音乐开关）、DCD、喇叭（音效开关）、电池
- 4×3 触摸屏，位置与实物一致：

| | | | |
|---|---|---|---|
| 空我 | 剑 | 555 | F |
| 亚极陀 | 甲斗 | 响鬼 | DCD |
| 龙骑 | 月骑 | 电王 | C |

## 玩法

1. 点亮 9 位骑士徽章（顺序随意，可以一笔滑过去连点），每点一个报一次名；全亮时响铃闪烁
2. 点 DCD 徽章 → “Final Kamen Ride: Decade”，进入完全形态
3. 完全形态下点一位骑士，再点 F → 召唤该骑士的最终形态
4. C 随时复位

机身下方一行是提示文字，点一下可以调暗。报名音效两路交替播放，快速连点不会互相打断。

## 构建

- `KTouch/`：Swift + WKWebView 壳，加载本地 `ktouch.html`
- `ktouch.html`：玩具本体（单文件 HTML/CSS/JS，离线可用）
- GitHub Actions（macos-26 + Xcode）编出未签名 IPA（push 到 main 或 PR 时触发）

## 安装

IPA 未签名，装机前需自签（开发者证书 / AltStore / TrollStore 等）。
包名 `com.doimty.ktouch`，最低 iOS 15.0，仅横屏。

## 素材

骑士徽章与音效来自开源同人项目，版权归东映 / 石森 Pro / 万代。徽章图只当形状用、由 CSS 重新着色；机身、状态栏、F/C 键均为 CSS/SVG 自绘。仅供个人使用，请勿商用。
