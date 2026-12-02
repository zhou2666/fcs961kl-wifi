# 移远通信FCS961K-L SDIO Wi-Fi 扩展板（AX7Z100 / J33）

基于移远 FCS961K-L 模块的 SDIO Wi-Fi 扩展板设计，配套 AIC8800 Linux 驱动源码与移植记录。

- 作者：遇虾蒸椰
- 单位署名：中国科学院沈阳自动化研究所
- 硬件工程：`FCS961KL_J33_V2_4_native_redraw.eprj2`
- 整理日期：2026-12-02

## 当前状态

本仓库提供可编辑的嘉立创工程和软件移植材料。当前工程已复制并校验哈希，但本次没有在 EDA 中重新运行 DRC、检查原理图与 PCB 一致性或验证上板通信，因此不作为已经验证的生产发布。

旧手焊扩展板曾出现 `mmc1: error -84 whilst initialising SDIO card`，当时没有完成可靠 Wi-Fi 联网验证。该记录不能当作本版 PCB 的实测结论，也尚不能据此确定硬件或软件根因。

## 目录

```text
hardware/easyeda/         当前嘉立创工程
hardware/exports/         待从当前工程导出的原理图、PCB、Gerber、BOM
software/drivers/aic8800/ AIC8800 SDIO 驱动源码
software/config/         已使用过的内核配置片段
docs/                    硬件、Linux、验证状态、资料来源说明
```

## 打开设计

在嘉立创 EDA 专业版中打开 `hardware/easyeda/FCS961KL_J33_V2_4_native_redraw.eprj2`。2026-11-30 的历史导出包记录编辑器版本为 4.1.117；当前文件是否需要更高版本，以软件实际提示为准。原生数据库文件不适合直接文本合并，多人协作请避免同时修改。

生产前，应从这个工程重新导出 BOM、原理图 PDF、PCB PDF 和 Gerber，并完成 DRC、封装、电源时序、J33 插接方向与机械间隙检查。不要用较早的 `import`、`Rebuilt` 或 KiCad 版本导出物代替。

## 使用软件

见 [Linux 驱动说明](docs/linux.md)。驱动源码沿用已有 AIC8800 移植输入包，不是本项目自行编写的新驱动。针对旧 Linux 4.9/PetaLinux 2017.4 的修改、编译状态，与本版新板的上板验证状态分别记录。

## 第三方资料与许可

见 [资料来源](docs/references.md) 和 [许可范围](LICENSES.md)。移远官方 PDF、固件和旧二进制模块未放进本公开仓库目录，本地整理包另有不上传的参考附件。当前没有为原创硬件和文档指定开源许可证；公开发布前须由权利人确定许可。单位署名不表示单位已经批准发布。
