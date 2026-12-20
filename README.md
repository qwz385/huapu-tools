# HuaPu工具 — Android Studio 源码工程

版本 v10.29（versionCode 110），包名 `com.muse.huapu.rootcheck`。

## v10.29
- 截屏翻译超时修复：最新帧缓存，静止页面也能截到，自动重试、授权失效自动重新拉弹窗。

## v10.28
- 悬浮翻译加「选区翻译」：拖框只译一块（可拖动/拉角微调、显示尺寸）；译好显示译文盖在截图原位置的大图，可双指缩放、保存到相册、分享、复制译文；全屏截屏翻译同样出盖图。云端识别无坐标时只显示对照列表并明说。
- 游戏加速器节点源 5 个扩到 15 个公开免费源（SS 订阅 + SOCKS5/HTTP 列表，标来源），抓到上万个候选，真测速筛选能连的留、超时的剔；加速页显示节点数量、类型与地区构成。
- 退出游戏自动关 VPN：只放行选中游戏，退出约 1 分钟后自动关闭加速并通知（需使用情况访问；没开检测不到，页面明说，手动开关常驻）。
- 关闭悬浮球/连点后读屏无障碍自动关闭不常驻（护盾无障碍分开，不误关），翻译页显示读屏开/关状态。

## v10.27
- 终端恢复原样黑底绿字（全屏按钮/输入框/输出区深色实心），玻璃主题不碰终端。
- 悬浮翻译面板加厚毛玻璃（背景只隐约透，文字看得清）；没授权截屏时点「截屏翻译」直接拉起系统授权弹窗，识别中有状态、超时/失败在面板显示原因。
- 自动连点器修点不了：运行中标记穿透点击（不再挡住注入的点击），特权注入失败自动切无障碍备用；连点页新增「测试点击」自检（真点屏幕中心并显示结果/报错）和去超级用户中心开启特权服务入口。
- 含 v10.24 闪电型拼接开屏与 v10.23 浅色原生主题、HP 皇冠图标。

## 打开方式
Android Studio 打开本目录（HuaPu工具），等 Gradle 同步完即可运行。
需要 JDK 17、Android SDK Platform 34、Build-Tools 34。

## 结构
- `app/src/main/java/com/muse/huapu/rootcheck/` 全部 Java 源码（纯原生 Java，无 WebView 页面）
- `app/src/main/AndroidManifest.xml`
- `app/src/main/res/` 图标资源
- `app/src/main/assets/usr.zip` 内置工具环境（Python/curl/git/adb 等，首次打开自动解压，约 58MB）
- `app/libs/` Shizuku API 13.1.5 本地 jar；`app/libs/mlkit/` ML Kit 端侧 OCR（bundled 模型，arm64）
- `tools/make_usr.py` 工具环境打包脚本
- `STATE.md` 版本演进记录

## 依赖
- Shizuku API 13.1.5：`dev.rikka.shizuku:api` / `provider`（本地 jar 已附，也可换 Maven 坐标，见 app/build.gradle 注释）
- ML Kit 文字识别 bundled（Latin+中文）及 AndroidX 基础库，本地 jar 已附

## 注意
- `targetSdk 28` 是故意保留的：Android 10+ 禁止高 target 应用从数据目录执行二进制，
  内置工具环境需要它（与 Termux 本身一致）。不要随手改高。
- 包里不含签名 keystore 和密码。自己打包时在 Android Studio 里新建签名；
  新签名装不上旧版覆盖（签名不同），需先卸载旧版。
- 原工程用手工链 aapt2+javac+d8 构建，本 Gradle 工程以 v3.8 为基础，v4.0 增加原生三框架模块适配，v5.0 增加超级用户中心入口与设备应用清单。


