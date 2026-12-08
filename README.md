# LinuxWeb —— 插件官网与帮助中心

`InTheNameOfLinux` 这一套插件（以及 LinuxAPP 手机端）的**官网 / 使用文档**仓库。
纯静态：一个页面就是一个 `.html`，样式写在 `style.css` / `liquid-glass.css` 里，
没有构建步骤，推到 GitHub Pages 就能看。

线上地址：**<https://linux.nalxer.top/>**（仓库里的 `CNAME`）

---

## 1. 仓库里有什么

```
/
├── index.html                  首页：13 张插件卡片 + 导航
├── style.css                   全站主样式
├── liquid-glass.css            玻璃拟态特效层
├── CNAME                       linux.nalxer.top
│
├── linux.html                  InTheNameOfLinux 总览
├── linuxhelp.html              总帮助入口
├── linuxpluginhelp.html        插件说明（命令、权限、配置全量）
│
├── ace.html        acehelp.html          LinuxACE（已停用，仅存档）
├── chest.html      chesthelp.html        LinuxChestGUI
├── fakeplayer.html fakeplayerhelp.html   FakePlayerPlugin（假人挂机）
├── seedguard.html  seedguardhelp.html    SeedGuard（反种子破解）
├── sizhi.html      sizhihelp.html        SizhiAI（服务器 AI 对话）
├── team.html       teamhelp.html         LinuxTeam（队伍）
├── title.html      titlehelp.html        LinuxTitle（头衔）
├── sync.html       synchelp.html         LinuxSync（关服同步）
├── linuxtab.html   linuxtabhelp.html     LinuxTAB（TAB 列表）
├── linuxspawn.html linuxspawnhelp.html   LinuxSpawn（刷怪频率）
├── linuxshop.html                        LinuxShop（商店 / 抽奖 / 股票）
│
├── linuxapp.html   linuxapphelp.html     LinuxAPP（手机端）
├── nalxerapp.html  nalxerapphelp.html    LinuxAPP 旧入口（保留跳转）
│
├── 协管使用说明-26.11.4正式版.txt
└── 管理员使用说明-26.11.4正式版.txt
```

每个插件都是「介绍页 + 帮助页」成对出现（`ace` 已停用，只留存档）。

## 2. 本地预览

双击 `index.html` 就能看，但相对路径建议用 HTTP 方式打开：

```bash
cd LinuxWeb
python -m http.server 8080
# http://127.0.0.1:8080
```

## 3. 当前版本（与服务端 `plugins/` 里的 jar 对齐）

服务端：**Paper 1.21.11 / Java 21**（本站所有页面里的版本要求都已按这条线更新）。

| 插件 | 版本 |
| --- | --- |
| InTheNameOfLinux | 26.11.10 |
| LinuxACE | 26.11.6（已停用） |
| LinuxChestGUI | 26.11.9-Beta |
| LinuxSync | 26.11.7 |
| LinuxTAB | 26.11.10 |
| LinuxTeam | 26.11.8 |
| LinuxTitle | 26.11.7 |
| FakePlayerPlugin | 26.12.16 |
| SeedGuard | 1.0.0 |
| SizhiAI | 1.2.2 |
| LinuxSpawn | 26.11.23 |
| LinuxShop | 26.12.8 |
| LinuxAPP（插件 26.13.74 / 手机端 26.13.75） | 26.13.75 |

## 4. 发新版本时要改的地方

1. 对应页面的 `<span class="plug-hero-ver">` 版本串（介绍页 + 帮助页各一处）；
2. 帮助页顶部「这一版改了什么」的表格；
3. `index.html` 卡片里的 `<p class="plug-ver">` 与底部版本行；
4. 首页该卡片的正文（功能变了就顺手改）；
5. 配置项 / 命令 / 权限有变动时，同步 `linuxpluginhelp.html` 的表格。

## 5. 部署

推 `main`，GitHub Pages 自动构建（约 1~5 分钟）。
仓库 → Settings → Pages：分支 `main` / 根目录，自定义域 `linux.nalxer.top`。

```bash
git add -A
git commit -m "站点：更新到 26.11.10"
git push
```

本机到 `github.com:443` 经常连不上，可用 GitHub Contents API 直接改文件（`api.github.com` 可通）。

## 6. 手机端源码

客户端与插件源码在另一个仓库：**<https://github.com/liuxuanming2021/LinuxAPP>**
（插件 `src/`、网页版 `app/mobile/www`、iOS 12 壳 `app/mobile-ios12`、原生 iOS `app/mobile-ios-native`、CI）。

网页版前端真正的源文件是 `app/mobile/www/app.js`，`npx cap copy` 会把它覆盖进 android / ios / ios12 三个壳。

## 7. 注意

- 页面里不要写死服务端 IP；对外统一 `https://api.nalxer.top:49283`。
- `download/` 里的 ipa 都是**未签名**的，用户要自己用 Sideloadly / AltStore 自签；`*-adhoc.ipa` 是 CI 假签名，作用只是能被安装工具识别。
- 帮助页里旧的 `verify.*`（二次验证）配置已经废弃，页面里明确标了「已废弃」，别再照着配。
- SeedGuard 只记录不处罚；SizhiAI 需要自己申请思知 `appid`。
