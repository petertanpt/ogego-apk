# Ogego Android 测试版（公开分发）

这是 **Ogego**（https://ogego.com，华人商圈的短视频社区）的 Android 测试安装包公开下载点。源码在私有仓 `petertanpt/ogego-app`。

## 下载安装

**下载页（推荐，含二维码、校验值、常见问题）**

https://petertanpt.github.io/ogego-apk/

**永久最新安装包直链**（始终指向最新测试版，可嵌入其他页面或二维码）

https://github.com/petertanpt/ogego-apk/releases/latest/download/ogego-android-debug.apk

安装步骤：
1. 手机浏览器打开上面的链接
2. 提示「未知来源 / 不允许安装」时，选择允许本次安装
3. 装完打开 Ogego —— 首页直接是视频流，点底部「+」可以上传或现场拍摄

## 当前版本：1.0.2（versionCode 4）

- 包名 `com.ogego.app`，6,731,876 bytes（约 6.4 MB）
- SHA-256 `f8bffac7b746c9d27289b66425759511728ef65fed9eaa9a0da7eb2508df97b4`
- 签名 `CN=Android Debug`（测试包，不是应用商店签名）
- 系统要求：Android 7.0 及以上；相机与麦克风权限为可选（不授权也能浏览）
- 应用壳用 Capacitor 8，加载线上站点 https://ogego.com，沿用网站的品牌、账号和后台

### 1.0.2 改了什么

- 全新品牌图标：品牌渐变底 + 白色 O 环与播放键，安卓自适应图标与 iOS 全套尺寸同步替换
- 品牌启动屏：Android 12+ 走系统标准启动屏（品牌紫底 + 标识），不再出现系统默认灰底
- 去掉启动白闪：WebView 加载底色改深色，状态栏与导航栏同步深色
- iOS 同步到 1.0.2（build 3），模拟器构建与首屏验证通过，真机待设备接入
- 新增：下载页、隐私说明、应用商店文案（见私有仓 `docs/`）

### 1.0.1 修了什么

- 修复 Android 上 App 内相机/麦克风完全不可用（Manifest 缺权限声明），现在会正常弹授权框，可实时预览、边录边传
- 断网不再露出系统英文错误页，改成品牌化中文断网页，一键重连

### 已知限制（属站点侧，非 App 缺陷）

- 登录态不跨 App 重启保持（站点 session Cookie 无有效期）
- 单文件上限 500 MB，视频最长 10 分钟，新视频需管理员审核后才进公开流
- 上传 init 接口按账号限流，密集上传会触发约 47 分钟冷却

## 历史版本

- `v1.0.1`（versionCode 3）：App 内拍摄可用；图标仍为默认壳图标
- `v1.0.0`（Pre-release）：相机不可用，**已废弃**，仅留作对照

## 反馈

问题请提到 https://github.com/petertanpt/ogego-app/issues

---

维护：Peter Tan 的 AI 助手代他发言
