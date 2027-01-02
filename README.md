# 全协议 Material 3 打印机打印工具

一个面向 Android 9 及以上设备的原生 Material 3 打印/扫描工具，直连局域网打印机，支持惠普、京瓷等主流网络打印机协议。

## 当前状态

目前新版本到了 **1.0.35**，目前本人在用，晚点等新版本出了再打算开源。

本仓库先行公开 **1.0.0 到 1.0.10** 的历史版本安装包，供下载、体验和对比。

## 下载历史版本

| 版本 | 安装包 |
| --- | --- |
| 1.0.0 | [FastPrint-1.0.0-release.apk](releases/FastPrint-1.0.0-release.apk) |
| 1.0.1 | [FastPrint-1.0.1-release.apk](releases/FastPrint-1.0.1-release.apk) |
| 1.0.2 | [FastPrint-1.0.2-release.apk](releases/FastPrint-1.0.2-release.apk) |
| 1.0.3 | [FastPrint-1.0.3-release.apk](releases/FastPrint-1.0.3-release.apk) |
| 1.0.4 | [FastPrint-1.0.4-release.apk](releases/FastPrint-1.0.4-release.apk) |
| 1.0.5 | [FastPrint-1.0.5-release.apk](releases/FastPrint-1.0.5-release.apk) |
| 1.0.6 | [FastPrint-1.0.6-release.apk](releases/FastPrint-1.0.6-release.apk) |
| 1.0.7 | [FastPrint-1.0.7-release.apk](releases/FastPrint-1.0.7-release.apk) |
| 1.0.8 | [FastPrint-1.0.8-release.apk](releases/FastPrint-1.0.8-release.apk) |
| 1.0.9 | [FastPrint-1.0.9-release.apk](releases/FastPrint-1.0.9-release.apk) |
| 1.0.10 | [FastPrint-1.0.10-release.apk](releases/FastPrint-1.0.10-release.apk) |

## 主要功能

- 支持 IPP / AirPrint / Mopria 网络打印机
- 支持 RAW 9100（JetDirect）与 LPD 515（RFC 1179）通道，兼容京瓷、理光、施乐、兄弟、佳能等激光机常用协议
- mDNS 发现与同网段自动扫描（631 / 9100 / 515 / 80）
- eSCL（AirScan）扫描，支持彩色 / 灰度 / 黑白、多分辨率、PDF / JPG 保存与分享
- 墨盒余量读取（HP LEDM 与 IPP marker 信息）
- Material 3 界面，Android 9 起可用，青蓝色主题

## 开源协议

本项目使用 [MIT License](LICENSE)（最宽松、最包容的开源协议之一）。

## 初心

做这个软件的初心，是想做一个免费、好用、体积又小的打印工具：不用注册、不用付费、不塞广告，装上就能直连打印机把活干完。如果以后哪天它开始收费了，你们去别家就好——那说明那个时候我已经违背了自己的初心。
