# 修复日志：真实项目适配（19 处）

> 用途：Issue #1 / #3 与 PR #2 / #4 的证据素材。所有结论来自实际运行，目录编号即复测轮次。

## 概览

| 阶段 | 处数 | 涉及文件 | 结果 |
|---|---|---|---|
| E13（单容器 `run_e11e12.py`） | 13 | `labs/e8e10/lab.py`、`labs/e11e12/pipeline.py` | C1 SUCCEEDED（17 MD → 0） |
| E14（四容器 `orchestrate.py`） | 6 | `labs/e13e14/orchestrate.py`、`labs/e13e14/service.py` | 真实项目五阶段 SUCCEEDED |
| **合计** | **19** | 4 个文件 | — |

## E13 的 13 处

| # | 位置 | 写死内容 | 暴露轮次 | 修法 |
|---|---|---|---|---|
| 1 | `pipeline.py` 结构检查 | 必须 `main.c`+`helper.c`+`config.h` | -01 | 放宽为「至少一个 `.c` + 存在 Makefile」 |
| 2 | `pipeline.py` 结构检查 | `glob('*.c')` 不递归 | -02 | 改 `rglob` |
| 3 | `lab.declarations()` | 目标写死 `['main.o','helper.o']` | 静态 | 支持模式规则 `%.o: %.c` 展开 |
| 4 | `lab.scan()` | CFLAGS 白名单 | 静态 | 去除，仅提取 `-I/-D/-U` |
| 5 | `lab.scan()` | 目标列表写死 | -05 | 从默认目标递归展开依赖链 |
| 6 | `lab.scan()` | `gcc -MM` 遇生成型头文件报错 | -04 | 加 `-MG` |
| 7 | `lab.scan()` | `../config.h` 与 `config.h` 不一致 | -06 | `_norm_dep` 路径规范化 |
| 8 | `lab.patch()` | 只认显式规则行 | 静态 | 无规则行时追加纯依赖规则（无 recipe） |
| 9 | `lab.patch()` | 追加时漏掉模式规则已声明依赖 | -09 | 并入 `declared[t]`（**Make 中显式规则优先于模式规则**） |
| 10 | `lab.validate()` | `make app`/`./app`/`config.h`/期望输出全写死 | 静态 | 参数化（build/run/expected/header） |
| 11 | `pipeline.py` DRAFT | 强制项目内 `Dockerfile.broken` | -03 | 从 candidate 同目录注入 + `draft-overlay.json` 留痕 |
| 12 | `fullcheck` 调用 | `build_command="make app"` | 静态 | 请求字段 `build_command` 驱动 |
| 13 | `lab.py` import | `posixpath`、`shlex` 缺失 | -07/-08 | 补齐（**`py_compile` 查不出 `NameError`，必须真调用**） |

## E14 的 6 处

| # | 位置 | 写死内容 | 暴露轮次 | 修法 |
|---|---|---|---|---|
| 14 | `orchestrate.snapshot()` | 根目录必须恰好 `{main.c, helper.c}` + `config.h` | real-01 | 同 #1 口径 |
| 15 | `orchestrate.execute()` | 无 `Dockerfile.broken` 注入 | real-02 | 同 #11 口径 |
| 16 | `service.py` buildchecker | `full_check(project, out)` 未传 `build_command` | real-03 | 透传请求字段 |
| 17 | `service.py` echecker | `projected` 只算 `main.o`/`helper.o` | 静态 | 从图中动态取所有 `.o` |
| 18 | `service.py` mdfixer | `validate(...)` 未传 build/run/expected/header | real-04 | 透传四个参数 |
| 19 | `orchestrate.payload()` | 未透传上述请求字段 | real-04 | 统一透传（`header_change_output` 区分未传/null） |

## 关键数据

| 项 | 值 |
|---|---|
| E13 C1（fzy）job_id | `job-d2c8be71d8f34302b1e59e5a91bce3f9` |
| E13 C1 补丁 SHA256 | `9646fa7326d41e1dc059bf3d60262b35ec5d4c262124d7ff95e8c8638e2a1d67` |
| E14 真实项目 job_id | `job-409be242bf2c4ab78b809f2db0f8c193` |
| E14 真实项目补丁 SHA256 | `9646fa7326d41e1dc059bf3d60262b35ec5d4c262124d7ff95e8c8638e2a1d67`（**与 E13 一致**） |
| E14 固定样例 job_id | `job-432207139e6843038bfe76189b427850` |
| 故障注入 job_id | `job-254fe907b91f4518ab3b25eef28d891a`（FAILED） |
| 恢复 job_id | `job-027c97ea289645049d690a50f4dbe486`（SUCCEEDED） |

## 向后兼容证据

三个教师项目的 `candidate.patch` 在修复前后**字节级相同**：

| 项目 | 补丁大小 | SHA256 前缀 |
|---|---|---|
| H1-jsmn | 261 B | `8598e9b539354b5b` |
| H2-inih | 289 B | `2c9db75d9a84e327` |
| H3-tiny-aes | 259 B | `ccd510fc4ebbd034` |

`run_e11e12.py test` 每次改动后均为 10/10。

## 复盘：为什么会有后 6 处

**直接原因**：E14 的 `orchestrate.py` / `service.py` 是新增的四容器入口，它们**复制**而非**复用** `pipeline.py` 的逻辑。E13 的 13 处修在 `pipeline.py`，一处也没同步过去。

**方法缺陷**：E13 的修复是**按报错点定位**的。修完 `test` 10/10、H1–H3 回归全绿、C1 通过 —— 所有既有信号都是绿的，因此没有触发"同一逻辑是否在别处重复"的排查。

**结论**：同一检查在多个入口重复实现时，只修报错那条路径必然遗漏。修复后必须做一次**模式级全局搜索**（例如 grep `main.c`/`helper.c`/`config.h`/`Dockerfile.broken`/`make app`），而不是依赖测试信号。

**未根治**：19 处修复仍分散在 4 个文件。建议后续抽 `labs/e13e14/profile.py` 作为项目形态判断、Dockerfile 注入、参数解析的单一实现（PR #4 已列为后续计划，本版本未做）。
