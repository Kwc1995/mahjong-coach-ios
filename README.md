# 发财 · iOS App（TrollStore / 未签名 IPA）

这是一个独立的 iPhone App：界面、34 张裁剪牌面和 JavaScript 算牌引擎全部内置在 `app.html` 里，**不联网、不需要电脑上的 Python 服务**。

## 云端编译

推送到 GitHub 后，`.github/workflows/build-ipa.yml` 会用免费的 macOS runner 生成未签名 IPA：

1. Actions 运行 `build-ipa`；
2. 下载 Artifact `MahjongCoach-unsigned-ipa`，解压得到 `MahjongCoach-unsigned.ipa`；
3. 传到 iPhone，用 TrollStore 打开安装。

## 本地内容

- `project.yml`：XcodeGen 工程定义（iOS 14+，仅 iPhone、竖屏）
- `MahjongCoach/Sources/MahjongCoachApp.swift`：WKWebView 外壳，读取内置 `app.html`
- `MahjongCoach/Resources/app.html`：由主项目的 `scripts/build_offline.py` 生成并已内置在这里（含 CSS、引擎、交互和 34 张内嵌牌面）
- `MahjongCoach/Resources/Assets.xcassets/AppIcon.appiconset/`：卡通 App 图标（红色红包小人，带金色“发”字）
- 牌面布局用图片自身的宽高撑开，不依赖 CSS `aspect-ratio`，兼容 iOS 14 的 WebKit。
- 1.2 版把完整的 14 张牌分析放到 Web Worker 后台线程（`engine.js` 同时是 Worker 脚本），并缓存最近的计算结果；点选和快速出牌不再卡在主线程。
- 1.2 版用 `touch-action: manipulation` + viewport + 原生滚动视图三层限制禁止双击/捏合缩放；Swift 里的 `lockZoom()` 会在页面每次加载完成后执行。
- 1.3 版增加“好形改良”：先快速显示即时进张，Worker 再在后台补算「摸到后向听不变、但重新切牌能让进张变多」的改良牌。提示信息增加“好形改良”建议，每条打法明细里显示主要改良牌，打出牌后的 13 张视图也会显示改良牌。

修改网页界面或引擎后，在主项目根目录运行 `python scripts/build_offline.py`，再把生成的 `app.html` 重新提交到这里。
