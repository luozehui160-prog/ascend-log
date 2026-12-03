# 学习进度台账（每天 21:00 前更新，然后 git commit）

## 2026-12-03 (周四)
- 完成：
  - GitHub 仓库 `ascend-log` 建好（README 提交，commit `180b71e`）
  - **SD 卡制卡成功**：路线 = 本地制卡；镜像 `A200I-DK-A2_desktop-image_1.2.3_ubuntu22.04-aarch64.img.xz`（Ubuntu 22.04 / 23.0.RC3 / 1.2.3）；工具弹窗"烧录成功"
  - 套件未到货即完成制卡，12/7 到货只剩 插卡→上电→`npu-smi info`
- 卡住过：
  - 「在线制卡」反复写入出错 → 改**本地制卡**（先下载完整 .img.xz 再刷）后成功；判定为在线下载流中断，不是卡/读卡器故障
- 仓库 commit：（本次提交 `docs: week1 plan + progress ledger`）
- 明日第一件事：Da Vinci 笔记 v1（Cube/Vector/Scalar、AI Core 内部结构、与 GPU SM 对比）+ 提交 `WEEK1_PLAN.md`

---

## 模板（复制用）
## YYYY-MM-DD (周X)
- 完成：（对应 WEEK1_PLAN 的哪一项，附命令输出/文件路径）
- 卡住：（完整命令；报错前后 5 行；已试过的 2 个动作）
- 仓库 commit：（git log --oneline -1）
- 明日第一件事：
