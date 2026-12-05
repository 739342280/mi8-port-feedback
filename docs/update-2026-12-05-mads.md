# 2026-12-05 更新：MADS 行为验证与车型配置结论

## 一、车型配置问题（Silverado 定速巡航）

- 车辆：Chevrolet Silverado 1500 2020-21，原厂**定速巡航（无 ACC）**
- 新版 sunnypilot 要求 pcmCruise 车收到摄像头自适应巡航状态（0x370/880），
  否则触发 `wrongCruiseMode`（USER_DISABLE + NO_ENTRY）拒绝激活
- opendbc 的 NON_ACC 豁免平台列表不含 Silverado
- 旧版商家配置（dragonpilot/carrot 2024）没有严格拦截，因此旧设备可正常横向控制

临时方案（已验证）：Silverado 增加 NON_ACC 开关（参数文件存在时生效），
速度改从 PT 总线 `ECMCruiseControl` 读取，不做 nonAdaptive 判定，
safetyParam |= NON_ACC|HW_CAM，仅横向控制。

## 二、MADS 行为（复现用户旧体验）

参数组合：
```
Mads = 1
MadsUnifiedEngagementMode = 1
MadsSteeringMode = 0        # Remain Active（刹车时横向保持）
MadsMainCruiseAllowed = 1
```

台架验证结果：
- 巡航 ON → 横向激活（enabled, latActive=True）
- 刹车 → 纵向 disabled，横向保持 True（Remain Active）
- 油门 → 横向保持
- 模拟熄火重启两次 → 巡航 ON 后横向均能再次激活
- **巡航主键 OFF → lkasDisable（横向关闭）**
- **巡航主键重新 ON → lkasEnable（横向恢复）**

源码依据（sunnypilot `mads.py`）：
GM 无独立 LKAS 按钮时，MADS 使用主巡航键：
- `CS.cruiseState.available` 上升沿 → lkasEnable
- `CS.cruiseState.available` 下降沿 → lkasDisable

## 三、台架仿真完善

- 轻量 CAN 回放（预序列化 + 时间窗合并），假 pandad CPU 由 ~98% 降至 ~10%
- 动态假 PSCM 反馈：方向盘角跟随期望曲率、扭矩回传跟随指令
- 车速缓慢变化（20→60→20 km/h），转向超控/油门/刹车/取消键行为可注入测试
- 相机官方压力测试：三路 20fps、模型 20fps（p50 26.9ms）
- panda safety 离线测试：GM `test_gm` 538 项全部通过（含 NON_ACC 路径）

## 四、待实车验证

- 红熊（panda）返修后：safety 放行、PSCM 真实执行、22/24 控制线束
- 实车 CAN 确认 `ASCMActiveCruiseControlStatus`（0x370）是否存在
- 实车相机 fps / CAM_SYNC 稳定性（曾 9.5fps/45% 丢帧）
- MADS 手感与旧设备一致性
