# dsh-plugin-wewrite

DSH Web 工作台 WeWrite 插件（`dsh-plugin-wewrite`）。

- S1：工程骨架与契约层（`src/shared/contract.ts` 全 RPC schema + 双端契约测试）。
- S2：Python facade（`python/src/dsh_wewrite_facade/`，独立包名 `dsh-wewrite-facade`）。
- S3：业务 RPC / Agent 工具 / skills 随包装载 / 工作台 UI。
- S4：微信草稿推送双闸、逐篇确认与安全边界。
- 方案 A（本阶段）：接回上游编辑知识层（9 个 references + 3 个 skill 内容层 + 五维判据与红线）。
- 方案 B：补齐 4 个 skill（`wewrite-style` + `wewrite-learn` + `wewrite-rewrite` + `wewrite-stats`）
  及 style/learn/exemplar/stats/rewrite 的 facade 能力与契约。

## 模块

| 模块 | 说明 |
|---|---|
| `src/shared/contract.ts` | 契约真源：17 个 RPC + 20 个 Agent 工具的严格 schema（拒绝未知字段）。 |
| `src/host/workbench-service.ts` | 统一业务 Module：RPC 与工具是同一 Interface 的两个 Adapter。 |
| `src/host/agent-workflow.ts` | 创建/恢复/取消 Agent 与 run 绑定，落实接管栅栏（CAS + generation 原子递增 + 新 workflowId）。 |
| `src/host/wewrite-bridge.ts` | 固定解释器 JSON 子进程协议 + 子进程回收。 |
| `src/host/tools/index.ts` | 20 个受控 Agent 工具（8 写作 + 12 账号级；`wewrite_push_draft` 属 S4 条件注册）。 |
| `src/host/skills-provider.ts` | 随包 skills Provider（`wewrite-python-bundle`，固定 manifest 加载，禁止目录扫描）。 |
| `src/client/panels/` | 任务/选题/编辑器/审稿/设置面板，四态不白屏。 |
| `skills/` | 10 个 skill（主 skill 接收已创建 run，不执行 run start/resume）；`skills/**/references/*.md` 为上游编辑知识层（14 个文件）。 |
| `python/` | facade：读面投影 / 写锁 / 路径安全 / 版本 CAS / binding 栅栏 / style/learn/exemplar/stats/rewrite 账号级能力。 |

## 契约硬约束（已定死）

- 业务失败放成功值内的 `{ok:false,error}`；传输层失败才用宿主 `ConnectionRpcResult` 的 `ok:false`。
- `agents.create()` 返回 `AgentHandle`，必须 `handle.agent` 取 Agent，持有 `handle.dispose()`。
- `Agent.cancel()` 首参是 `AgentCancelCause` 判别联合，不传裸字符串。
- 接管栅栏：CAS + 旧绑定失效 + generation 原子递增 + 撤销旧 intent（同一可恢复事务），再发布新 Binding。
- 每次工具执行从真实 `exec.agent` 查绑定；generation 取服务端绑定，不信模型自报。
- `restrict()` 只过滤继承层；自身层与 reserved `run_code` 由 scope 内单调 guard 拒绝。

## 安装与自测

```bash
pnpm install
python3 -m venv .venv
.venv/bin/pip install -e python 'pytest>=8'

pnpm typecheck
pnpm test                 # vitest：host/client/契约/工具/skills/bridge e2e
pnpm build                # lib/index.js、lib/shared.js、lib/client.js
PYTHONPATH=python/src .venv/bin/python -m pytest -q   # facade 测试
```

### 测试运行前提（不满足时行为，见下）

- **Python facade 测试**需要能 `import dsh_wewrite_facade` 的解释器：先激活 `.venv`（`pip install -e python` 会把 `dsh_wewrite_facade` 与 `wewrite==4.2.1` 等依赖装进 `.venv`），并按上面命令设置 `PYTHONPATH=python/src`。
- **`python/tests/test_install_deps.py`** 中 `_update_profile_patch` 的用例需要一个能 `import yaml` 的解释器（该脚本把 YAML 处理下沉到 venv 子进程执行，因此测试也要模拟「目标 venv 带 PyYAML」）。它按三级顺序自动就绪，无需手工指定：
  1. 当前 pytest 解释器本身就是带 PyYAML 的 venv python（即上面 `.venv/bin/python` 路径，推荐）；
  2. 环境变量 `FACADE_PYTHON` 指向的 facade 解释器（CI/证据用例约定）；
  3. 前两者都不满足时，用系统 `python3 -m venv` 建临时 venv 并 `pip install PyYAML`（需联网）。

  三条都失败时，测试会给出**一条**明确中文指引（含「激活 venv / 设 `FACADE_PYTHON` / 联网」三种补法），而不是散落的大面积 failed。
- **TS 证据用例**（`tests/host/bridge*.test.ts` 等）需要真实可用的 facade：设 `FACADE_PYTHON=<venv>/bin/python` 与 `PYTHONPATH=python/src`，缺任一项都会在 `requireFacade()` 显式报错，不会静默 skip。

## 微信推送（S4）

- 双闸：`tools/pre-execute` 对 `wewrite_push_draft` 返回逐次 `ask`（第一闸），工具
  `execute` 内做业务状态复验（第二闸），不做第二次审批证明。
- 逐篇确认：`wechat/pushDraft` 把固定 `runId/intentId/expectedVersion` 经
  `agent.followup` 入队进入真实 open turn，由宿主正常调度走 ask → guard → execute。
- 发布白名单：仅令牌 / 正文图片上传 / 封面素材上传 / `draft/add` / `draft/get`；
  无 `freepublish`、`mass/send` 等群发端点。
- `dry-run`（默认 `publishTransport: fake`）走与真实链路相同的 prepare/ask/复验/journal，
  结果带明显假 mediaId，真实微信调用计数恒为零。
- 凭据只在通过双闸后从 credentials 取出，经私有 stdin 传给 facade；不写会话/日志/argv。

真实微信验收需用户单次批准后在公众平台核对（有真实 mediaId、正文/封面可核对、无群发）；
缺账号条件时该项记「待验证」。
