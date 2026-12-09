# 荣耀 50 SE (JLH-AN00) LineageOS 21 / Android 14-Release

> 个人兴趣作品，非官方。作者非专业开发者，部分功能服务与实现由AI辅助生成，刷机有风险，请先阅读下面的「免责声明」。

## 这是什么
- 机型：荣耀 50 SE（JLH-AN00，MT6877）
- 系统：LineageOS 21（Android 14），user 版，当前版本 r28
- 只替换系统层，沿用原厂 Magic UI 6.1.0.175 的内核和驱动（包内含原厂未修补的 vendor、odm、boot、dtbo）。
- 已内置谷歌服务和常用谷歌应用（Play 商店、Play 服务、谷歌拨号/联系人/信息/键盘/日历/时钟/计算器/相册/文件、WebView 等）。
- 刷机包同时包含橙狐（OrangeFox）恢复，会写入 recovery_ramdisk_a。

## r28 更新内容
- 新增充电限制：设置里出现「充电控制」，可设置充电上限，到达后停止充电。
- 5G 通话（VoNR）默认开启，不需要手动设置，恢复出厂后依然有效。
- 电池使用情况：换用荣耀原厂功耗参数，设置里可以按应用、按系统查看耗电，屏幕使用时间恢复显示（刷机后需要积累几个小时的数据，页面才会出现图表）。

## 已测试正常（作者的一台手机，中国联通 SIM 卡）
Wi‑Fi（含 5GHz 热点，仅测试是否能开启，未测试速度）、蓝牙、相机、指纹、120Hz、双击亮屏、VPN、VoLTE 通话、5G 数据（自动模式）、5G 通话（VoNR，仅测试联通卡）、充电限制、电池使用情况、Play 商店下载、闹钟。

## 已知问题
- 其他运营商的 5G 通话（VoNR）未测试。
- 「SIM 状态」里的语音网络类型、5G 频段显示为「未知」，仅显示问题，不影响使用。
- 不支持人脸解锁。
- 部分音乐软件在媒体卡片上的歌词不会滚动。
- 设置里「电池使用情况」的每小时记录偶有缺失，不影响耗电统计。
- 为兼容原厂背光驱动，系统里有一个自定义的 SELinux 域被设为宽容模式，这是一个安全上的折中。
- 未解锁 Bootloader 的手机不能用，也不保证通过 Play 完整性检测。
- 其他尚未发现的问题，欢迎反馈，但不保证修复。也不保证未来的更新

## 刷入条件（不满足脚本会直接中止，不会写入任何分区）
1. 已解锁 Bootloader，机型 JLH-AN00，当前槽位 A。
2. system_a 分区容量已是 3581935616 字节（或 3202322432），脚本不会替你改分区。
3. 建议当前固件是原厂 6.1.0.175。其他版本没测试过，基带等固件不会被替换。
4. 使用橙狐或 TWRP 刷入。

## 刷入步骤
1. 先完整备份原厂分区，尤其是 persist、nvram、nvdata（里面是 IMEI 和校准数据，本包不含也不会改动它们）。
2. 进入橙狐，在「挂载」里卸载 system、vendor、odm。
3. 安装本 zip。刷入前会先校验全部文件，校验失败会中止。
4. 首次刷入请清除/格式化 Data，再重启。
5. 刷入会覆盖 boot，原来的 root 会消失，需要自己重新修补。

## 免责声明
1. 本包是个人业余作品，按现状提供，不附带任何担保。刷机可能导致无法开机、数据丢失、失去保修、部分应用（银行、游戏、支付等）无法使用，风险由你自己承担，作者不对任何损失负责。
2. 本项目与荣耀（HONOR）、谷歌（Google）、LineageOS 项目均无关联、无授权。相关名称和商标归各自所有者。
3. 包内含有第三方专有组件（谷歌应用、荣耀原厂的驱动和固件），版权归原权利人所有，仅供个人学习和研究，禁止商用和倒卖。权利人如有要求，作者会下架相关内容。
4. LineageOS 和 AOSP 的部分遵循各自的开源许可证。
5. 刷机前请自行备份并确认你了解后果。你下载并刷入，即表示接受以上条款。

---

## English (short)
Unofficial hobby build of LineageOS 21 (Android 14, user build, r28) for the HONOR 50 SE (JLH-AN00) only. Reuses stock Magic UI 6.1.0.175 kernel/vendor; includes Google apps and OrangeFox. New in r28: charge limit, VoNR (5G calls) enabled by default (tested on China Unicom only), working per-app battery usage. Requires unlocked bootloader, active slot A, an enlarged system_a, and a custom recovery. Back up your partitions first. Flash at your own risk; provided "as is" without warranty. Not affiliated with HONOR, Google or the LineageOS project; proprietary third-party components remain property of their owners and will be removed upon request. Known issues: no face unlock; "Unknown" shown for voice network type and 5G band (cosmetic).
