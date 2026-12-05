# Stability report — Xiaomi Mi 8 AGNOS port

Generated: 2026-11-29 (CST)
Device: Xiaomi Mi 8 (dipper), serial `<redacted>`
OS: AGNOS / Ubuntu 24.04.5 LTS, kernel `4.9.200-perf-gf05bedf34f99-dirty`
openpilot: Sunnypilot 2026.003.000 (master-dev)
Mode: `/TICI` + `/AGNOS`, platform `CHEVROLET_SILVERADO`

## Symptom

- Screen freezes, SSH times out (whole system hang).
- Only long-press power (10 s) recovers.

## Evidence (pstore / ramoops)

File: `/sys/fs/pstore/dmesg-ramoops-0`

```
Process kgsl_worker_thr (pid: 252)
[<ffffff800878e5f8>] adreno_dispatcher_work+0x9a0/0xb60
[<ffffff80080cbbb0>] kthread_worker_fn+0xa8/0x188
[<ffffff80080cbad8>] kthread+0xf8/0x100
[<ffffff8008083180>] ret_from_fork+0x10/0x50
---[ end trace 0b1a6303bf0f3dab ]---
```

Followed by:

```
arm-smmu 5040000.arm,smmu-kgsl: TLBSYNC timeout!  (repeated)
ufshcd-qcom 1d84000.ufshc: dme-set: attr-id 0x1583 val 0x1 failed
```

Also observed in a stress test:

```
kgsl kgsl-3d0: GMU failed to move to ACTIVE state: 0x3
```

## Analysis

- Crash is a kernel oops inside the Adreno kgsl dispatcher worker.
- Accompanied by SMMU (kgsl) TLBSYNC timeouts.
- Correlates with GPU load (tinygrad/OpenCL model inference, camera/UI rendering); idle for 8.5 h did not reproduce.
