# RM27 SLAM · map recovery research

## PDF-aligned current scope (2026-10-30)

Research source: `RM27 无人机组开发文档 (2).pdf`, SHA-256
`d4526f85248623ada0a7c64e120184c8b6838dae215593ea034ee6e8825c437e`.
The current research goal is for a UAV to identify a fixed target armor plate
through vision, then make controlled contact with a designated underside pad at a
prescribed attitude relative to the plate. The mission includes separation,
recovery of stable flight and state estimation, and visual reacquisition for
repeated contact in one sortie.
As of 2026-11-11, RK3576 is the sole active RM27 onboard platform.
M3C is retired from development and deployment; its source, data, and validation
records remain historical references. Platform acceptance requires RK3576 evidence.
M3C, MaixCAM2/MaixCDK and AXMODEL platform content, including later author
updates, is historical material (2026-11-23), not a current development or
waiting dependency. Imported sources and historical evidence stay byte-identical.
Return-to-dock and precision landing below belong to historical baselines, not the
new season's mandatory deliverables. Traditional/RL allocation remains a research
choice. Detailed algorithms/hardware tasks are scheduled separately by the user.

Component responsibility: Local-map recovery, relocalization and map-assisted fixed-base search research, which can proceed offline alongside VIO. Existing MaixCAM2 monocular code remains a baseline, not RK3576 deployment or metric-pose qualification.

The original cross-repo interface batch was synthetic/offline only. The JSONL
endpoint below retains that scope; current research work requires its own
explicit task and evidence. The root repository coordinates integration.

Integration source when in the parent checkout: [../../docs/INTEGRATION.md](../../docs/INTEGRATION.md). The local `interface_worker.py` is a JSONL test endpoint; it does not qualify the underlying estimator/controller.

## Local cross-process interface contract

Run `python -u -m interface_worker` from this repository's root using its isolated
Python environment. Input/output is one JSON object per line; stderr is diagnostic.
Envelope: `version: 1`, `source: coordinator`, increasing integer `seq`,
`input_kind: synthetic`, `kind`, and object `payload`. `kind: hello`, payload `{}`
returns actual loaded source paths and dependency versions. Replies echo kind/seq,
identify this component, and contain `ok` with payload or typed error. Other input
provenance labels are intentionally refused by this synthetic acceptance endpoint.
The application schema below is owned by this repo; JSONL is not the final vehicle bus.

`kind: localization` accepts/returns the native schema v2 `LocalizationEstimate`
through `from_dict(...).to_dict()`. Unknown monocular scale and relocalizing/invalid
states remain explicit; they are serializable but may be refused by flight adapters.
It does not run a SLAM backend, compute a map correction or claim relocalization.
Python stdlib only. Native contract: `rm27/perception/vision/localization/schema.py`.


当前研究方向是 RK3576 场景下的局部地图、失锁重定位及地图辅助基地搜索。
现有实现来自 **MaixCAM2 上的单目 SLAM** 起步基线，以下说明其历史入口与能力。
复用既有 RM27 相机标定、Stella / ORB-SLAM3 adapter、轨迹评估与板端稀疏跟踪测试。
它不是已经移植、验收完成的 SLAM APP；不包含飞控控制程序。

```bash
git clone https://github.com/shiuhou/rm27_slam.git
cd rm27_slam
```

## 从哪里开始

1. 当前 [需求](.agents/docs/SPEC.md)、[设计](.agents/docs/DESIGN.md) 与 [路线](.agents/docs/ROADMAP.md)：RK3576 局部地图／重定位方向，尚无本仓库的实板完整 SLAM／重定位验收结果。
2. [结果与边界](docs/STATUS.md)：当前未验证项与历史实测分别记录。
3. [历史 MaixCAM2 起步步骤](docs/MAIXCAM2_START.md) 和 [板端前端测速工具](tools/maixcam2/README.md)：保留原平台路线与 KLT 证据，不能作为当前 RK3576 部署步骤。
4. [历史发布交接](HANDOFF.md)、[导入来源](docs/PROVENANCE.md)、[原发布的软件验证](docs/VALIDATION.md)。

## 这次带来了什么

