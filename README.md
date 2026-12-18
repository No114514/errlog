# A5 UCM hit-sweep 失败归档与根因分析

整理时间：2026-12-18 16:35 +08:00

## 一句话结论

最新一次失败不是 AIPerf、crick 或 UCM 的 Python 错误，而是 **P 侧 device 2 上 `Worker_DP0_PCP2_EP2` 在 128K prefill 期间触发 NPU AI Core 异常**：

- AIV `error code = 341`：`The address for VEC to access UB is out of bounds`
- 同一次设备异常的 AIC 侧表现为 `aicore exception` / `507015`（`timeout or trap error`）
- P worker/EngineCore 退出，AIPerf 随后得到 1 failed request

结合上游同类 issue，**高度怀疑是 Ascend 950DT 上 DeepSeek-V4.1 的 `QuantSparseLightningIndexer`（QSLI）prefill kernel 问题**；但当前日志没有抓取到 `fault kernel_name`，因此只能写成“高度疑似”，还不能作为最终定论。

## 当前状态

- P `7.248.102.81` 的 7100、7101 端口：`000`，**P 引擎已经退出，目前未重启**
- D `7.248.102.82` 的 7100–7107：全部 200
- Proxy `7.248.102.81:2999` `/healthcheck` 仍返回 ok，但它不主动探测 P，所以此时显示 P=2 并不代表 P 可用
- `npu-smi info`：8 张 950DT Health 都是 OK，**没有 running processes**；每卡还有约 4.85 GB 的静态占用（不是请求导致 NOMEM）
- 最新失败归档保留在：
  `/share/z00994263/profiler-runs/dsv41-1p1d-ucm-hit-sweep-a5-01`

## 运行环境

- P：`7.248.102.81`，容器 `zhongyi-pd`，DP2 × PCP4，2 个 API 端口（7100、7101）
- D：`7.248.102.82`，容器 `zhongyi-pd`，DP8 × TP1，8 个 API 端口（7100–7107）
- 镜像：`quay.io/ascend/vllm-ascend:v0.34.0rc1-a5-openeuler`
- 模型：`/share/models/DeepSeek-V4.1-Flash-1017`，`--quantization deepseek_v4_fp8`
- CANN 路径：`/usr/local/Ascend/cann-9.3.0.P257`
- P 关键参数：
  `--max-model-len 1048576 --max-num-batched-tokens 4096 --max-num-seqs 16 --gpu-memory-utilization 0.90 --enforce-eager --no-swa-bounded-replay --no-enable-prefix-caching`
  DSpark 5 且 `enforce_eager: true`
- P/D 都使用 `UCMConnector`，`kv_role=kv_both`；proxy 使用 `--ucm-pd-parallel-load`

运行命令：

```bash
source /share/z00994263/venvs/ucm-profiler/bin/activate
cd /share/z00994263/ucm-profiler
ucm-profiler run examples/configs/dsv41-1p1d-ucm-hit-sweep-a5.yaml
```

## 最新一次失败时间线（日志时间，UTC）

- **08:22:37.684** 调度请求 `chatcmpl-b3b6e034-00f4-44c8-ae16-01da47716efd-aa086a7c`：

  ```text
  total tokens: 131102, hit hbm tokens: 0,
  hit external tokens: 8192, load blocks: 64, dump blocks: 960
  ```

  注意：这是第二次重跑同一 `hit-000`；上一轮失败前已经写入了部分 KV，所以这次 external hit 是 8192，不是 0。**有命中仍复现，说明不是冷缓存/hit-0 条件触发。**

- **08:23:04.223–08:23:04.230** `Worker_DP0_PCP2_EP2`（pid 41298，Device 2）：

  ```text
  [UC][E] Failed(507015, 507015) to synchronize stream on device(2).
  [UC][E] Best-effort FAWA dump task failed; external cache may miss.
  RuntimeError: synchronize:../torch_npu/csrc/core/npu/NPUEvent.cpp:215
      NPU function error: device error type 3, error code is 507015
  An error occurs on the device(chipId:0, dieId:0), ... the error is aivec error,
      error code = 341 ...
  The extend info: errcode:(341) errorStr:
      The address for VEC to access UB is out of bounds. subErrType: 0x4.
  An error occurred in the kernel task, retCode=0x26, [aicore exception].
  ```

  同一时间 P 日志的 Python 调用栈只停在：

  ```text
  worker.execute_model
    → model_runner.execute_model
    → update_requests
    → zero_block_ids
    → async_tensor_h2d
  ```

  这是异常被主机侧看到的位置，不一定是实际出错的 kernel。UCM 的 `copy_stream` / `dump_queue` 同步也报同一设备错误，属于同一 device 2 的连带表现。

