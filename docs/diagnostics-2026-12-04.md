# Diagnostics 2026-12-04 — Mi 8 / Sunnypilot 2026 / red panda

Environment: Xiaomi Mi 8 (dipper), Sunnypilot 2026.003.000, no factory camera/ASCM,
comma-style 26-pin harness (custom), red panda (H7, serial <red-panda-serial>),
panda firmware flashed from the image (`panda/board/obj/panda_h7.bin.signed`, reports `DEV-unknown-RELEASE`).

Wiring note: pin 4 = green (CAN0_H), pin 6 = white (CAN0_L); pins 22/24 also receive the same bus.
Both bus 0 and bus 2 deliver identical frames in this setup.

---

## A. pandad CAN forwarding stops (canBusMissing)

### Symptom
`selfdriveState.alertType = canBusMissing/permanent`, text "CAN Bus Disconnected: Likely Faulty Cable".
`carState.canValid=False`, `carState.canTimeout=True`.

### Evidence
Direct panda read while comma stopped (3 s):

```
direct read frames: 19281  buses: {0: 9668, 2: 9613}
```

Same moment, `can` service via msgq (5 s):

```
updates: 499 frames: 0 srcs: {} unique ids: 0 valid: False
```

card logs:

```
CANParser: 0x1e5 PSCMSteeringAngle not valid (timeout or missing)
CANParser: 0x348 EBCMWheelSpdFront not valid (timeout or missing)
... (all PT messages invalid)
```

panda health while pandad running:

```
rxBufferOverflow = 6722   (frames arriving at panda, not drained)
harnessStatus = normal, faults = []
```

### Recovery pattern
`sudo systemctl restart comma` (or USB reset + restart) makes `can` flow again for roughly 1 minute
(~25k frames / 5 s, 116 unique IDs), then it stops again. Killing only the pandad child did not recover it.
After USB reset attempt failed (`/dev/bus/usb/001/002` renumbered), a plain comma restart restored flow briefly.

---

## B. camerad aborts while onroad (CPU affinity assertion)

### Symptom
UI: "sunnypilot 不可用 / 等待开始"; camera picture missing; manager restarts camerad repeatedly.

### Evidence
`/data/mi8-bringup/camera-recovery/camerad.log`:

```
camerad: openpilot/system/camerad/main.cc:11: int main(int, char**):
Assertion `ret == 0 || Params().getBool("IsOffroad")' failed.
restarting camerad, pid ...: process exited (-6)
```

Source (`openpilot/system/camerad/main.cc`):

```cpp
int ret = util::set_core_affinity({6});
assert(ret == 0 || Params().getBool("IsOffroad"));
```

`set_core_affinity` uses `sched_setaffinity(gettid(), ...)` (common/util.cc:50).
Observation: some launch contexts on this device restrict the affinity mask to CPUs 0-3;
binding to CPU 6 fails with EINVAL:

```
current affine: [0, 1, 2, 3]
set cpu6 fail: OSError [Errno 22] Invalid argument
```

When `IsOffroad=0` the assertion aborts the process. Starting camerad while `IsOffroad=1` runs fine
(camera init logs appear; only a worker affinity warning is printed).

### Local workaround applied (not a requested change)
LD_PRELOAD shim that returns success for `sched_setaffinity` inside camerad only.

---

## C. kgsl GPU IOMMU fault (UCHE)

### Evidence
`dmesg`:

```
[  414.236138] kgsl kgsl-3d0: |kgsl_iommu_fault_handler| FAULTING BLOCK: UCHE
[  414.236145] kgsl kgsl-3d0: ---- nearby memory ----
[  414.236155] kgsl kgsl-3d0: *EMPTY*
[  414.236160] kgsl kgsl-3d0:  <- fault @ 01EB2A80
```

UI shows a GPU warning indicator ("GPU !").
GPU thermal zones at the time: 63-67 C.

---

## Local modifications present on the device (state, for reference)
- `opendbc_repo/opendbc/car/gm/carstate.py`: cam parser messages (`ASCMLKASteeringCmd`,
  `ASCMActiveCruiseControlStatus`, `AEBCmd`) added with `freq=nan` so cam parser does not stay invalid
  on a car without camera/ASCM.
- `/usr/local/lib/mi8/libmi8-camerad-affinity.so` + LD_PRELOAD entry in
  `/usr/local/lib/mi8/mi8-launch-profile.py`: camerad affinity shim (section B).
- panda firmware flashed with the image's signed H7 binary.
