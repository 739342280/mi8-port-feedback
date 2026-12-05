# Update 2026-12-04 evening — affinity root cause + local fixes

Follow-up to [diagnostics-2026-12-04.md](diagnostics-2026-12-04.md).

## 1. card / modeld crash root cause: CPU affinity

`modeld` and `card` exited immediately (manager: `ERROR crash`, `process exited (1)`).

Traceback captured by temporarily wrapping `main()`:

```
File "sunnypilot/modeld_v2/modeld.py", line 337, in main
    config_realtime_process(7, 54)
File "openpilot/common/realtime.py", line 46, in config_realtime_process
    set_core_affinity(c)
File "openpilot/common/realtime.py", line 38, in set_core_affinity
    os.sched_setaffinity(0, cores)
OSError: [Errno 22] Invalid argument
```

Same failure mode as the camerad assertion (`set_core_affinity({6})` in `main.cc`):
pinning to CPU 6/7 fails on this device/environment with EINVAL, and openpilot treats it as fatal.

### Local workaround applied
LD_PRELOAD shim (`libmi8-camerad-affinity.so`) now:
1. calls the real `sched_setaffinity`;
2. on failure, pins the process to the CPUs it is actually allowed to use
   (`sched_getaffinity` intersection), and returns success.

Result: camerad, modeld, card, controlsd all start; `carState.vEgo` is readable
(`canValid=True`, `canTimeout=False`).

## 2. Camera sync (still open)

- Three-camera profile: repeated `CAM_SYNC error: id 6 - ioctl_result -22`,
  `IFE sync failed`, requeue/backlog -> frames dropped at source.
- Single-camera profile (`MI8_REAR_CAMERA_TEST=1`, watcher topics reduced to
  `narrowRoadCameraState`): sync errors gone, camerad stable.
- Remaining: model output ~9.5 fps, `frameDropPerc ~45%` in single-camera mode
  (model execution time ~28-31 ms).

## 3. pandad CAN stall — fixed locally

See issue #4: one libusb error permanently sets `comms_healthy = false` in
`PandaUsbHandle::check()` (`usb.cc`), after which `can_receive()` returns false
forever and pandad publishes empty `can` messages.

Local fix: NOP the 6 `comms_healthy = false` stores in the pandad binary
(backup kept on device). After the fix: 180 s at ~2440 frames/s, stable,
`canValid=True`.

## 4. Notes

- 22/24 CAN2 pins: bus2 receives identical frames to bus0 even with 22/24
  unplugged -> the red panda clone appears to bridge CAN0/CAN2 internally.
- GPU: occasional `kgsl iommu_fault_handler FAULTING BLOCK: UCHE`.
- CPU max is capped at 1.6896 GHz by `/usr/comma/comma.sh` (hardware max 2.8032 GHz).
