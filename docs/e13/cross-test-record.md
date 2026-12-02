# E13 交叉测试记录

配对：**A11 / B11**　测试人：孙奕珂241250095　日期：2026-12-02

## 1. 项目与提交

| 项目 | A11 提供（给 B11 测试） | B11 提供（给 A11 测试） |
| --- | --- | --- |
| 项目 | Lua 5.4.6（上游 v5.4.6 真实源码） | fzy（jhawthorn/fzy，MIT，真实合并 show-info 功能） |
| 仓库 URL | `https://git.nju.edu.cn/devops-group11/devops-group11.git`（分支 `fixtures/lua5.4-md`） | `https://github.com/DuscWalk/devops_B11`（分支 `e11-e12-integration`，路径 `e11e12/projects/fzy`） |
| base 完整 SHA | `f01c405b6d46400925b35c5ace7759d27ece44f3` | `04c342cd0bbff6f9a790ba1f3abc79517bbec096` |
| target 完整 SHA | `51e7ef3ad8bf37a1a40f741e4e09f226b67aec0b` | `28195b3a709995354b6c33cec9bb7c9f81532eb6` |
| 运行镜像 ID/digest | `course-e11e12:241250095`（ID `8ba75c7e`，digest `sha256:8ba75c7ef400ad74cb6aef9dbfd1c4f85d24f182f628347be7773bef6b7c0111`） | B11 侧镜像由 B11 记录 |
| 真实项目来源与适配说明 | 上游逐字节原样引入；C1 注入「新增 `#include` 但不改 Makefile」，构成 MD 缺陷 | 真实上游历史（合并 show-info 功能，非临时构造）；bundle SHA256 `a8b482cd5da8753e0ba34df8d1f075622d5d8947f6a9450b8c98e5c9abde5dda`；本组为接入分析器新增 13 处适配（Issue #1 / PR #2） |

**传递与完整性**：B11 仓库公开，A11 以匿名 HTTPS clone 取得 `upstream.bundle`；bundle SHA256 与 B11 README 声明**逐字符一致**。A11 侧项目包以压缩包交付 B11（`lua-md-for-B11.zip`），**B11 尚未复跑**，故 C1 的 B 侧记为「待完成」。

## 2. 用例矩阵

| 用例 | 测试方 | 输入/注入 | 预期 | 实际状态/错误码 | 证据目录 | Issue/PR | 结论 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C1 正常链路（A 侧：A11 分析 B11 项目） | A11 | fzy `04c342cd`→`28195b3a` | 五阶段成功，MD 全修复，recheck 无 MISSING | `SUCCEEDED`；incremental **17 MISSING + 1 RD** → recheck **0 MISSING**；`accepted=true`；patch 584B | `work/e13-c1-fzy-10` | #1 / #2 | **通过** |
| C1 正常链路（B 侧：B11 消费 A11 项目） | A11 提供 / B11 执行 | Lua fixture `f01c405`→`51e7ef3` | B11 构建、修复、重检通过 | 待完成（B11 未复跑） | — | — | 待完成 |
| C2 旧报告 | A11 | `test_reject_old_commit` | 明确拒绝旧提交 | ok | `labs/e11e12/test_contract.py` | — | 通过 |
| C3 哈希变化 | A11 | `test_changed_artifact_is_rejected` | `ARTIFACT_HASH_MISMATCH` | ok | 同上 | — | 通过 |
| C4 超时 | A11 | `build_timeout=0.01` | 进入 `TIMED_OUT`，不标成功 | 外层 `FAILED/DRAFT_FAILED`；内层 `TIMED_OUT`；`NO_VERIFY_CONTAINER_STARTED`；无残留构建客户端 | `work/e13-c4-01` | — | 通过 |
| C5 错误补丁回滚 | A11 | `validate(fail_test=True)` | `accepted=false`，原仓库 SHA 不变 | `accepted=false`（仅 `test` 项 false）；`rollback=true`；`source_unchanged=true`；Makefile sha256 前后均为 `9206301c…` | `work/e13-c5-02` | — | 通过 |
| C6 假 Key | A11 | `probe.log` 植入假密钥 | 扫描阻断，清理后通过 | `HIT=1`（脱敏 `sk-d***`）→ `CLEAN=0`；内容 SHA `0b4422b3…` → `4149894c…` | `work/e13-c6` | — | 通过 |
| C7 失败隔离 | A11 | 错误 base 请求 + 正常请求 | 两任务互不污染 | `FAILED/COMMAND_FAILED` vs `SUCCEEDED`；job_id 与 trace_id 均不同；85 个产物 URI 前缀与 SHA 全部自洽 | `work/e13-c7-failed`、`work/e13-c7-success` | — | 通过 |
| C8 幂等冲突 | A11 | `test_same_key_same_request_same_job` | 同键同输入同 job；改 target 得 409 | ok（契约测试；E12 API 实测 409 `IDEMPOTENCY_CONFLICT`） | 同上 | — | 通过 |
| H1–H3 教师新发场景 | A11 | jsmn / inih / tiny-AES-c | 五阶段通过 | 三项均 `SUCCEEDED`；补丁 261B / 289B / 259B | `work/e13-H1-jsmn-01`、`e13-H2-inih-01`、`e13-H3-tiny-aes-01` | — | 通过 |

## 3. 门禁结论

**判定：通过（限于 A 侧可执行范围）**
判定提交 SHA：`2d86b79f7fe9ccd17a9a7a08359203c7dd5c1386`
判定人：孙奕珂241250095

| # | E13 出口门禁 | 结论 |
| --- | --- | --- |
| 1 | 对方实际项目有来源、提交与使用限制记录 | ✅ fzy 为真实上游历史，bundle SHA 与 B11 声明一致 |
| 2 | C1–C8 有通过或明确阻断结论；3 个教师发放场景均有结果摘要 | ⚠️ C1 的 A 侧通过、**B 侧待 B11 复跑**；其余 7 项通过；H1–H3 通过 |
| 3 | 每个阻断缺陷有 Issue、修复 PR、回归结果 | ✅ Issue #1、PR #2、回归表齐全 |
| 4 | Secret 扫描覆盖工作区、历史、镜像和运行日志 | ✅ 契约层扫描 + `scan_runtime_logs.py`（C6） |
| 5 | 失败/超时/回滚/隔离均保留原始日志、前后 SHA 和状态 | ✅ 见 C4/C5/C7 证据目录 |
| 6 | CI 必需检查在目标提交上为绿色，PR 经审查后合并 | ✅ runs `46873559417` / `46873570098` 全 pass；PR #2 评论留痕后合并（merge `83b4d74`） |

- **阻断 Issue 列表**：#1（已随 PR #2 关闭）
- **未解决非阻断问题**：C1 的 B 侧待 B11 复跑

## 4. 已知限制

1. 适配范围：支持「逐目标显式规则」与「模式规则 + OBJECTS 变量」两类 Makefile；autotools / CMake 生成型 Makefile 未验证。
2. 对 `%`、`$`、`|` 等复杂依赖声明保守拒绝（`UNSUPPORTED_DECLARATION`），不做猜测。
3. C1 的 A 侧使用本组独立实现，findings 数量与 B11 实现一致（17 MD + 1 RD），但**补丁字节不同**（各自实现，均有效）。
4. `header_change` 的通用判定依赖 `.o` mtime，已用 `sleep 1.05` 规避精度问题。
