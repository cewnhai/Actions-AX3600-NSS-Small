# Actions-AX3600-NSS-Small

小米 AX3600 小存储版 NSS 固件云编译，给没刷大分区 MIBIB 的机器用
（rootfs 分区约 102M）。代码与大分区版
[Actions-AX3600-NSS](https://github.com/cewnhai/Actions-AX3600-NSS)
一模一样，只改插件清单并做小存储瘦身。每周四北京时间 16:00 自动编
（GitHub 定时常延后数小时），也可手动触发。

- 源码：[LiBwrt/LibWrt](https://github.com/LiBwrt/LibWrt) `25.12-nss`，
  锁定 commit（见 workflow 的 `REPO_COMMIT`，插件与 Actions 同样锁定版本，
  升级锁定需手动改 SHA 后重编验证）
- 设备：`xiaomi_ax3600-stock`（stock / custom U-Boot layout，读 MIBIB 分区表）
- NSS：ECM、PPPoE、VLAN、Bridge、2.4G/5G WiFi offload
- 插件：只留 OpenClash（内置内核）、OpenList2、ddnsto、
  文件管理器 luci-app-filemanager、任务设置 taskplan、TTYD（免密）；
  主题只留猫点饭（Argon/vantage/bootstrap 为瘦身去掉）
- 默认 LAN：`192.168.5.1`，root 空密码
- WiFi：SSID `十三幺`（2.4G + 5G，无密码），IoT 射频（QCA9887）默认关闭
- LuCI 会话超时 24 小时；默认设置只在首次开机套用，之后升级保留用户设置

## 刷机

本地网线进 U-Boot 恢复页面，刷 Release 里的
`*-xiaomi_ax3600-stock-*-factory.ubi`。不要远程刷，不要刷 expand 版
（不带 `-stock`）的 sysupgrade。刷前备份配置与 ART/bdata 分区。
之后升级用同系列 `*-sysupgrade.bin` 在 LuCI 里刷，可保留配置
（OpenClash/OpenList/ddnsto 数据与 root 密码在保留清单内）。

注意：小分区 overlay 空间有限，OpenClash 规则/节点与 OpenList 数据
别堆太多；空间不够时先清 /tmp 残留再升级。

## 瘦身清单（小存储版与大分区版的差别）

- 插件只留 OpenClash（内核保留内置）、OpenList2、ddnsto、文件管理器、
  任务设置、TTYD；主题只留猫点饭
- 去掉 IoT 射频驱动/固件（本来就禁用）、PCI 版 ath11k、10G PHY、
  磁盘工具与 ext4/f2fs/vfat 文件系统（USB 在设备定义里本来就关着）、
  cpufreq 界面、htop/nano/tcpdump/ethtool/sftp 等诊断工具
- NSS 只留数据面/ECM/WiFi/PPPoE/VLAN/网桥管理器，去掉隧道/网状/QoS
  等用不上的管理器
- squashfs 块大小 256K→1024K 提高压缩率，内核按体积优化编译
