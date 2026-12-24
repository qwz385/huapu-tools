# HuaPu工具 — Android Studio 源码工程

版本 v10.50，包名 `com.muse.huapu.rootcheck`。
APK：HuaPu-gongju_v10.50.apk（MD5：88abc39e5c9a5bdaa698a4111029bd9f）。
源码（不含 libs）：HuaPu-gongju-v10.50-source-nolibs.zip。
官网：https://huapuroot.us.ci/ ，Release：https://github.com/qwz385/huapu-tools/releases/tag/v10.50

## v10.50
- 真 PTY 终端。
- AI 接口搬到小模型页：加号选模型、管理接口；可发送图片、视频、文件，支持相册网格与拍照；自动获取模型列表，失败时可点选或手动填写模型名；局域网任意网段可用。
- 更多工具页大扩充：固件检索、boot 头解析、Root 文件、局域网端口扫描、HTTP/FTP 服务器、硬件自检、自动化、图片视频工具、剪贴板、商店批量升级。
- 手表安全模式。
- 多轮 DSH 修复。

## v10.44
- 小模型可远程更新：HuaPu AI 页新增「更新小模型」，点一下从官网查新版（huapu-model-version.json），比当前新才下载权重+知识库，MD5 校验并试加载通过才切换，失败如实报错不假成功；显示当前版本/已教条数/参数和下载进度。启动优先用下载的新模型，损坏自动回退内置。以后小模型每日训练不用再发安装包。
- 内置小模型换最新 v4.5（已教 1093 条，含刷机/fastboot 知识），装上立刻会答「线刷是什么」。
- 手表小屏冷启动：按屏幕高度识别手表尺寸，跳过开屏动画和自动检查更新，减轻安卓 9 手表打开闪退（真机待验）。

## v10.43
- 线刷安全：oem unlock/lock/edl 等危险命令必弹确认；vbmeta 防回滚指数偏移修正；Pixel 半截脚本自动展开嵌套 image 包成完整队列、展开不了拒绝刷；连接后自动读齐 getvar、分区大小未知明确提示；两个刷机页不再抢同一 USB；刷前 SHA-256 校验（包里有 .sha256 就比对）、A/B 槽位选择（自动/当前/_a/_b/双槽）、日志进度可导出、reboot fastboot 后自动重连。Odin/MTK/EDL 仍不支持，界面写明。
- 转换器：zip 越界绕过堵死、加密 zip 明确提示解不了、HEIC/大图采样防内存爆、转换前大小空间预估、失败可一键重试；基础环境没有 ffmpeg，转换器页可单独下 ffmpeg 视频包（约 94MB，不用重下整个环境）；PDF/Office 如实不支持。
- 数据安全：应用数据恢复先预检 tar 路径、恢复前自动备份当前数据、tar 失败不再被掩盖；备份可密码加密（AES-GCM）、可设定时备份；迁移包临时文件清理。
