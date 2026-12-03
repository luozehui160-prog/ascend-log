# 昇腾落地工程师 · 第一周作战计划（Atlas 200I DK A2 8T4GB）

> 状态：套件 **预计 2026-12-07（周一）到货**。12/3–12/6 为"无硬件窗口"，不许空转。
> 主线唯一：Atlas 200I DK A2。RK3588 上的其它项目一律靠边。

## 0. 第一周三个硬指标（验收口径：命令输出，不是"感觉")

1. `npu-smi info` 在板端跑出结果（贴完整输出文本）
2. `samples/notebooks` 里的 ResNet50 图像分类样例跑通（贴出 top-5 标签+置信度）
3. Da Vinci 架构 + CANN 分层笔记进 GitHub 仓库（贴 `git log --oneline`）

## 1. 自备硬件清单（套件只含主板+电源）

| 件 | 规格要求 | 状态 |
|---|---|---|
| Micro SD 卡 | ≥64GB（官方推荐，128GB 更稳，A2/U3 优先） | ☐ |
| 读卡器 | 支持 Micro SD，USB 或 Type-C | ☐ |
| 制卡 PC | Windows 10/11（官方制卡工具为 win-x86_64 exe）或 macOS Big Sur | ☐ |
| Type-C 数据线 | **必须能传数据**，纯充电线不行（远程 SSH 用） | ☐ |
| RJ45 网线 | 备用登录/联网路径（eth1 出厂静态 192.168.137.100） | ☐ |
| HDMI + 键鼠 | 可选，仅当无 PC 时走本机显示模式 | ☐ |

## 2. 官方文档与下载（已核实链接）

- 快速开始（RC3）：https://www.hiascend.com/document/detail/zh/Atlas200IDKA2DeveloperKit/23.0.RC3/qs/qs_0003.html
- 制卡工具（Windows）：https://ascend-repo.obs.cn-east-2.myhuaweicloud.com/Atlas%20200I%20DK%20A2/DevKit/tools/latest/Ascend-devkit-imager_latest_win-x86_64.exe
- 镜像（本地制卡用，Ubuntu 22.04 / 23.0.RC3 / 1.2.3，aarch64，.img.xz）：
  `https://ascend-repo.obs.cn-east-2.myhuaweicloud.com/Atlas%20200I%20DK%20A2/DevKit/images/23.0.RC3/1.2.3/A200I-DK-A2_desktop-image_1.2.3_ubuntu22.04-aarch64.img.xz`
- 代码仓（Gitee）：https://gitee.com/HUAWEI-ASCEND/ascend-devkit

## 3. 制卡路线（已定：路 A，Windows 官方一键制卡）

> **决策（2026-12-03）**：本人有 Windows PC → 走路 A，不用 dd 兜底。
> **提前制卡**：套件未到也先把 SD 卡刷好，12/7 到货只剩"插卡→上电→验证"。目标 12/5 前制卡完成。

### 路 A：Windows 官方一键制卡（执行路线）
- 在线制卡：工具自动下载镜像并烧录。要求：PC 持续联网、带宽建议 300Mbps+、必须能出 443、**别锁屏**、C 盘剩余 >10GB。
- 已知坑：`MSVCR100.dll` 缺失（装 VC++ 运行库）、高分辨率屏界面显示不全（缩放改 100%）。
- 烧录完默认网络：Type-C 口静态 `192.168.0.2`；eth1 静态 `192.168.137.100`；eth0 DHCP。

### 路 B：Linux 主机制卡（本机只有 Linux，走这条）
- 官方 RC3 文档确实有《Linux 系统制卡（Ubuntu 桌面）》章节，但同一份文档的配件表又写"Linux PC 配置不支持"——文档自相矛盾，**以 Windows 工具最稳**。
- 兜底：本地镜像 `xz -dc xxx.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync`（X 用 `lsblk` 确认，写错盘会毁数据）。
- 校验：下载后先 `sha256sum` 与官网比对，再写入。

## 4. 首次上电（12/7 当晚）

1. SD 卡插入 → 接 Type-C 到 PC（或网线到 eth1）→ 上电。
2. **首次启动会做固件版本检查+自动升级，约 1 分钟，期间绝不下电**，之后自动重启。
3. **上电后不许插拔 SD 卡。**
4. PC 侧 USB 网卡配 `192.168.0.101/24`（无网关），`ping 192.168.0.2`。
5. `ssh HwHiAiUser@192.168.0.2`，默认密码 `Mind@123`（登录后立刻改密码，写进密码管理器）。
6. 验收：`npu-smi info`，再 `free -h`（4GB 物理内存显示约 3.4G，其中 0.6G 留给 TEE/NPU 调度）。
7. 省内存：不用图形桌面则 `sudo systemctl disable toggle_graphical_desktop`（省 400MB），重启生效。

## 5. ResNet50 样例（到货次日内完成）

```bash
cd /home/HwHiAiUser/samples/notebooks
# start_notebook.sh 里把 host 设为 0.0.0.0 或本机 IP，避免只在 127.0.0.1 监听
./start_notebook.sh
# 浏览器开 http://192.168.0.2:8888/lab?token=<启动日志里的 token>
# 进 03-resnet 目录，跑图像分类 notebook
```
验收：给出 top-5 类别与置信度；截图 + notebook 文件提交到 GitHub 仓库 `week1/resnet50/`。

## 6. 12/3–12/10 逐日任务（法定节假日自动跳过；周末照常，工作量减半）

| 日期 | 必须交付 | 验收 |
|---|---|---|
| 12/3 周四（今晚） | 下单/确认 SD 卡+读卡器+Type-C 数据线；确认有无 Windows PC；建 GitHub 仓库 `ascend-log` 并提交 README | 截图订单 + 仓库 URL |
| 12/4 周五 | ① 下载制卡工具+SD 卡/读卡器到手确认 ② 开始刷卡（在线制卡） ③ Da Vinci 笔记 v1（Cube/Vector/Scalar 三类单元、AI Core 内部结构、与 GPU SM 的差异） | 工具版本截图 + `sha256sum`/烧录完成提示 + 笔记 commit |
| 12/5 周六 | ① **制卡完成**并验证（PC 侧配 192.168.0.101，能识别 RNDIS 最好）② CANN 分层笔记 v1（AscendCL → GE → 编译器/运行时 → 驱动固件 → 硬件），画 ONNX → `.om` → 板端推理流水线 | 笔记 + 图片 commit |
| 12/6 周日 | 写《开机 runbook》：三条登录路径（Type-C / 网线 / 串口）、默认账密、`npu-smi info` 验收、故障对照表（RNDIS 未识别、ping 不通、SSH 拒连、卡不启动） | runbook.md commit |
| **12/7 周一（到货）** | 插卡 → 上电（首次自动升级固件约 1 分钟，绝不下电）→ `npu-smi info` 出结果；文本+截图入仓 | 命令输出 |
| 12/8 周二 | ResNet50 样例跑通 + top-5 结果入仓 | notebook 输出 |
| 12/9 周三 | 用 `atc` 走一遍模型转换概念验证（读文档+命令，能在板端 `--help` 起来即可） | 终端输出 |
| 12/10 周四 | 周复盘：三指标对照 + 下周计划（AscendCL 推理代码，C++ 路线） | 复盘文档 |

## 7. 纪律

- 每天 21:00 对账：完成项 / 卡住的**具体报错原文** / 仓库 commit。禁"大概、可能、差不多"。
- 报错必须带：完整命令 + 报错前后 5 行 + 已尝试的 2 个动作。
- 一旦提到 RK3588 上跑别的项目，立即停手回到主线。
