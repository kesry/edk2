# OPPO A3 / MT6771 的 UEFI（EDK2）引导

给 OPPO A3（PADT00，MediaTek MT6771 / Helio P60）提供完整可用的 UEFI 固件：开机进入 UEFI，
从 eMMC 或 microSD 卡引导 Linux。内核由 [mt6771-kernel](https://github.com/kesry/mt6771-kernel)
提供，构建流程、移植文档和发布记录在 [mt6771-ci](https://github.com/kesry/mt6771-ci)。

> 当前状态（2026-12-25）：仓库刚初始化，只有本说明；EDK2 平台包、BootShim、驱动与打包工具
> 待从旧单仓 [kesry/edk2-mt6771](https://github.com/kesry/edk2-mt6771) 迁入。项目整体规划见
> 工作区根目录的 `README.md`。

## 职责

- EDK2 平台代码（OPPO A3 / MT6771 的 DSC/FDF、平台包、驱动、BootShim）
- boot.img 打包与校验工具
- 固件构建所需的固定上游版本记录
- 不存放内核源码（在 mt6771-kernel）与项目文档（在 mt6771-ci）

## 凭据

本仓库的 GitHub 凭据保存在本目录的 `security/`（`github_token` 与 `git-credentials`，权限 600）。
`security/` 已写进 `.gitignore`，**禁止提交、禁止写进远程 URL、脚本参数或 commit message**。
`git config --local credential.helper` 指向 `security/git-credentials`，只对本仓库生效。

## 约定

- 构建产物不入库；构建放 CI / 远端构建机。
- 提交信息 `<area>: <summary>`。
- 固件会刷进真机：没有验证过的恢复路径和 boot 分区备份，不要上机。