- **08:24:26** `EngineCore_DP0` 报 `Worker proc VllmWorker-2 died unexpectedly`
- **08:24:35** P EngineCore fatal，API Server 报 `EngineDeadError`，请求返回 500
- **08:24:35.800** AIPerf `Phase profiling complete | completed=1, errors=1 | elapsed=118.21s`
- **08:24:38** `All 1 inference request(s) failed; no successful responses were collected`
- 随后 P 的 UCM 进程和 EngineCore 一起退出

## 复现性

这不是第一次：

- 16:04 的 `...-r2-01`：`Worker_DP0_PCP2_EP2`，device 2，`total tokens 131102`，`hit external 0`，`dump blocks 1024`，08:03:07 报 `507015` / `aicore exception`，也是同一 worker/device
- 16:24 的当前 `...-a5-01`：同名 worker，同一 device 2，`hit external 8192`，08:23:04 再报 `341` / `507015`

两次都落在 **P device 2、`Worker_DP0_PCP2_EP2`**；第一次冷 hit=0，第二次已有 8192 命中仍崩，说明大概率是确定性的 P 侧长上下文/prefill kernel 问题，而不是随机请求缓存状态或 AIPerf 客户端问题。

（16:04 的 `r2-01` 归档已按用户要求删除；此处记录来自当时读取的日志。当前桌面证据包含 16:24 这次。）

## 根因判断（目前能确定到哪一步）

### 能确定

1. **直接触发**：P 的 device 2 上报 AIV 341（VEC 访问 UB 越界），同时 AIC 报 507015 aicore exception；这是硬件/驱动上报的 kernel 执行异常，不是 Python 异常。
2. **退出机制**：worker 收到异常后 `multiproc_executor` 触发 EngineCore fatal，API Server 报 EngineDeadError，AIPerf 最终得到 1 failed request。
3. **不是数据路径错误**：D 侧没有错误；UCM dump 的 507015 与 AIV 341 发生在同一 worker/device/时刻；高概率是同一设备异常的连带检测，不应单独将“UCM dump failed”当成根因。
4. **不是 AIPerf/参数格式错误**：请求确实进入 P；AIPerf 只有在 P 引擎退出后才收到 500。

### 还缺什么

- 当前 `vllm_ascend` worker 日志只有 `error code=341/507015`，**没有拿到 `fault kernel_name`、program id、详细 AIV/AIC 寄存器/参数 dump**（`/root/ascend/log/debug` 是空的；`plog` 也只有 runtime 初始化日志，没有 debug 级设备日志）。
- 因此不能把“QSLI 一定就是本次 fault kernel”写成已证实事实。
- 无法区分是：950DT 上 QSLI 的软件/指令缺陷、PCP4 长上下文路径的边界问题，还是 device 2 的局部硬件/驱动异常。

## 上游相关 issue（2026-12-18 查询时均仍为 open）

