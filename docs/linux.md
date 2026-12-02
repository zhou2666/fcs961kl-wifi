# Linux 驱动与移植

## 来源和范围

`software/drivers/aic8800/` 从此前准备的 `wifi_sdio_inputs.tar.gz` 中按原文件逐字节提取，保留版权和许可注释。官方出厂 PetaLinux 包另含 `project-spec/meta-user/recipes-kernel/linux/linux-xlnx/002_aic8800.patch`，作为原始参考保存在本地附件中。两者并非必然字节一致；本次没有将它们冒充为同一个版本。

该源码包含 AIC BSP、Wi-Fi 功能驱动及蓝牙相关文件。本板主要使用 SDIO Wi-Fi，不表示所有芯片型号、蓝牙或所有内核版本均已验证。

## 构建流程

1. 准备目标板实际使用的 Linux 内核源码、配置和交叉编译工具链。历史环境为 Zynq-7000、ARM 32 位、Linux 4.9、PetaLinux 2017.4；不要直接套用 ZynqMP 的配置。
2. 准备把 `software/drivers/aic8800/` 集成到内核；先完成下一步补丁，再复制到内核的 `drivers/net/wireless/aic8800/`。
3. 在仓库的 `software/drivers/aic8800/` 目录执行 `patch --dry-run -p1 < ../../patches/linux49-zynq-sdio.patch`，确认能应用后再用 `patch -p1 < ../../patches/linux49-zynq-sdio.patch` 应用补丁。补丁修正编译参数中的 Unicode 连字符、关闭不使用的蓝牙休眠驱动、补充 Kconfig 依赖，并关闭原有 Ubuntu 平台选项。这些来自历史移植脚本，本次只核对补丁上下文，没有重新编译。
4. 将已应用补丁的驱动目录复制到内核的 `drivers/net/wireless/aic8800/`。在父级 `drivers/net/wireless/Kconfig` 增加 `source "drivers/net/wireless/aic8800/Kconfig"`；在父级 Makefile 增加 `obj-$(CONFIG_AIC_WLAN_SUPPORT) += aic8800/`，已有条目不重复添加。
5. 通过内核配置界面合并 `software/config/aic8800-linux49.config`。配置片段仅供历史环境参考，并非完整内核 `.config`。
6. 用目标工程的正式构建流程编译内核和模块，安装由同一次构建生成的模块。历史记录中 `aic8800_bsp.ko`、`aic8800_fdrv.ko` 已成功生成；本次整理没有重新编译。
7. 从模块供应商获取与芯片版本配套的固件。源码 Kconfig 默认固件目录为 `/vendor/etc/firmware`，部署前以实际配置为准。固件的再分发许可与驱动源码分别确认。

## 运行前提

PL 位流必须实际提供对应 SDIO/使能引脚，设备树必须匹配控制器、GPIO 编号、有效电平、电源时序和板级电压。仅放入 `.ko` 文件不能使未枚举成功的 SDIO 设备正常工作。

先确认 `uname -r`、模块 vermagic、依赖关系与固件路径，然后使用系统的模块管理方式加载 BSP 和功能驱动。内核版本字符串相同也不保证 ABI 兼容。不要把本地附件中的旧 `.ko` 直接用于新内核。

## 最小调试记录

```sh
uname -a
dmesg | grep -Ei 'mmc|sdio|aic|firmware'
ls /sys/bus/sdio/devices/
lsmod
ip link
```

记录从上电到加载驱动的完整日志。`-84` 这一条日志不足以确定故障根因。当前未完成新板 Wi-Fi 扫描、连接、吞吐量及稳定性验证。


## 公开包中的固件排除

发布检查发现 `aic8800_bsp/aicwf_firmware_array.c` 内嵌固件字节数组，未发现该文件中的明确再分发许可声明。公开包排除此文件，原始材料保留在本地。若启用依赖此文件的内嵌固件构建选项，需要先从有授权的渠道取得对应文件；本次没有修改驱动算法或构建默认选项。