| 内容 | 位置 | 资格范围 |
|---|---|---|
| Python/C++ KLT 原始工具及历史数据 | `tools/maixcam2/`、`reports/2026-10-07-*/` | 稀疏跟踪，不是位姿估计/建图 |
| 便携视频 → 两种灰度原始帧 | `tools/maixcam2/prepare_gray.py` | 本地解码顺序，无曝光时间/同步证据 |
| Stella / ORB adapter、数据契约、轨迹评估 | `rm27/perception/vision/localization/` | 复用离线研究框架，需要外部后端和合格输入 |
| 原 SLAM 路线与历史报告 | `rm27/perception/vision/` | 历史快照，不是当前整机 PASS |
| 本机 OS04A10 几何标定结果 | `examples/calibration/` | 原光学配置参考，不适用于另一镜头/焦距/裁剪 |
| 克隆后可运行的软件回归 | `tests/` | 软件与合成夹具，不证明板端 SLAM 性能 |

原有共用 localization 包按字节保留，包含少量 OpenVINS 接口文件以维持完整依赖边界。
本仓库的研究入口是单目 Stella / ORB，不发布 VIO 主线的 ROS2 构建、PX4/UART 控制器或 IMU 实验。
当前 VIO 主线位于独立的 [rm27_vio](https://github.com/shiuhou/rm27_vio)，两仓库 push 不会互相同步。历史导入材料中的 `rm27_slam-vio` 名称仅作为来源保留。

## 如何理解进度

本仓库的当前边界以 [STATUS](docs/STATUS.md) 和 [HANDOFF](HANDOFF.md) 为准。
板端 KLT 的帧率是前端稀疏跟踪测量，不是完整 SLAM 后端帧率；主机数据集或合成
测试成功不证明板端实时定位、米制尺度、相机曝光时序或飞行可用性。
历史实验的原始录像与第三方后端不随 clone 分发，缺少输入时不能声称已复现。

## 主机软件测试

在独立 Python 环境安装已有研究依赖，不要覆盖板端 MaixPy/系统 OpenCV：

```bash
python3 -m venv .venv
# Linux: source .venv/bin/activate
# Windows PowerShell: .venv/Scripts/Activate.ps1
python -m pip install -r requirements.txt
python -m pytest tests -q
```

这些依赖不会安装完整 Stella/ORB 或 C++ OpenCV 开发库。
新仓库在 Windows Python 3.12 上的软件测试结果见 [VALIDATION](docs/VALIDATION.md)。
板端运行需要先核对其实际架构、镜像和依赖；本次没有访问或修改任何设备。

## 不包含什么

原始录像/图片、公开数据集、词袋、第三方源码树/二进制、SDK、虚拟环境、设备凭证、
PX4 固件/参数和完整原始实验日志均未发布。部分历史报告链接到这些外部材料，克隆不含它们。
录影可另行提供；只有拿到对应原始输入，才能重放历史实测，而不是用夹具代替它。

纯单目研究无需连接 PX4，但尺度不能自动称为米制。这里不启用 EKF、不发控制指令、
不改驱动/固件，也不把目标识别或 KLT 跟踪当作完整 SLAM。

外部算法与 SDK 的来源、许可证和固定版本见 [PROVENANCE](docs/PROVENANCE.md)。


## Shared real-camera test videos

[Shared video catalog](data/shared_vision/README.md) provides four user-supplied
real drone-camera MP4 fixtures, hashes, reported capture settings, decoding checks
and replay instructions. `data/shared_vision/` is a relative link to the shared
RM27 dataset, with one physical copy; videos are local data, not included in a
standalone clone. Keep derived test outputs separate from these inputs. See the
catalog for exposure-mapping and synchronized-IMU/timestamp limitations.

## Shared M3C and MaixCAM2 board references

[Shared board catalog](data/shared_m3c_board/README.md) provides the user-supplied
M3C/MaixCAM2 schematics and 3D/mechanical files, with a SHA-256 manifest.
Use `data/shared_m3c_board/raw/` from this checkout; all local aliases share one
physical collection. Match the document to the actual board revision. Raw files
are local references supplied separately from Git clones; see the catalog for paths.

## Shared RM27 aircraft model

The current shared simulation aircraft is **ASM2 v1.0.0 (142 g)**.
For new MuJoCo work, use the **v0.1.0 collision proxy** from the
[shared aircraft catalog](data/shared_aircraft/README.md).
Existing experiments retain their pinned model and configuration.
