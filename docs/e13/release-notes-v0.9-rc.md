# v0.9-rc 候选发布说明

**版本**：`v0.9-rc`（候选版本，非正式发布）
**发布日期**：2026-12-02
**判定提交（代码与 CI）**：`a62083e`（`Merge pull request #4`，两个 workflow 均 success）
**标签指向**：`d37b4bc`（`a62083e` + 本说明文档）
**判定人**：孙奕珂241250095

---

## 1. 发布范围

| 阶段 | 交付内容 | 状态 |
|---|---|---|
| E13 | 交叉测试与质量门禁（C1–C8 + H1–H3 + 缺陷 Issue/PR + CI） | **已完成**（C1 的 B 侧待 B11 复跑） |
| E14 | 四容器集成、五阶段 E2E、受控故障注入 | **已完成** |

## 2. 门禁判定

### E13 出口门禁

| # | 门禁项 | 结论 |
|---|---|---|
| 1 | 对方实际项目有来源、提交与使用限制记录 | ✅ fzy（`04c342cd`→`28195b3a`），bundle SHA256 `a8b482cd…` 与 B11 声明一致 |
| 2 | C1–C8 有通过或明确阻断结论；3 个教师发放场景有结果 | ⚠️ C1 A 侧通过 / **B 侧待 B11 复跑**；C2–C8 通过；H1–H3 通过 |
| 3 | 每个阻断缺陷有 Issue、修复 PR、回归结果 | ✅ Issue #1 #3，PR #2 #4，回归表齐全 |
| 4 | Secret 扫描覆盖工作区、历史、镜像、运行日志 | ✅ 契约层扫描 + `scan_runtime_logs.py`（hits=0） |
| 5 | 失败/超时/回滚/隔离均保留原始日志、前后 SHA、状态 | ✅ 见 E13 C4/C5/C7 与 E14 故障注入证据 |
| 6 | CI 必需检查在目标提交上为绿色，PR 经审查后合并 | ✅ PR #2 / #4 均 CI 全绿后合并 |

### E14 集成门禁

| # | 门禁项 | 结论 |
|---|---|---|
| 1 | 四容器分别运行、健康后通过 HTTP 触发 | ✅ 18081–18084 四服务均 healthy，`docker compose ps` 可核 |
| 2 | 固定样例五阶段 | ✅ `e14-compose-sample-01`，`E14_CHECKS=PASS` |
| 3 | 真实项目五阶段 | ✅ `e14-real-05`，`E14_CHECKS=PASS`（补丁与 E13 单容器路径**字节一致**） |
| 4 | 补丁来自同轮目标报告 | ✅ 五阶段 job/trace 一致 + 补丁 SHA 自洽 |
| 5 | recheck 目标提交正确、无 MISSING | ✅ `28195b3a`，`remaining_missing=0` |
| 6 | 四容器各自处理本轮请求 | ✅ 日志中四角色均记录本轮 job/trace |
| 7 | 受控故障注入与恢复 | ✅ `build_timeout=0.01` → `FAILED/TIMED_OUT`；恢复 → `SUCCEEDED`；两 job 独立 |
| 8 | 运行日志脱敏扫描 | ✅ `text_files=151 hits=0 errors=0` |

**门禁总结论：通过（限于 A 侧可执行范围）**
唯一未闭环项：C1 的 B 侧（B11 消费本组 Lua fixture），已如实标注为「待完成」。

## 3. 关键证据

| 项 | 值 |
|---|---|
| 固定样例 job_id | `job-432207139e6843038bfe76189b427850` |
| 真实项目 job_id | `job-409be242bf2c4ab78b809f2db0f8c193` |
| 真实项目补丁 SHA256 | `9646fa7326d41e1dc059bf3d60262b35ec5d4c262124d7ff95e8c8638e2a1d67` |
| E13 单容器同项目补丁 SHA256 | `9646fa7326d41e1dc059bf3d60262b35ec5d4c262124d7ff95e8c8638e2a1d67`（**一致**） |
| fzy recheck 提交 | `28195b3a709995354b6c33cec9bb7c9f81532eb6` |
| 真实项目 artifacts | 486 个，哈希全部自洽 |
| 故障注入 job_id | `job-254fe907b91f4518ab3b25eef28d891a`（FAILED） |
| 恢复 job_id | `job-027c97ea289645049d690a50f4dbe486`（SUCCEEDED） |
| CI 运行 | PR #2：`46873559417` / `46873570098`；PR #4：`46875940261` / `46875959958` |

## 4. 本次发布包含的修复

| Issue | PR | 修复内容 |
|---|---|---|
| #1 | #2 | 13 处项目形态硬编码（`pipeline.py` / `lab.py`），使真实 C/Make 项目可被分析 |
| #3 | #4 | 6 处四容器入口未同步适配（`orchestrate.py` / `service.py`） |

合计 19 处。

## 5. 已知限制

1. **C1 的 B 侧未完成**：本组已交付 `lua-md-for-B11.zip`（C0 `f01c405b…` → C1 `51e7ef3a…`），B11 尚未复跑回传。
2. **适配范围**：支持「逐目标显式规则」与「模式规则 + OBJECTS 变量」两类 Makefile；autotools / CMake 生成型 Makefile 未验证。
3. **复杂依赖声明保守拒绝**：含 `%`、`$`、`|` 的声明抛 `UNSUPPORTED_DECLARATION`，不做猜测。
4. **四容器模式无 `input_report` 字段**：改用 job/trace 一致 + 补丁字节 SHA 自洽证明「同轮」，较单容器模式的显式哈希对比略弱。
5. **代码重复未根治**：19 处修复仍分散在 `pipeline.py` / `lab.py` / `service.py` / `orchestrate.py`。建议后续抽 `profile.py` 单一实现（已在 PR #4 中列为后续计划，本版本未做）。
6. **资源约束**：验证环境为 2C / 1.7 GB 内存 + 4 GB swap 的云主机，四容器 `mem_limit` 合计超物理内存，依赖 swap；未做并发多任务压测。

## 6. 回滚方式

```bash
git checkout a62083e     # 回到本候选版本
# 或回退到修复前基线对照片段
git checkout d75e426     # E13 修复前状态（仅用于对照，不含 E14 修复）
```

容器侧：

```bash
E14_ROOT="$PWD" E14_IMAGE=course-e11e12:241250095 \
  docker compose -f labs/e13e14/compose.yaml -p e14-241250095 down
```

## 7. 未随本版本交付

- 期末报告（6–10 页）与 20 分钟汇报材料
- C1 的 B 侧交叉测试结果（依赖 B11）
