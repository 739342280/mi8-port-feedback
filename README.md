# Mi 8 (dipper) AGNOS + Sunnypilot port - feedback

Public issue tracker for a community port of **AGNOS + Sunnypilot 2026** to the **Xiaomi Mi 8 (dipper)**.

## Environment

- Device: Xiaomi Mi 8 (dipper), SDM845
- OS: AGNOS / Ubuntu 24.04.5, kernel 4.9.200-perf (custom)
- openpilot: Sunnypilot 2026.003.000 (master-dev)
- Hardware mode: `/TICI` + `/AGNOS`, platform forced to `CHEVROLET_SILVERADO`
- Vehicle: Chevrolet Silverado 1500 2020-21 (conventional cruise, no ACC)

## Reported issues

1. GPU (kgsl) kernel crash - full device hang - [#1](../../issues/1)
2. Poweroff turns into reboot - [#2](../../issues/2)
3. pandad stops forwarding CAN while panda still receives frames (canBusMissing) - [#4](../../issues/4)
4. camerad aborts onroad: set_core_affinity assertion - [#5](../../issues/5)
5. Silverado non-ACC: wrongCruiseMode blocks engagement on newer sunnypilot - [#7](../../issues/7)

## Docs

- [docs/update-2026-12-05.md](docs/update-2026-12-05.md) - bench verification and car config compatibility
- [docs/update-2026-12-05-mads.md](docs/update-2026-12-05-mads.md) - MADS behavior verification
- [docs/features-2026-12-05.md](docs/features-2026-12-05.md) - implemented features
- [docs/dev-log-2026-12-05.md](docs/dev-log-2026-12-05.md) - full development log
- [docs/processed-isp-research-2026-12-06.md](docs/processed-isp-research-2026-12-06.md) - PROCESSED ISP research notes (CDM fix, clock mode, chromatix LUT, current blocker)
- [docs/update-2026-12-04-evening.md](docs/update-2026-12-04-evening.md)
- [docs/stability-report.md](docs/stability-report.md)
- [docs/diagnostics-2026-12-04.md](docs/diagnostics-2026-12-04.md)

> Device serial numbers are partially redacted. No personal data included.
