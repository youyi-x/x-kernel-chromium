# x-kernel Chromium Runtime

[简体中文](README.zh-CN.md) · [Architecture](docs/architecture.en.md)

Run and benchmark Chromium 142 on AArch64 x-kernel. The project combines a QEMU launcher, an Xorg/JWM guest session, and a harness for browser startup, rendering, and memory measurements. [openKylin x-kernel](https://gitee.com/openkylin/x-kernel)

## Quick start on ARM64 Linux

The T26 benchmark bundle requires `qemu-system-aarch64`, read and write access to `/dev/kvm`, Python 3.8 or newer, and Pillow. The commands below verify the downloaded bundle before launching the benchmark.

```sh
curl -fLO https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/t26-watchdog-off-v2-kvm.tar.gz
curl -fLO https://github.com/youyi-x/x-kernel-chromium/releases/download/t26-watchdog-off-v2/t26-watchdog-off-v2-kvm.tar.gz.sha256
sha256sum -c t26-watchdog-off-v2-kvm.tar.gz.sha256
tar -xzf t26-watchdog-off-v2-kvm.tar.gz
cd finals-t25
sh run.sh --accel kvm --fast-2d --check-only
sh run.sh --accel kvm --fast-2d
```

Fast2D is tuned for the supplied 2D workload. Omit `--fast-2d` for the general-purpose Standard configuration. The runtime also supports QEMU TCG, including cross-architecture runs on x86-64 Linux or Windows. [Linux and TCG instructions](submission/local-finals-t23/LINUX.md) · [Windows PowerShell and package instructions](submission/local-finals-t23/README.md)

For the full runtime and graphical launcher, use the split ZIP and download script from the release page. [T26 Watchdog Off v2 release](https://github.com/youyi-x/x-kernel-chromium/releases/tag/t26-watchdog-off-v2)

## Published ARM64 KVM results

All seven T26 runs passed all 11 checks. These are the minimum and maximum values observed in that batch.

| Metric | Fast2D, 5 runs | Standard, 2 runs |
| --- | ---: | ---: |
| First frame | 6.240–7.512 s | 7.108–7.687 s |
| Page load | 449.8–485.2 ms | 910.0–931.4 ms |
| Renderer creation | 5.642–7.011 s | 6.470–7.121 s |
| Peak Chromium process-tree PSS | 390.86–392.39 MiB | 391.03–391.80 MiB |

The evidence includes per-run results and asset checksums. The source directory `submission/local-finals-t23` and the archive directory `finals-t25` retain their historical names. [T26 comparison data](submission/local-finals-t23/evidence/t26-watchdog-off-v2/comparison.json)

## Architecture and source

The host harness checks the QEMU configuration, starts the x-kernel guest, and combines host frame capture with guest browser and memory evidence. The architecture guide explains the launch path and how these observations become a test verdict. [Architecture in English](docs/architecture.en.md) · [Kernel patches](patches/README.md) · [Kernel build guide](docs/building.md)

See the license and notice files for upstream attribution and license terms. [Apache-2.0](LICENSE) · [Third-party notices](NOTICE) · [Kernel license](kernel/LICENSE)
