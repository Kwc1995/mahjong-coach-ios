# 麻将听牌 · iOS App（TrollStore / 未签名 IPA）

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
- `MahjongCoach/Resources/Assets.xcassets/AppIcon.appiconset/`：App 图标（用参考图里的「中」牌裁剪图生成）

修改网页界面或引擎后，在主项目根目录运行 `python scripts/build_offline.py`，再把生成的 `app.html` 重新提交到这里。
