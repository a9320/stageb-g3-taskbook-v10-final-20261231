# GPT回复 · G3 任务书 v1.0 FINAL 冻结确认记录 · 2026-12-31

> 依据：**GPT建议100**（「接受 17 项一致性复核；F-1～F-9 按上述裁定修订；允许 ZCode 将 G3 v0.2 推进到 v1.0-FINAL 编制阶段」= 有条件冻结）。
> 动作：ZCode 按 GPT100 全部裁定生成 FINAL + 机械检查 + 授权文本草案；未执行任何 G3 操作。

## 一、FINAL 文件

| 项 | 值 |
|---|---|
| 文件 | `外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.0-FINAL-20261231.md` |
| 字节 | 49,361 |
| SHA-256 | `eaad7ecfcdaa38ae3bfc00c029dc03c5d38692d91da29dbd7676ce4eba91c302` |
| 版本来源 | v0.1（GPT建议98）→ v0.2（GPT建议99）→ v1.0 FINAL（GPT建议100 裁定 + ZCode 落实） |
| 机械一致性检查 | `G3-FINAL-机械一致性检查-20261231.txt`：TOTAL=102 PASS=102 FAIL=0 |
| 授权文本草案 | `G3-执行授权文本-草案-20261231.md`（待用户明确授权） |

## 二、GPT建议100 裁定 → FINAL 落实对照

| GPT100 要求 | FINAL 落点 |
|---|---|
| F-1 单调时钟实现：systemd-run 前 `time.monotonic_ns()` 记 t_scope_start；启动 watchdog 前再记 now_mono；纳秒差、保留小数、不向上取整；WD<5 中止 BLOCKED_ENV；记录 OS/t_scope_start/now_mono/WD/启动时刻；1s 余量不可省 | §2.4 + §3.2 模板 (1)(3)（`python3 -c 'import time;print(time.monotonic_ns())'` 取 T_SCOPE_NS / NOW_NS；`WD=round(OS-(NOW-T_SCOPE)/1e9-1.0,3)`；`WD>=5` 否则 exit 1；记 `timing.txt`） |
| F-2 dockerd drop-in：`/etc/systemd/system/docker.service.d/10-g3-proxy.conf`（HTTP_PROXY/HTTPS_PROXY=http://127.0.0.1:18080、NO_PROXY=localhost,127.0.0.1）；写前查存在（不覆盖，归属不明→BLOCKED_ENV）；存 G1 基线/原状态/写入内容+SHA；Engine 启动后 `systemctl show docker.service -p Environment` 验证；结束只删本次文件+daemon-reload+核对恢复；不改网络隔离 | §2.8 + S00/S04/S12（§6.5 第4步） |
| F-3 BuildKit：`docker buildx build --network=host --allow network.host` + 三个 build-arg；**先只读检查 builder 是否允许 network.host，未允许不自行改配置**；拒绝→BLOCKED_ENV；仅限 S06 构建 RUN；host 网络≠代理强制——需代理日志+直连负向+网络隔离证据；**S06 前记录 `ss -lntup`/绑定地址/用途/构建后对比** | §5.2 + S06 脚本要求 + §7.2（g3_build.sh 要求） |
| F-4 block-file 单路径 + 原子 + 首因保留 + 启动前存在 fail-closed + 结束不存在 + 故障注入按恢复协议 | §3.2 模板 (0)(9) + F-4 规则段 |
| F-5 退出等待 ≤15s + OP_EMPTY/S1_OP_EMPTY/S2_OP_EMPTY 核验 + 超时 SUPERVISOR_STOP_FAILED 不自动 kill | §3.2 模板 (9) |
| F-6 终态顺序：S09 → S10 → S11 → S12(Engine stop+masked+删drop-in) → 停 Windows 预算 → 生成 budget_summary → S13 封存 | §6.5 + §2.9 + S12/S13 表 |
| F-7 文字修正（§7.1 重复行删除；路径引号；完整 allowlist 四阶段） | §4.1 完整 allowlist 表 + §7.1 变量/路径 |
| F-8 Step 00 入 scope；监督器启动/屏障编排在 scope 外；Windows 预算与宿主测试单独记录 | §3.2 (F-8 边界段) + §7.2 S00 行 |
| F-9 budget_summary 在 MANIFEST/ZIP 封存之前生成（停预算→summary→S13） | §2.9 + §6.5 第5-7步 + §7.2 表 |
| S06 `$HTTP_PROXY` 同命令展开问题 | §5.2 build 命令 + S03 命令均用**字面值**（不使用同一命令内 `$HTTP_PROXY` 引用） |
| S12 drop-in 恢复记录 7 项 | §6.5 第4步（停止前 Environment / stop 结果 / masked / drop-in 删除前 SHA / 删除后状态 / daemon-reload / 与 G1 基线对比） |
| 机械式检查（步骤编号/unit 名/路径/命令参数/allowlist/OS/WD/证据目录/失败状态/恢复动作） | `G3-FINAL-机械一致性检查-20261231.txt`（102 项全 PASS） |

## 三、状态与边界

| 项 | 状态 |
|---|---|
| G1 | ACCEPTED |
| G2 任务书 v0.9.2 FINAL / 执行 | ACCEPTED / ACCEPTED WITH DOCUMENTED DEVIATION |
| **G3 任务书 v1.0 FINAL** | **已冻结（不构成执行授权）** |
| G3 执行 | **NOT AUTHORIZED**（不启 Docker Engine/不拉构建镜像/不启容器/不运 Agent/模型） |
| 1b / P3 / 发行版销毁 | NOT AUTHORIZED |

- 下一步：用户明确「确认授权 G3 执行：仅第 2 题 Flag Command，按冻结版 G3 单题任务书执行」→ 授权文本转已授权 → 按 FINAL §七 S00–S13 执行。

---

*ZCode 主会话，2026-12-31；G3 任务书 v1.0 FINAL 冻结确认记录（GPT建议100 裁定落实）。*
