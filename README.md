## 华为MateBook D2018款黑苹果EFI


### 2026.12.18
##### 更新为当前可用的 OpenCore EFI，适配 macOS Ventura 13.7.8（Build 22H730）
##### 无线/蓝牙驱动切换为博通（Broadcom）方案，kext 更新至 Lilu 1.6.8、VirtualSMC 1.3.3、AppleALC 1.9.1、WhateverGreen 1.6.7 等
##### 注意：当前 EFI 不再包含原装 Intel 无线网卡的 AirportItlwm/IntelBluetoothFirmware；仍使用原装 Intel 网卡时请使用旧版 EFI 或自行替换驱动

### 2021.10.27
##### 支持OTA 11.6.1 -> 12.0.1
##### openCore 升级到0.7.4 release
##### 蓝牙驱动按照 https://github.com/OpenIntelWireless/IntelBluetoothFirmware/issues/347 做了修改，成功驱动，支持4.x设备(只测试了鼠标)。
##### 已知问题
1. 蓝牙信号不太稳定
2. 手动关闭蓝牙开关后无法打开，需重启

### 2021.10.7
##### 支持OTA 11.1 -> 11.6.1

### 2021.9.24
##### openCore升级到0.7.3 release
##### kext驱动更新

### 更早

#### 支持big sur 11.0.1(20B29) OTA升级及全新安装

#### 支持11.0.1升级11.1(20C69)OTA升级

#### OpenCore Version: 0.6.4

#### 问题

最新EFI存在白苹果及登录界面闪屏1-2次的问题，应该是显卡缓冲帧的问题，请谨慎使用，

其他驱动可能存在些小问题，应该不太影响日常使用，不过因人而异，详见issues

#### 配置(全部原装，无需更换配件)

| 描述     | 详情                           |
| -------- | ------------------------------ |
| 电脑型号 | 华为MateBook D2018             |
| 处理器   | 英特尔酷睿i7-8550U处理器       |
| 内存     | 16 GB 2400 MHz DDR4            |
| 硬盘     | LITEON CV8-8E256 SATA          |
| 显卡     | Intel UHD Graphics 620 2048 MB |
| 声卡     | Realtek ALC256                 |
| 无线网卡 | Broadcom 博通无线/蓝牙网卡（当前 EFI；旧版 EFI 为 Intel Wireless 8265 / 8275） |



#### BIOS修改

机器采用系微(insyde)bios，使用常规的setup_var修改失败。H2O VUE系列工具(H2OUVE-W-GUIx64.exe,   解压InsydeH2OUVE.zip)可成功修改，全程可在PE下进行。工具使用教程请自行搜索

|          | 偏移量 | 修改值                  | BIOS修改节点 |
| :------- | :----- | :---------------------- | ------------ |
| CFG Lock | 0x3C   | 0X0: 关闭     0x1: 打开 | cpusetup     |
| DVMT     | 0XDF   | 0x2: 64M                | sasetup      |



*cfg lock关闭后可启用原生电源管理。ps: 目前没感觉出来差别*

*dvmt调整至64M及以上，以支持外接4K及以上显示器。不过因为设备只有HDMI 1.4的接口，最高只支持到4K@30hz*

