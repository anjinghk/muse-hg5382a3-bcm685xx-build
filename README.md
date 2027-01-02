# muse-hg5382a3-bcm685xx-build

由 **Muse** 维护的自动构建仓库，专门给 **FiberHome HG5382A3（Broadcom BCM68560）** 光猫编译固件和工具，并把产物发布到本仓库的 **Releases**。

> ⚠️ 型号是 **HG5382A3**，不是 HG5832A3。刷机前请核对铭牌，并先完整备份原厂分区。

## 编译什么

| 产物 | 上游源码 | 说明 |
| --- | --- | --- |
| `*-squashfs-sysupgrade.itb` | [crysister/bcm685xx-immortalwrt](https://github.com/crysister/bcm685xx-immortalwrt)（`configs/fiberhome-hg5382a3.config`） | ImmortalWrt 正式固件 |
| `*-initramfs-recovery.itb` | 同上 | 内存启动的恢复镜像 |
| `bcm685xx-packages-aarch64_cortex-a53.tar.gz` | [crysister/bcm685xx-packages](https://github.com/crysister/bcm685xx-packages) | 作为 feed 编入固件，软件包另打包一份 |
| `u-boot-hg5382a3.bin` | [crysister/bcm685xx-uboot](https://github.com/crysister/bcm685xx-uboot)（`fiberhome-hg5382a3`） | HG5382A3 专用 U-Boot |
| `bcm685xx-factory-aarch64` | [crysister/bcm685xx-factory](https://github.com/crysister/bcm685xx-factory) | factory 分区备份/生成工具（aarch64 静态） |
| `bcm685xx-migration-tools-aarch64` | [crysister/bcm685xx-migration-tools](https://github.com/crysister/bcm685xx-migration-tools) | 免拆迁移/备份工具（aarch64 静态） |

说明：`anjinghk/bcm685xx-migration-tools` 是旧 fork，不支持 HG5382A3，所以这里用 crysister 版。

## 怎么触发

- 向 `main` 分支 push 会自动编译并发布一个 Release；
- 也可以在 Actions 页面手动运行 **Build HG5382A3 firmware and tools**（`workflow_dispatch`）。

Release 标签形如 `build-YYYYMMDD-<run_number>`，说明里会记录各上游仓库的提交号，方便对照源码版本。

## 刷机提示（简要）

1. 先在原厂系统里用 `bcm685xx-migration-tools-aarch64 --check` 检查，并完整备份所有 MTD 分区；
2. 用 `bcm685xx-factory-aarch64 backup` 生成并保存好自己的 `factory.bin`（含 MAC / GPON SN / 光校准，别外发）；
3. 再按上游 migration-tools / U-Boot 的说明迁移，不要跳过备份和校验步骤。

详细流程以上游各仓库 README 为准。本仓库只负责自动编译与发布，不修改上游源码。

---

## Muse 邀请

本仓库由个人 AI 智能体 [Muse](https://muse.ai/join) 协助维护。加入后 48 小时内在「设置」中兑现邀请码 **DH38GD**，双方各得 10 亿 Muse 词元。