## v4.0 模块系统
- 新增 `FrameworkModuleManager`：通过 `su -c` 分别调用 Magisk `magisk --install-module`、KernelSU `ksud module install`、APatch `apd module install`。
- 原生模块列表读取 `/data/adb/modules/*/module.prop`，显示启用、停用和待重启卸载状态。
- 启停/卸载分别走各框架命令；Magisk 使用其标准 `disable` / `remove` 标记文件。
- 保留旧版 HuaPu 私有 Shell 模块，独立展示，避免误称为 Magisk/KernelSU/APatch 原生模块。
- 原生模块安装需要 Root 管理器弹窗授权；未知 ZIP 可能造成启动故障，安装前应备份。
- APatch 本次适配的是 AndroidPatch Module（APM）ZIP；KernelPatch Module（KPM）是不同类型，不包含在 APM 列表/安装流程中。


## v5.0 超级用户中心

- 首页新增「超级用户中心」入口。
- 显示已安装的 Magisk、KernelSU、KernelSU Next、APatch 管理器版本，并可打开对应官方管理器。
- 可检查 HuaPu 自身的 `su -c id` 结果；检测结果只代表 HuaPu 自身授权。
- 展示本机第三方应用名称、包名和 UID，点击可进入 Android 系统应用信息页。
- 不读取或修改框架私有授权数据库，不伪造其他应用的 Root 授权状态。
- Magisk 31.1、KernelSU、APatch 的第三方授权控制目前仍由各自官方管理器负责；HuaPu 当前不具备替代官方管理器的签名/JNI/内核接口。
## 打赏支持

工具不易，觉得有用就支持一下吧 ❤️
微信 / 支付宝扫码都可以，金额随意。收款码在 App 首页「打赏支持」里。

## 仓库说明

- 源码仓库：https://github.com/qwz385/huapu-tools
- 内置工具环境 `app/src/main/assets/usr.zip`（约 58MB）超过 GitHub 单文件限制，未放进仓库；APK 成品里有，源码构建前需自行放回该文件（打包脚本 `tools/make_usr.py`）。

## v10.20 内置 HuaPu AI 本地小模型
- 主页「智能」分组新增 HuaPu AI 入口：本地小模型离线聊天，权重 `app/src/main/assets/model.bin`（约 103 万参数）内置在软件里，不用下载、不用联网、不用填 Key。
- 只支持本地小模型；连接熊大/外部模型/操控等模式不进 root 版。算式真计算，没学过的如实说没学会。

## v10.21 本地模型不乱答 + 方程真解
- 内置小模型加已教问题门控（assets/qa.tsv 352 条）：没学过的问题如实说没学会，不再乱生成；已教问题保准。
- 一元一次方程真解（如 2x+3=7 → x=2），算式日期不误算、除零有提示。

## v10.22 改名 HuaPu工具 + 悬浮翻译 + 自动连点器
- 软件正式改名「HuaPu工具」（原 HuaPu root）：桌面名、主页、通知、GitHub 仓库（huapu-tools）、官网全改名；包名和同签名不变，覆盖升级，工具环境不用重下。图标换粉花+扳手。
- 🌐 悬浮翻译：主页「工具」打开悬浮球，拖到边上贴边；点球展开玻璃面板，点「读屏翻译」才读当前屏幕主要文字、自动识别语言翻译（英/日/韩/法/德/西/俄/阿拉伯等 14 种目标语言），也可粘贴/输入翻译。只在点按时翻译，不后台乱译；原文译文对照，失败如实报错。
- ◎ 自动连点器：主页「工具」打开，选间隔（100/200/500/1000ms 或自定义）和次数（无限/指定），把 ◎ 标记拖到位置，点「开始连点」才点；暂停立刻停，锁屏/切回本软件自动暂停，最快 50ms 防卡死。和悬浮翻译可同时开。
- 原生玻璃观感：软件本来就是纯原生 Java，这版加 Material 涟漪、页面切换动画、状态栏配色；卡片/悬浮面板半透明毛玻璃+高光描边，安卓 12+ 真背景模糊，低版本半透明渐变模拟。
