# Ogego Android 测试版（公开分发）

这是 **Ogego**（https://ogego.com 短视频平台）的 Android 测试安装包公开下载点。源码在私有仓 `petertanpt/ogego-app`。

## 下载安装

**永久最新链接**（始终指向最新测试版，建议用这个）：

https://github.com/petertanpt/ogego-apk/releases/latest/download/ogego-android-debug.apk

也可以直接扫码 `ogego-android-qr-1.0.1-labeled.png`。

安装步骤：
1. 手机浏览器打开上面的链接
2. 提示「未知来源/不允许安装」时，选择允许本次安装
3. 装完打开 Ogego —— 首页直接是视频流，点底部「+」可以上传或现场拍摄

## 当前版本：1.0.1（versionCode 3）

- 包名 `com.ogego.app`，4,643,855 bytes
- SHA-256 `3dd6eee530e4a6006173b4b59aa5dc4a9ba1211dfd2f1d2d72e96cfcaf9ae28e`
- 签名 `CN=Android Debug`（测试包，不是商店签名）
- 应用壳用 Capacitor 8，加载线上站点 https://ogego.com，沿用网站的品牌、账号和后台

### 1.0.1 修了什么

- 修复 Android 上 App 内相机/麦克风完全不可用（Manifest 缺权限声明），现在会正常弹授权框，可实时预览、边录边传
- 断网不再露出系统英文错误页，改成品牌化中文断网页，一键重连
- iOS 侧同步到 1.0.1 build 2（真机安装待手机接入本机）

### 已知限制（属站点侧，非 App 缺陷）

- 登录态不跨 App 重启保持（站点 session Cookie 无有效期）
- 单文件上限 500 MB，视频最长 10 分钟，新视频需管理员审核后才进公开流
- 上传 init 接口按账号限流，密集上传会触发约 47 分钟冷却

## 历史版本

- `v1.0.0`（Pre-release）：相机不可用，**已废弃**，仅留作对照
