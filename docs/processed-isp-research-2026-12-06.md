# PROCESSED ISP 研究记录（2026-12-05 ～ 12-06）

> **2026-12-06 03:00 重大突破：PROCESSED 已成功出图！**
>
> 根因：IMX363 / S5K3M3 没有 color_correct_matrix，
> COLOR_CORRECT 模块系数为 0 → 整个输出被压成恒定值（表现为"黑屏/恒定帧"）。
>
> 修复：为两款传感器加入 identity CCM（对角 0x400），
> 并给 S5K3M3 补充厂商 gamma + linearization 数据。
>
> 验证结果（三相机混合模式）：
>   宽视角 PROCESSED：20.1fps，真实图像（Y 均值 ~83，范围 47~168）
>   窄视角 PROCESSED：20.1fps，真实图像（Y 均值 ~77，范围 51~161）
>   驾驶员 RAW：20.1fps
>   camerad CPU：约 82%（全 RAW 为 143%）
>   连续运行 4 分钟无重启、无 assert、温度 75°C（热区上限）
>
> 出图验证方式：visionipc 取帧（stride=1024）→ numpy → PNG，
> 图像内容为真实桌面场景（线缆/木纹/设备支架），确认非测试图。
>
> 遗留项：
>   1. CCM 为 identity（颜色不准确，需从厂商 tuning 提取真实 CCM）
>   2. 长焦借用主摄 gamma（需提取长焦自己的 tuning）
>   3. 驾驶员相机仍为 RAW（BPS 路径被 ICP 固件 SYS_ERROR 阻塞）
>   4. 内核偶发 "Bandwidth Update Failed"（不影响出图，待查）
>
> 以下为完整研究过程记录（含此前失败尝试与诊断方法）。

---

## 一、结论摘要

| 项目 | 状态 |
|---|---|
| IFE/CDM 配置被内核接受 | ✅ 已解决（原来报 Invalid command） |
| IFE 出帧（fence/帧同步） | ✅ 20fps |
| 输出有效像素 | ❌ 恒定帧（Y≈30） |
| camerad CPU（PROCESSED 双后视） | ✅ 约 3.5%（RAW 约 143%） |
| 驾驶员相机 BPS 路径 | ❌ ICP 固件 SYS_ERROR |
| 厂商 tuning LUT 提取 | ✅ 已打通（chromatix） |
| 厂商相机 HAL 提取 | ✅ 已从 Mi 8 官方 ROM 取得 |

---

## 二、关键修复（已保留在代码中）

### 1. CDM "Invalid command IRQ" 根因（关键）

- 现象：IFE 配置提交后 CDM 报 `Invalid command IRQ, Need HW reset`，
  随后 `config done completion timeout`。
- 根因：IMX363 没有 linearization_pts，`write_cont(..., {})` 生成了
  **count=0 的 REG_CONT 命令**；Mi 8 的 CDM 硬件把零长度命令判为非法。
- 修复：`cdm.cc` 的 `write_cont` 遇到空 vector 直接返回 0（不生成命令）。
- 验证：用 MI8_CDM_MAX_CMDS 逐条截断 CDM 指令流二分定位（N=16 通过，N=32 失败）。

### 2. IFE 时钟/带宽 usage_type（关键）

- comma 的 ife.h 使用 `usage_type=1（dual mode），num_rdi=4`。
- Mi 8 该配置下 IFE 时钟未生效、输出恒为黑。
- 改为 `usage_type=0（single），num_rdi=0` 后输出值发生变化（16→30），
  说明 IFE 管线开始真正参与处理（但输入仍是常量）。

### 3. CAMIF 寄存器语义（已确认）

- 用 Linux 主线 camss `camss-vfe-17x.c` 对照：
  - `0x47c`（CAMIF_CFG）= VFE_OUTPUT_EN(bit6) | BUS_OUTPUT_EN(bit7) | RAW_CROP_EN(bit22)
  - openpilot 写入 `0x004000c0` 与 camx 源码一致 ✅
  - `0xce4` = RAW_CROP_WIDTH_CFG，`0xce8` = RAW_CROP_HEIGHT_CFG，
    低 14 位 first、高 14 位 last。
- 原 ife.h 写入 `{0, 0}`（零尺寸裁剪），已修为全帧裁剪（未改变最终结果，
  但语义上必须修）。

### 4. 厂商 tuning LUT（chromatix）提取

文件：`com.qti.tuned.default.bin`（12MB，QTI Chromatix v1.1）

已解出：
- 头部 0xC4 字节；块表在 0x98（3 个块，记录 index/offset/size）：
  - 块0 1.43MB，块1 10.4MB（主摄），块2 312KB
  - 块1 起 + 块1 大小 = 块2 起；块2 起 + 块2 大小 = 文件尾 ✅
- 模块表：0xC0 起 18481 条 × 64 字节：
  `[u32 size][u32 module_id][name 32B][保留 16B][0xFFFFFFFF][u32 偏移]`
- 记录数据 = 块1起 + (偏移 - 大小)，逐条模组 ID 结尾验证通过。
- 已提取并应用：IMX363 gamma16 LUT（64 值，0..1024）。
- 已提取：linearization34 控制点（14-bit 域 float 表）。

应用厂商 gamma 后输出从 Y=16 变为 Y=30（gamma 生效），但仍恒定。

