# 上游相关 issue（2026-12-18 查询）

以下均为 `vllm-project/vllm-ascend` 仓库 issue/PR；查询时状态都是 open。

## #22182 — 最接近的 prefill 报告

- 标题：`[Bug][v0.32.0rc]: Prefill crash with DeepSeek-V41-Flash model on 950DT. Possible issue with QuantSparseLightningIndexer.`
- URL：https://github.com/vllm-project/vllm-ascend/issues/22182
- 状态：open
- 要点：
  - Ascend 950DT，DeepSeek-V4.1-Flash，PD 分离，P（producer）节点在 prefill 崩溃
  - P 启动脚本也带 `--enforce-eager`
  - 日志里出现 `507015`、`aicore exception`
  - 报告称 plog 指向 `QuantSparseLightningIndexer`
  - 报告用的版本较旧：vLLM 0.32.0 / vllm-ascend 0.19.1rc2.dev；我们的镜像是 v0.34.0rc1，issue 仍 open

## #22596 — QuantSparseLightningIndexer 的 AIV 341 + AIC timeout/trap

- 标题：`[Bug]: QuantSparseLightningIndexer (MIX kernel) traps under FULL_DECODE_ONLY ACL Graph replay for DeepSeek-V4.1-Flash on Ascend 950DT`
- URL：https://github.com/vllm-project/vllm-ascend/issues/22596
- 状态：open
- 要点：
  - 同样报告 950DT 上 DeepSeek-V4.1-Flash
  - 同样出现 AIV `error code = 341` 与 AIC `timeout or trap`
  - 但该报告的触发条件是 decode 的 `FULL_DECODE_ONLY` ACL Graph replay；文中明确说 `--enforce-eager` 的相同配置不复现
  - 我们的 P 已经是 `--enforce-eager`，所以这条本身不是直接同一路径；只能作为 QSLI operator 在 950DT 上有 341/507015 症状的旁证
  - 评论里有人称通过对 QSLI DSL 做四个修复可以绕过 graph replay 的 trap，但该修复没有看到合并；不作为已可用 workaround

## #21031 — A5 PR 上 QSLI 长稳失败

- 标题：`[Bug]: During long-term stability testing of the DeepSeek-V4.1-Flash model on A5 PR, the QuantSparseLightningIndexer operator reported an error.`
- URL：https://github.com/vllm-project/vllm-ascend/issues/21031
- 状态：open
- 要点：
  - Ascend 950 PR
  - prefill/PCP 路径
  - QSLI 报 `aivec error code=264`（scalar access to GM invalid），不是我们的 341
  - 说明 DeepSeek-V4.1 的 QSLI 在 A5 长稳 prefill 路径已有多个未关闭问题

## #21884 — Atlas650E 单机 DeepSeek V4.1 Flash AICore Error

- 标题：`[Bug]: Atlas650E 单机部署DeepSeek V4.1 Flash推理时报错AICore Error`
- URL：https://github.com/vllm-project/vllm-ascend/issues/21884
- 状态：open
- 要点：
  - vLLM Ascend 0.32.0rc1
  - DeepSeek V4.1 Flash，单机 PD 混部，`--swa-bounded-replay`，`--max-num-batched-tokens 4096`
  - AICore Error，和本问题同模型/同算子族但不是同一硬件系列
  - 仅作背景，不用来证明本次根因

## #20399 — 950DT 长上下文说明（文档 PR）

- 标题：`[Doc][950DT] DeepSeek-V4.1-Flash: long-context notes (DSpark / memory) and A5 parallelism limits`
- URL：https://github.com/vllm-project/vllm-ascend/pull/20399
- 状态：open
- 要点（与本次无直接修复关系）：
  - 950DT 64K 上下文建议关闭 DSpark（长上下文时 per-token decode 延迟翻倍）
  - 如果 prefill chunk 提到 16384，建议 `gpu-memory-utilization 0.85`；4096 chunk 时 0.90 可以
  - 文中说 A5 上 DeepSeek-V4.1-Flash 当前支持 DP8/TP1；我们 P 用的是 DP2×PCP4，是否相关仍需单独验证

## 备注

- 这些 issue 都没有给出适用于我们这套 “A5 950DT + DP2×PCP4 P + UCM + 128K hit-sweep” 的确定修复。
- 若需要把问题报给上游，建议附上本目录的 `README.md`、`profiler/process.log`、`engine-logs/P/prefill.7100.log`、`ascend/vllm_ascend_worker_41298.log`，并在下一次复测时打开 CANN debug 日志以取得 `fault kernel_name`。
