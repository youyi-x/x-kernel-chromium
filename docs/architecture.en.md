# x-kernel Chromium Runtime Architecture

[Project README](../README.md) · [中文架构说明](architecture.md)

The runtime boots an AArch64 x-kernel guest in QEMU, starts Chromium in an Xorg/JWM session, and records evidence that the target page rendered and the browser processes behaved as expected. The T26 release includes a prebuilt guest runtime and a repeatable acceptance harness. [Release and reproduction guide](../submission/local-finals-t23/README.md)

```mermaid
flowchart LR
    H[Host launcher and verifier] -->|starts QEMU| Q[QEMU virt]
    Q -->|boots ARM64 guest| K[x-kernel]
    K -->|DRM, IPC and process interfaces| X[Xorg, JWM and Chromium]
    X -->|browser and memory observations| V[Per-run evidence]
    Q -->|QMP and serial output| V
    H -->|checks and verdict| V
```

## Layers

| Layer | Responsibility |
| --- | --- |
| Host orchestration | Selects KVM or TCG, verifies the expected assets, launches the VM with a disk snapshot, and records the requested and observed acceleration mode. |
| Guest kernel | Provides the AArch64 process and ELF-loading environment, Unix socket IPC used by Chromium, and the DRM/KMS interface used for display. |
| Guest session | Configures virtual input, starts Xorg and JWM, launches Chromium, and supplies browser identity and process memory observations. |
| Evidence and acceptance | Combines serial records, Chromium DevTools Protocol (CDP) observations, and QEMU Machine Protocol (QMP) screen capture to validate the page and record timing and memory results. |

The repository keeps the host tools, guest scripts, and kernel source separately. The kernel patch index records the source baselines. [Host tools](../host/README.md) · [Guest scripts](../guest/README.md) · [Kernel patches](../patches/README.md)

## From launch to verdict

1. The launcher checks that it has the expected kernel, disk image, and page assets. The Linux path checks the actual acceleration mode with a paused QEMU probe and records it in `preflight.json`.
2. The main VM boots using temporary disk state. The guest brings up the display and input session, launches Chromium, and emits progress records over the serial console.
3. The harness checks the target page and renderer identity against browser and guest records. QMP capture supplies visual evidence that the guest presented nonblank content.
4. The verifier checks the run's timing, the peak process-tree proportional set size (PSS) across complete memory samples, and whether QEMU shut down cleanly. It writes the acceptance result and keeps the evidence needed to investigate a failed check.

[Linux preflight and output files](../submission/local-finals-t23/LINUX.md) · [Acceptance verifier](../submission/local-finals-t23/host/verify_t22.py) · [T26 run evidence](../submission/local-finals-t23/evidence/t26-watchdog-off-v2/comparison.json)

## Comparing runs

T26's published figures come from an ARM64 Linux host running QEMU with KVM. Fast2D targets the supplied 2D workload, and Standard is the general compatibility mode. The English README reports the observed ranges for each mode. Earlier bring-up records describe a separate TCG setup, including its host-side screenshot sampling method. [T26 results](../README.md#published-arm64-kvm-results) · [Earlier TCG architecture](architecture.md)
