# OPPO A3 / MT6771 的 UEFI（EDK2）引导

给 OPPO A3 2018（PADT00，MediaTek MT6771 / Helio P60，ARMv8-A 64 位）提供 UEFI 固件：
开机进入 UEFI Shell，从 eMMC 或 microSD 卡引导 Linux。

- 内核树：[kesry/mt6771-kernel](https://github.com/kesry/mt6771-kernel)（分支 `padt00-v<版本号>`，当前 `padt00-v6.18.58`）
- 文档、脚本与 CI：[kesry/mt6771-ci](https://github.com/kesry/mt6771-ci)

> 本仓库只放 EDK2 平台代码、BootShim、对上游 EDK2 的补丁和固件打包工具；内核源码不在这里，
> 移植文档在 mt6771-ci 的 `docs/`。

## 当前状态

最后核对：**2026-12-08**（从旧单仓 `kesry/edk2-mt6771` 迁入；状态按“实机验证 / 仅编译 / 未开始”区分）。

| 项目 | 状态 | 证据 |
| --- | --- | --- |
| 编译 + 打包 | ✅ CI 通过 | 旧仓库首次全绿是 run #11（`45781982228`），产出 `A3_UEFI.fd` 7,340,032 B 与 32 MiB boot.img |
| 真机启动到 UEFI Shell | ✅ 已验证 | 自旧仓库 run #26 起屏幕可见 Shell |
| 显示 | ✅ 已验证 | Shell 与菜单正常渲染 |
| 输入（USB 键盘） | ✅ 已验证 | 旧仓库 run #122（`2ab1b44`） |
| 输入（实体按键） | ✅ 已验证 | 旧仓库 run 891，音量上/下 + 电源可在菜单选系统 |
| eMMC 读取 | ✅ 已验证 | 旧仓库 build #152，`map -r` 列出全部 47 个 GPT 分区 |
| eMMC 写入 | ❌ **桩实现** | `Mt6771MmcHostDxe` 的 `A3BlkWriteBlocks` 直接返回 `EFI_WRITE_PROTECTED` |
| USB host（xHCI + VBUS） | ✅ 已验证 | xHCI 主机栈 + BQ24196 供 5V 可用 |
| microSD（MSDC1） | ✅ 已验证 | `Mt6771SdHostDxe` 已进入默认镜像；旧仓库 #1183–#1185 实机验证 |
| UEFI CDC-ACM 串口控制台 | ⬜ 未开始 | 仅有骨架 `Mt6771UsbAcmDxe`，未进 FDF |

> 固件会刷进真机：没有验证过的恢复路径和 boot 分区备份，不要上机。

## 目录结构

```
BootShim/                     拼在 UEFI FD 前面的汇编 shim（含 LK arm64 Image 头修正）
Common/edk2/                  tianocore/edk2 子模块（固定 gitlink）
Common/edk2-platforms/        tianocore/edk2-platforms 子模块（固定 gitlink）
Patches/                      构建期给 Common/edk2 打补丁的脚本
Platform/OPPO/A3Pkg/          平台包：DSC/FDF、PlatformBuild.py、startup.nsh、
                              Blob/（DTB、ramdisk、原机 vbmeta）、Firmware/（WMT/WiFi 固件）
Silicon/MediaTek/MediaTekPkg/ 本移植的驱动：Mt6771MmcHostDxe、Mt6771SdHostDxe、
                              Mt6771UsbHostDxe、Mt6771VbusDxe、SimpleFbDxe、
                              MT6358PmicDxe、KeypadDxe 等
Silicon/MediaTek/MT8183Pkg/   实际使用的 SoC 包（a3.dsc 引入）
Silicon/MediaTek/MT6771Pkg/   其他 MT6771 相关包
Platform/*/                   基础仓库带来的参考板卡（不改动）
Tools/                        edk2 专用工具：mkbootimg-a3.py、fdt_merge.js、mkesp*.sh、
                              fetch-refind.sh、check-refind-esp.sh、a3-fv-has-module.py 等
build.sh                      构建入口（stuart / PlatformBuild.py）
```

注意：**驱动不在 `A3Pkg` 里**。`Platform/OPPO/A3Pkg` 只放平台描述与二进制 blob，
所有 MT6771 驱动都在 `Silicon/MediaTek/MediaTekPkg/` 下；`Patches/` 会在构建时改写
`Common/edk2`，所以“改动只在 A3Pkg”的说法不成立。

## WiFi 校准文件

`Platform/OPPO/A3Pkg/Firmware/` 保留原 CI 使用的 WiFi 文件：`APRDEB_WIFI`、`WIFI_NVRAM`、
`WIFI_CUSTOM`、`WMT_SOC.cfg`、`ROMv4_*`、`WIFI_RAM_CODE_6759`、`regulatory.db`、`A3_WMT.conf`。

- 为保持与旧 CI 出包一致，WiFi 校准文件（含 MAC / 国家码 / 发射功率表 / 5G 能力位）随仓库保留，
  CI 会照旧打进 kernel bundle 和 rootfs 镜像。
- 原机分区备份（`nvdata.img`、`vendor.img` 等）含 IMEI，不在本仓库，也不打进 CI 产物。
- 想换成自己手机的 WiFi 校准，按 mt6771-ci README 的“设备专属文件”教程提取自己的
  `APRDEB_WIFI` 并覆盖 rootfs 里的同名文件。

## 上游子模块

| 子模块 | 仓库 | 固定提交 |
| --- | --- | --- |
| `Common/edk2` | <https://github.com/tianocore/edk2> | `e7aac7fc137e247edad22f7ee53b9a1fba227397` |
| `Common/edk2-platforms` | <https://github.com/tianocore/edk2-platforms> | `982212662c71b6c734b7578526071d6b78da3bcc` |

首次克隆后：

```bash
git submodule update --init --recursive
```

## 构建

前置依赖（Ubuntu/Debian）：

```bash
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu python3 python3-pip \
  make git curl ca-certificates device-tree-compiler uuid-dev libssl-dev llvm clang iasl \
  mono-complete ca-certificates-mono mtools dosfstools p7zip-full
python3 -m pip install --break-system-packages edk2-pytool-extensions edk2-pytool-library pyyaml
```

```bash
./build.sh -s -t RELEASE OPPO/A3Pkg     # stuart setup/update
./build.sh -t RELEASE OPPO/A3Pkg        # 编译
```

产物：

| 路径 | 内容 |
| --- | --- |
| `Build/a3/RELEASE_CLANG38/FV/A3_UEFI.fd` | EDK2 固件 |
| `Build/boot-uefi-otg.img` | 可刷入 boot 分区的 OTG 镜像 |
| `Build/a3/.../A3Reboot.efi` 等 | rEFInd 菜单与 Shell 用的小应用 |

CI 在 mt6771-ci 的 `.github/workflows/build.yml`：该工作流会把本仓库检出到 `edk2/`，
再执行上面的构建步骤并上传 `mt6771-uefi-<run>` 与 `boot-uefi-<run>` 产物。

## 许可

BSD-2-Clause，继承自基础仓库，见 `LICENSE`。
`Silicon/MediaTek/MediaTekPkg/Drivers/Mt6771MmcHostDxe/` 为 GPL-2.0-only；
厂商代码沿用各自原始许可。