### 5. Mi 8 官方相机 HAL 提取（MIUI 12.5，Android 10）

- 线刷包：`dipper_images_V12.5.2.0.QEACNXM_...tgz`
- `vendor.img` / `system.img` 均为 Android sparse 格式，已用 Python 解包为 ext4。
- Mi 8 相机 HAL 实际是 **32 位**：
  - `/lib/hw/camera.qcom.so`（3.27MB）
  - `/lib/hw/com.qti.chi.override.so`（1.1MB）
- 反汇编确认：Mi 8 camx 的 CAMIF 寄存器写入布局与 openpilot ife.h 同构
  （0x478×2、0x488×3、0x49c×2、0xce4×2）。

---

## 三、仍未解决：IFE 输出恒定帧

### 证据

- IFE 输出帧内容逐字节恒定（Y=28~30，UV≈39.6），与曝光/LUT/位深配置无关。
- 改 gamma LUT 会改变常数值（16→30），说明模块链在运行。
- 强制曝光（gain 60/2000）不影响输出。
- linearization LUT 换多套（占位/无/厂商/缩放）都不影响。
- bits_per_pixel 10↔12 不影响。

### 判断

IFE 模块链在运行，但**输入到处理链的数据是常量**，
可能原因（按可能性排序）：

1. IFE top / 输入 mux 配置未正确选择 CSID 数据源
2. 模块使能位（0x40/0x44/0x48/0x4c 等）与 Mi 8 期望不一致
3. 各 IQ 模块默认值仍按 12bit 传感器假设（需逐项对比 camx 初始化）
4. 内核 CSID→IFE IPP 数据通路问题（需要寄存器级确认，/dev/mem 当前不可用）

### 后续可走路线

A. 从 Mi 8 的 `camera.qcom.so` 提取 IFE 初始化寄存器写入表，
   与 openpilot `ife.h` 逐项对比（推荐，已有 HAL 与 camx 源码）。
B. 内核寄存器级跟踪（需要 /dev/mem 或可调试内核）。
C. 放弃 PROCESSED，优化 RAW 路径 CPU。

---


## 六、颜色阶段进展（2026-12-06 03:05）

### 已做

1. **白平衡**：IFE DEMO WB 寄存器（0x6fc/0x700，G/B 与 R 增益，Q7 格式，
   1.0 = 128）接入 camerad 相机标定增益（imx363: R=1.928/B=1.607）。
2. **真实 CCM**：从厂商 tuning（/mnt/vendor/lib/camera/com.qti.tuned.liteon_imx363.bin
   与 liteon_s5k3m3.bin）的 `mod_cc13_cct_data` 记录中提取 3x3 矩阵（Q7 定点），
   替换原来的 identity CCM。IMX363: [1.7631,-0.7115,-0.0516;-0.1782,1.5095,-0.3313;0.06,-0.753,1.693]；
   S5K3M3 用其对应 daylight 矩阵。
3. **验证**：渲染 NV12→RGB 彩色图，两款后视相机均色彩自然（绿罐/橙盒/白线/木纹可辨），
   U/V 均值接近中性（U≈-3，V≈0.5）。

### 注意

- 早期彩色渲染一度出现"绿/紫"异常，原因是 NV12 的 UV 平面按行交错
  （每行 U0 V0 U1 V1…），最初渲染脚本按行列抽样导致误判。
- 运行期自动白平衡（AWB）已实现但默认关闭（`MI8_AWB=1` 开启）：
  当前控制器会推到增益上限且与离线统计不一致，采样口径待查；
  现阶段用"标定固定增益 + 厂商 CCM"效果已可接受。

### 剩余

- AWB 控制器修正（或改用厂商 AWB 算法/调参数据）
- 长焦（S5K3M3）目前使用主摄 gamma，需提取长焦自己的 gamma/LSC
- 驾驶员相机仍为 RAW（BPS 被 ICP 固件阻塞）
- 内核偶发 Bandwidth Update Failed 日志

## 四、当前设备改动清单（RAW 已恢复，改动保留）

| 文件 | 改动 | 对 RAW 影响 |
|---|---|---|
| `system/camerad/cameras/cdm.cc` | write_cont 空数据跳过 | 无 |
| `system/camerad/cameras/ife.h` | MI8_NO_LUT 包裹 LUT 段；CAMIF crop 全帧 | 无（RAW 不走 IFE 处理） |
| `system/camerad/cameras/spectra.cc` | clock/bw blob usage_type=0、num_rdi=0 | 无 |
| `system/camerad/sensors/imx363.cc` | 厂商 gamma LUT 数组 + linearization 占位 | 无（RAW 不用） |
| `system/camerad/cameras/hw.h` | 各相机 output_type 已恢复 ISP_RAW_OUTPUT | — |

设备当前状态：全 RAW 三相机正常出图，comma 运行中。

---

## 五、附：关键日志/工具位置

- 调试日志：`Mi8移植调试日志.md`
- 本机保留的 ROM/镜像：`/root/vendor_raw.img`、`/root/system_raw.img`
- 相机 HAL：`/root/mi8_camera.qcom.so`
- chromatix 分析脚本与数据：`/root/tuned_default.bin`（PC/本机）
- 常用测试脚本：`/tmp/vipc_save.py`、`/tmp/vipc_raw.py`、`/tmp/renew_qual.py`
