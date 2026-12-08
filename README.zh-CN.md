# x-kernel Chromium Runtime

[English](README.md) · [English architecture](docs/architecture.en.md)

A personal project for running and benchmarking Chromium on AArch64 x-kernel with Xorg and JWM. It includes QEMU launch tools, reproducible performance measurements, a graphical launcher, a Niri desktop demo, and an ARM64 app store.

这是 [youyi-x](https://github.com/youyi-x) 个人维护的 Chromium 运行与性能测量项目，基于 [openKylin x-kernel](https://gitee.com/openkylin/x-kernel)。支持在 ARM64 Linux 上使用 KVM 或 TCG，也可在 x86-64 Windows、Linux 上使用 TCG。本页性能数据来自麒麟 ARM64 KVM。

## T26 实测

当前发布版为 **T26 Watchdog Off v2**，包含 Crashpad 和 ext4/JBD2 日志缓冲分配回退。Fast2D 跑了 5 轮，Standard 跑了 2 轮，**7/7 轮通过，每轮 11/11 项**。下表为各模式本批实测的最小值至最大值。

| 指标 | Fast2D（5 轮） | Standard（2 轮） |
| --- | ---: | ---: |
| 首帧 | 6.240–7.512 s | 7.108–7.687 s |
| 页面加载 | 449.8–485.2 ms | 910.0–931.4 ms |
| Renderer 创建 | 5.642–7.011 s | 6.470–7.121 s |
| Chromium 进程树峰值 PSS | 390.86–392.39 MiB | 391.03–391.80 MiB |

[逐轮验收、原始指标和资源 SHA-256](submission/local-finals-t23/evidence/t26-watchdog-off-v2/comparison.json)。仓库中的 `submission/local-finals-t23` 和发布包中的 `finals-t25` 是沿用的运行目录名，这批记录对应 T26 内核。

## 下载与运行

### ARM64 KVM 跑分包

[下载跑分包（约 446 MiB）](https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/t26-watchdog-off-v2-kvm.tar.gz) · [SHA-256](https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/t26-watchdog-off-v2-kvm.tar.gz.sha256)。宿主需要 ARM64 Linux、QEMU、Python 3.8 或以上、Pillow，以及可读写的 `/dev/kvm`。

```sh
curl -fLO https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/t26-watchdog-off-v2-kvm.tar.gz
curl -fLO https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/t26-watchdog-off-v2-kvm.tar.gz.sha256
sha256sum -c t26-watchdog-off-v2-kvm.tar.gz.sha256
tar -xzf t26-watchdog-off-v2-kvm.tar.gz
cd finals-t25
sh run.sh --accel kvm --fast-2d --check-only
sh run.sh --accel kvm --fast-2d
```

使用通用兼容模式 Standard 时省略 `--fast-2d`。程序会把加速器、资源校验和测量判定写入本次输出目录。

### 完整运行版

[打开 T26 发布页](https://github.com/youyi-x/x-kernel-chromium/releases/tag/t26-watchdog-off-v2)。下载脚本会获取两个分卷，合并并校验 ZIP。解压后可通过图形启动器运行 Chromium 测试、打开 Niri 桌面或启动 ARM64 应用商店。

```sh
curl -fLO https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/download-t26-release.sh
sh download-t26-release.sh
unzip XKernel-T26-Finals-20261201-Watchdog-Off-v2.zip
cd XKernel-T26-Finals
./start-launcher.sh --tab t25
```

Windows PowerShell 的入口为 `run.ps1`。Linux 的 KVM、TCG 参数及源码目录所需的镜像和内核文件见 [运行与复现](submission/README.md)。

## 源码与许可

- [内核补丁与构建基线](patches/README.md)
- [内核构建说明](docs/building.md)
- [Apache-2.0 许可](LICENSE)、[第三方来源说明](NOTICE)及[内核许可](kernel/LICENSE)
