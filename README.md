# Rokid Alien 家庭音响

让老款 Alien 的圆屏重新显示时间、动态风景和歌词。用 Mac 管理一台或两台音箱，按需接入音乐投放、相机和 AI 通话。

**R7 · Mac 试装版**　[下载安装包（123 MiB）](https://github.com/tylerliuting-cmyk/Rokid-Alien-Home/releases/download/r7/AlienPublic-R7-Mac.zip)　|　[从零安装](INSTALL.md)　|　[版本与校验](https://github.com/tylerliuting-cmyk/Rokid-Alien-Home/releases/tag/r7)　|　[更新记录](CHANGELOG.md)

> 非官方扩展，不是刷机固件。已有网络的设备不用恢复出厂。请先在一台音箱上试装，确认基本功能后再添加第二台。

## R7 新增：家庭与成员记忆

在 Mac 的「通话」里添加成员，选择本次档案。开启建议后可以说「请记住，我喜欢听爵士乐」，挂断后审核，采纳后下次生效。不会自动认人。档案保存在 Mac，不需要购买云记忆。可选 Viking 手动上传和查询，尚待实际云端验证。详见[安装指南](INSTALL.md)第 10 节。

## 开始前

| 设备 | 要求 |
|---|---|
| Mac | Apple Silicon，目标 macOS 26 或更高。临时签名、未公证，其他 Mac 兼容性待验证。|
| Alien | ROKID-R2 / RH01CW，Android 4.4，已有可用且获授权的网络调试连接。|
| 网络 | 同一可信局域网，使用期间 Mac 保持在线。不要把调试或控制端口开放到公网。|

## 第一次安装

1. 从上方下载 **AlienPublic-R7-Mac.zip**，不是 GitHub 自动生成的 Source code。核对 [SHA-256](CHANGELOG.md) 后解压，阅读 `00-请先阅读.txt`。系统阻止运行时先停下核实来源。
2. 打开 DMG，将 AlienPublic 拖到「应用程序」。按提示选择 [Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools) 中的 adb。
3. 按住音箱顶部约 6 秒查看 IP，只填第一栏。按[安装指南](INSTALL.md)连接、安装组件。替换原厂时钟会丢失其原有设置。
4. 打开 [Mac 本机控制台](http://127.0.0.1:18765/console)，先调低一档音量，再打开「时钟与屏保 → 月相」，看音箱屏幕是否确实变化。

## 选你需要的功能

| 想做什么 | 从哪里开始 | 需要注意 |
|---|---|---|
| 换表盘或动态风景 | 时钟与屏保 | 首次传输视频需等待设备确认，命中缓存后可复用。|
| 调整音量、灯光和屏幕 | 设备与灯光 | 灯光分区取决于原厂驱动。|
| 听音乐、看歌词 | 音乐与投放 | 安装播放器及 Homebrew 依赖。AirPlay、DLNA 的封面与歌词取决于音源。|
| 组建立体声 | 配置第二台音箱 | 默认主右、副左；先逐台验证出声，双机同步仍待更多实测。|
| 拍照或录像 | 相机 → 本机相册 | 需要播放器。征得同意后说「若琪，拍照」打开取景，再说一次拍照。「若琪，退出」关闭。|
| 语音或视频问答 | 通话 | [配置自己的火山引擎账号](INSTALL.md#3配置自己的火山引擎账号)，先试一分钟语音。视频按每秒最多两帧发往云端，可能收费。|
| 在不同通话间保留偏好 | 通话 → 家庭与成员记忆 | 双机共用公共档案，成员手选，访客不用家庭记忆。使用时资料会随通话发送。|
| 联动 Apple 家庭 | 智能家居 | 需要自备 Home Assistant 和 HomeKit Bridge。|

## 常见问题

**手机为什么打不开本机链接？** `127.0.0.1` 指手机自己。手机遥控默认关闭。只在可信网络开启，使用 Mac 的局域网地址；同网段其他人也可能获得控制权。

**为什么没有预设账号？** 公版不提供共享密钥。Gemini 需要用户主动授权，服务重启后重新授权。基础时钟不需要火山引擎账号。

**接通后如何结束？** 收听时可尝试说「若琪，挂断电话」，或在控制台点挂断，并确认音箱已结束通话。关闭浏览器不等于挂断。

**遇到问题？** [提交反馈](https://github.com/tylerliuting-cmyk/Rokid-Alien-Home/issues/new) 时附版本、机型、复现步骤、预期结果和实际表现。不要上传原始日志、密钥、家庭照片或设备地址。[隐私与安全](SECURITY.md)

## 鸣谢与分发

基于 [super480/Rokid-Allen-Unbricked](https://github.com/super480/Rokid-Allen-Unbricked) v0.4.3 扩展。此仓库用于试装包和使用文档交付，不含完整开发源码。[上游许可](UPSTREAM-LICENSE.txt) · [第三方说明](NOTICE.md)