- [#22182](https://github.com/vllm-project/vllm-ascend/issues/22182)：`[Bug][v0.32.0rc]: Prefill crash with DeepSeek-V41-Flash model on 950DT. Possible issue with QuantSparseLightningIndexer.`  
  这是最接近的一条：950DT prefill、DeepSeek-V4.1-Flash、`--enforce-eager`、507015、plog 指向 QuantSparseLightningIndexer。
- [#22596](https://github.com/vllm-project/vllm-ascend/issues/22596)：`QuantSparseLightningIndexer (MIX kernel) traps under FULL_DECODE_ONLY ACL Graph replay for DeepSeek-V4.1-Flash on Ascend 950DT`  
  它描述 AIV 341 + AIC timeout/trap；但该条是 decode graph replay，我们 P 已 `--enforce-eager`，不是同一触发路径，只作为同一 operator 的旁证。
- [#21031](https://github.com/vllm-project/vllm-ascend/issues/21031)：长稳测试中 QuantSparseLightningIndexer 报错；prefill/PCP 路径，open。
- [#21884](https://github.com/vllm-project/vllm-ascend/issues/21884)：Atlas650E 单机 DeepSeek V4.1 Flash 报 AICore Error；同模型同算子族，open。
- [#20399](https://github.com/vllm-project/vllm-ascend/pull/20399)：950DT DeepSeek-V4.1 长上下文笔记（DSpark/内存/A5 并行限制），仅作背景参考。

详见 [upstream-issues.md](upstream-issues.md)。

## 建议的下一步

1. **先重启 P**（当前 P 已退出）：
   ```bash
   docker exec -d zhongyi-pd bash /share/z00994263/ucm-profiler/examples/deploy/a5/ucm/start_prefill.sh
   ```
   等 P 7100/7101 都返回 200 再继续。
2. **为了拿到 fault kernel name，下一次只跑一个 hit-000 点，并打开 CANN debug 日志/同步执行**：
   - 在 P 启动环境加 `ASCEND_GLOBAL_LOG_LEVEL=0`（CANN debug；当前默认 debug 目录为空）
   - 可选 `ASCEND_LAUNCH_BLOCKING=1` 获取更准确的 Python 侧报错位置（会降低性能，只用于定位）
   - 用新 `--id`，例如 `--aiperf-file examples/workloads/hit-sweep-a5/hit-000.yaml --id dsv41-1p1d-ucm-hit-sweep-a5-debug`
3. 如果确认 `fault kernel_name=QuantSparseLightningIndexer`，就按上游 #22182/#22596 方向排查/反馈；可尝试缩小输入到 32K/64K 以及换 P 的并行配置，确认是否与 128K + PCP4 有关，但需要逐项复测。
4. 目前 UCM store 已经被上一次失败写入了 8192 tokens 的 hit-000 前缀；若要恢复“0% 冷基线”，需要换新的随机种子或清 UCM store（不要直接拿这次 hit-000 当 0% 数据）。

## 证据文件索引

| 文件 | 内容 |
|---|---|
| `profiler/process.log` | AIPerf 本次 process 阶段完整日志（含 1 failed request） |
| `profiler/aiperf.log` | AIPerf 服务日志 |
| `profiler/summary.json` | profiler 失败归档的 `_data/summary.json`；**state 为 failed，不能当有效实验数据** |
| `profiler/run.json` | 本次归档原始运行元数据 |
| `profiler/experiment.yaml`、`profiler/aiperf-workload.yaml`、`profiler/command.json` | 本次冻结的配置/实际命令 |
| `profiler/report.html`、`profiler/report.xlsx` | 失败报告（仅供查看失败状态） |
| `profiler/logs/` | profiler 归档采集的共享日志切片 |
| `engine-logs/P/prefill.7100.log` | **P 7100 完整日志（含 507015 / 341 / stack）** |
| `engine-logs/P/prefill.7101.log` | P 7101 完整日志 |
| `engine-logs/D/decode.7100.log`、`decode.7101.log` | D 前两个引擎日志（未发现同项目报错） |
| `engine-logs/proxy/proxy.log` | proxy 日志 |
| `ascend/vllm_ascend_worker_41298.log` | **故障 worker 的 `vllm_ascend` 日志（含 AIV 341 详细报错）** |
| `ascend/plog-47226.log`、`ascend/plog-47244.log` | 容器内可获取的最近 CANN runtime plog（仅初始化日志，无 kernel name） |
| `npu-smi-after.txt` | 失败后 NPU 状态：所有 device Health OK、无 running processes |
| `health-after.txt` | 失败后 P/D/proxy HTTP 状态 |
| `error-excerpts-P7100.txt` | P 日志关键报错行摘录 |
| `error-excerpts-profiler.txt` | profiler 失败关键行摘录 |
| `upstream-issues.md` | 上游 issue 链接、关联和摘要 |

## 重要边界

这份目录记录的是“16:24 这次失败”的原始日志和截至当前能确认的分析。**根因还没有被彻底证明，尤其没有 fault kernel name**。在拿到 CANN debug 日志或在 32K/64K/128K 做对比实验之前，请把“QSLI”视为高度疑似，而不是最终定论。
