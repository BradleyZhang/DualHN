---
title: 'Google Antigravity ACP 使用“custom-agent”时每 token 消耗 4 倍配额'
date: 2026-11-30T10:49:13+08:00
draft: false
source: "Hacker News"
originalTitle: '[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 · Issue #1890 · google-antigravity/antigravity-cli · GitHub'
originalUrl: "https://github.com/google-antigravity/antigravity-cli/issues/1890"
hnUrl: ""
points: 
comments: 
---

> ### Antigravity CLI Version

### Antigravity CLI 版本

> 1.5.17 (regressed vs 1.5.16)

1.5.17（较 1.5.16 版本出现回归）

> ### Environment Context

请提供需要翻译的英文原文内容。

> - **OS:** Linux x86\_64 (Fedora 45)
> - **Shell:** bash
> - **Terminal Emulator:** not applicable (reproduced via headless `agy acp` stdio client)
> - **Runtime Version:** Antigravity CLI 1.5.16 vs 1.5.17 (consumer OAuth plan, Gemini Models)
> - **Hardware Details:** x86\_64 desktop, single isolated process per run (no concurrent sessions)

- **操作系统:** Linux x86_64 (Fedora 45)
- **Shell:** bash
- **终端模拟器:** 不适用 (通过无头 `agy acp` stdio 客户端重现)
- **运行时版本:** Antigravity CLI 1.5.16 vs 1.5.17 (consumer OAuth 计划, Gemini 模型)
- **硬件详情:** x86_64 桌面, 每次运行单个隔离进程 (无并发会话)

> ### Steps to Reproduce

### 复现步骤

> **Summary**

**摘要**

> Starting in `agy` **1.5.17**, running `agy acp --agent <custom-agent>` consumes **exactly 4.00× Gemini weekly and 5-hour quota per token** compared to **1.5.16** on the exact same custom agent, model, and prompt. On the default agent (`agy acp` without `--agent`), 1.5.16 and 1.5.17 consume the exact same quota per token. Nothing in the 1.5.17 release notes mentions a 4× multiplier for custom agents.

从 `agy` **1.5.17** 开始，运行 `agy acp --agent <custom-agent>` 在完全相同的自定义 Agent、模型和提示词上，每 token 所消耗的 Gemini 每周和 5 小时配额为 **完全 4.00×**，相比 **1.5.16**。

在使用默认 Agent（`agy acp` 不带 `--agent`）时，`agy acp` 的 1.5.16 和 1.5.17 版本在每个 token 的配额消耗上完全相同。

在 1.5.17 版本说明中，并未提及对自定义 Agent 的 **4×** 乘数。

> **Minimal reproduction**

**最小复现**

> 1. Create an empty directory with a `.git/` folder and a minimal custom agent (no tools, minimal 1-line prompt) at `.agents/agents/notools-custom.md`:
> 	```
> 	---
> 	name: notools-custom
> 	description: Minimal custom agent with no tools
> 	mainAgent: true
> 	subagent: false
> 	tools: []
> 	inheritCustomizations: false
> 	excludeDefaultComponents: true
> 	---
> 	You are a terse assistant. Answer directly.
> 	```
> 2. Check baseline quota until two consecutive reads agree:
> 	```shell
> 	AGY_CLI_DISABLE_AUTO_UPDATE=1 agy -p "/usage" --output-format json
> 	```
> 	Record `remaining_fraction` for `gemini-weekly` and `gemini-5h` under `Gemini Models`.
> 3. Run one turn against `agy acp --agent notools-custom` with `Gemini 4 Neon (XHigh)` using a minimal stdio ACP client (`initialize` → `authenticate` → `session/new` with `mcpServers: []` and no `_meta` → `session/set_model` → `session/prompt`, then exit):
> 	```python
> 	import json, os, subprocess, sys, threading
> 	binary, work, prompt = sys.argv[1], sys.argv[2], sys.argv[3]
> 	extra = sys.argv[4:]  # e.g. ["--agent", "notools-custom"]
> 	proc = subprocess.Popen(
> 	    [binary, "acp", *extra], cwd=work,
> 	    env={**os.environ, "AGY_CLI_DISABLE_AUTO_UPDATE": "1"},
> 	    stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL,
> 	    text=True, bufsize=1,
> 	)
> 	results, lock, nid = {}, threading.Condition(), [0]
> 	def send(obj):
> 	    proc.stdin.write(json.dumps(obj) + "\n")
> 	    proc.stdin.flush()
> 	def req(method, params):
> 	    nid[0] += 1
> 	    rid = nid[0]
> 	    send({"jsonrpc": "2.0", "id": rid, "method": method, "params": params})
> 	    with lock:
> 	        while rid not in results:
> 	            lock.wait(timeout=300)
> 	        return results.pop(rid)
> 	def reader():
> 	    for line in proc.stdout:
> 	        msg = json.loads(line)
> 	        if "method" in msg and "id" in msg:
> 	            send({"jsonrpc": "2.0", "id": msg["id"], "error": {"code": -32601, "message": "unsupported"}})
> 	        elif "id" in msg:
> 	            with lock:
> 	                results[msg["id"]] = msg
> 	                lock.notify_all()
> 	threading.Thread(target=reader, daemon=True).start()
> 	try:
> 	    init = req("initialize", {"protocolVersion": 1, "clientCapabilities": {"fs": {"readTextFile": False, "writeTextFile": False}, "terminal": False}})
> 	    methods = (init.get("result") or {}).get("authMethods") or []
> 	    if methods:
> 	        req("authenticate", {"methodId": methods[0]["id"]})
> 	    res = req("session/new", {"cwd": work, "mcpServers": []})["result"]
> 	    sid = res["sessionId"]
> 	    pick = next(m["modelId"] for m in res["models"]["availableModels"] if "Neon (XHigh)" in m["name"])
> 	    req("session/set_model", {"sessionId": sid, "modelId": pick})
> 	    req("session/prompt", {"sessionId": sid, "prompt": [{"type": "text", "text": prompt}]})
> 	    print("session:", sid)
> 	finally:
> 	    proc.terminate()
> 	    proc.wait(timeout=10)
> 	```
> 	Prompt used (with a fresh UUID nonce per run to avoid caching):
> 	> `Nonce <uuid>. List the first 25 prime numbers, give their sum, and state in one sentence why 1 is not prime. Then stop.`
> 4. Re-read `AGY_CLI_DISABLE_AUTO_UPDATE=1 agy -p "/usage" --output-format json` until two consecutive reads agree, and compare the quota delta against the token usage recorded in `~/.gemini/antigravity-cli/conversations/<session>.db` (`gen_metadata`).
> 5. Repeat step 2–4 with `agy` **1.5.16** vs **1.5.17**, and as a control without `--agent` (default agent).

1. 创建一个空目录，其中包含一个 `.git/` 文件夹，并在 `.agents/agents/notools-custom.md` 中放置一个最小化的自定义 agent（无 tools，最小化 1 行 prompt）：
	```
	---
	name: notools-custom
	description: Minimal custom agent with no tools
	mainAgent: true
	subagent: false
	tools: []
	inheritCustomizations: false
	excludeDefaultComponents: true
	---
	You are a terse assistant. Answer directly.
	```
2. 检查基线配额，直到连续两次读取结果一致：
	```shell
	AGY_CLI_DISABLE_AUTO_UPDATE=1 agy -p "/usage" --output-format json
	```
	记录 `Gemini Models` 下的 `gemini-weekly` 和 `gemini-5h` 的 `remaining_fraction`。
3. 使用一个最小化的 stdio ACP 客户端（依次执行 `initialize` → `authenticate` → `session/new`，其中 `mcpServers: []` 且不包含 `_meta` → `session/set_model` → `session/prompt`，然后退出），针对 `agy acp --agent notools-custom` 运行一轮，并使用 `Gemini 4 Neon (XHigh)`：
	```python
	import json, os, subprocess, sys, threading
	binary, work, prompt = sys.argv[1], sys.argv[2], sys.argv[3]
	extra = sys.argv[4:]  # e.g. ["--agent", "notools-custom"]
	proc = subprocess.Popen(
	    [binary, "acp", *extra], cwd=work,
	    env={**os.environ, "AGY_CLI_DISABLE_AUTO_UPDATE": "1"},
	    stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL,
	    text=True, bufsize=1,
	)
	results, lock, nid = {}, threading.Condition(), [0]
	def send(obj):
	    proc.stdin.write(json.dumps(obj) + "\n")
	    proc.stdin.flush()
	def req(method, params):
	    nid[0] += 1
	    rid = nid[0]
	    send({"jsonrpc": "2.0", "id": rid, "method": method, "params": params})
	    with lock:
	        while rid not in results:
	            lock.wait(timeout=300)
	        return results.pop(rid)
	def reader():
	    for line in proc.stdout:
	        msg = json.loads(line)
	        if "method" in msg and "id" in msg:
	            send({"jsonrpc": "2.0", "id": msg["id"], "error": {"code": -32601, "message": "unsupported"}})
	        elif "id" in msg:
	            with lock:
	                results[msg["id"]] = msg
	                lock.notify_all()
	threading.Thread(target=reader, daemon=True).start()
	try:
	    init = req("initialize", {"protocolVersion": 1, "clientCapabilities": {"fs": {"readTextFile": False, "writeTextFile": False}, "terminal": False}})
	    methods = (init.get("result") or {}).get("authMethods") or []
	    if methods:
	        req("authenticate", {"methodId": methods[0]["id"]})
	    res = req("session/new", {"cwd": work, "mcpServers": []})["result"]
	    sid = res["sessionId"]
	    pick = next(m["modelId"] for m in res["models"]["availableModels"] if "Neon (XHigh)" in m["name"])
	    req("session/set_model", {"sessionId": sid, "modelId": pick})
	    req("session/prompt", {"sessionId": sid, "prompt": [{"type": "text", "text": prompt}]})
	    print("session:", sid)
	finally:
	    proc.terminate()
	    proc.wait(timeout=10)
	```
	使用的 prompt（每次运行都使用新的 UUID nonce 以避免缓存）：
	> `Nonce <uuid>. 列出前 25 个质数，给出它们的和，并用一句话说明为什么 1 不是质数。然后停止。`
4. 重新读取 `AGY_CLI_DISABLE_AUTO_UPDATE=1 agy -p "/usage" --output-format json`，直到连续两次读取结果一致，并将配额变化与记录在 `~/.gemini/antigravity-cli/conversations/<session>.db` (`gen_metadata`) 中的 token 使用量进行比较。
5. 使用 `agy` **1.5.16** 与 **1.5.17** 重复步骤 2–4，并作为对照，不使用 `--agent`（默认 agent）。

> ### Expected Behavior

### 预期行为

> A custom agent with no tools and a minimal prompt should draw Gemini quota at the same per-token rate in 1.5.17 as in 1.5.16 and as the default agent (~$6.00 API-equivalent per weekly percentage point on Gemini 4 Neon).

一个不使用任何工具且 prompt 极简的自定义 agent，在 1.5.17 中消耗 Gemini 配额时的每 token 计费率，应与 1.5.16 中相同，也应与默认 agent 相同（在 Gemini 4 Neon 上约合每周每个百分点 6.00 美元的 API 等值成本）。

> ### Actual Behavior / Error Screenshots

### 实际行为 / 错误截图

> In 1.5.17, `--agent notools-custom` draws **exactly 4.00×** the Gemini weekly and 5-hour quota per token compared to 1.5.16 and compared to the default agent in 1.5.17.

在 1.5.17 中，`--agent notools-custom` 消耗的 Gemini 每周和 5 小时每 token 配额，是 1.5.16 以及 1.5.17 中默认 agent 的 **正好 4.00×**。

> Normalizing each run by native Neon token usage at API rates ($3/M uncached input, $15/M output; 0 cached tokens on fresh sessions):

按 Neon 原生 token 用量及 API 费率（$3/M 未缓存输入，$15/M 输出；全新会话 0 个缓存 tokens）标准化每次运行：

> | Run | `agy` version | `agentScript` | `streamGenerateContent` calls | Native Neon tokens (in / out) | API equiv. ($) | Weekly Δ (pp) | 5h Δ (pp) | $/weekly pp | Relative burn |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | `agy acp --agent notools-custom` | 1.5.16 | `true` | 2 | 740 / 2,441 (2,307 thinking + 134 resp.) | $0.038835 | 0.006470 pp | 0.025886 pp | **$6.0022** | 1.00× |
> | `agy acp --agent notools-custom` | 1.5.17 | `true` | 2 | 737 / 3,066 (2,924 thinking + 142 resp.) | $0.048201 | 0.032133 pp | 0.128532 pp | **$1.5001** | **4.001×** |
> | `agy acp` (default agent, run 1) | 1.5.16 | `false` | 2 | 12,007 / 2,868 | $0.079041 | 0.013173 pp | 0.052696 pp | **$6.0004** | 1.00× |
> | `agy acp` (default agent, run 2) | 1.5.16 | `false` | 2 | 12,009 / 2,741 | $0.077142 | 0.012857 pp | 0.051421 pp | **$6.0001** | 1.00× |
> | `agy acp` (default agent, run 1) | 1.5.17 | `false` | 2 | 12,001 / 3,317 | $0.085758 | 0.014293 pp | 0.057173 pp | **$5.9999** | 1.00× |
> | `agy acp` (default agent, run 2) | 1.5.17 | `false` | 2 | 12,003 / 3,014 | $0.081219 | 0.013536 pp | 0.054145 pp | **$6.0001** | 1.00× |

| 运行 | `agy` 版本 | `agentScript` | `streamGenerateContent` 调用次数 | Native Neon tokens（输入 / 输出） | API 等价费用 ($) | 每周 Δ (pp) | 5h Δ (pp) | $/每周 pp | 相对消耗 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `agy acp --agent notools-custom` | 1.5.16 | `true` | 2 | 740 / 2,441（2,307 thinking + 134 resp.） | $0.038835 | 0.006470 pp | 0.025886 pp | **$6.0022** | 1.00× |
| `agy acp --agent notools-custom` | 1.5.17 | `true` | 2 | 737 / 3,066（2,924 thinking + 142 resp.） | $0.048201 | 0.032133 pp | 0.128532 pp | **$1.5001** | **4.001×** |
| `agy acp`（默认 agent，第 1 次运行） | 1.5.16 | `false` | 2 | 12,007 / 2,868 | $0.079041 | 0.013173 pp | 0.052696 pp | **$6.0004** | 1.00× |
| `agy acp`（默认 agent，第 2 次运行） | 1.5.16 | `false` | 2 | 12,009 / 2,741 | $0.077142 | 0.012857 pp | 0.051421 pp | **$6.0001** | 1.00× |
| `agy acp`（默认 agent，第 1 次运行） | 1.5.17 | `false` | 2 | 12,001 / 3,317 | $0.085758 | 0.014293 pp | 0.057173 pp | **$5.9999** | 1.00× |
| `agy acp`（默认 agent，第 2 次运行） | 1.5.17 | `false` | 2 | 12,003 / 3,014 | $0.081219 | 0.013536 pp | 0.054145 pp | **$6.0001** | 1.00× |

> Notes:

备注：

> - This is unrelated to [\[Bug\]: agy CLI: when the background safety pre-check hits HTTP 429, every tool call is re-reviewed by a larger model and silently drains the plan's 5-hour and weekly quota (about 2.6x normal burn rate) #1886](https://github.com/google-antigravity/antigravity-cli/issues/1886) (safety monitor 429 escalation) and [\[Bug\]: agy acp 1.5.17 resumes another live process's conversation at startup, and a new session can get that conversation's MCP server #1872](https://github.com/google-antigravity/antigravity-cli/issues/1872)/[\[Bug\]: 1.5.17 print-mode / concurrent CLI startup auto-resumes live conversations (server.go:5311), causing exponential fork-bomb and runaway spend #1884](https://github.com/google-antigravity/antigravity-cli/issues/1884) (startup conversation resume): every run used zero tools, made zero safety-monitor calls, logged zero 429s and zero conversation resumes, and made exactly 2 `streamGenerateContent` calls (title generation + main turn).
> - Is this 4× quota weighting for custom agents an unintended regression in 1.5.17, or an intentional (currently undocumented) change?

- 这与 [\[Bug\]: agy CLI: 当后台安全预检遇到 HTTP 429 时，每次工具调用都会由更大模型重新审查，并悄悄消耗方案的 5 小时和每周配额（约为正常消耗速率的 2.6 倍） #1886](https://github.com/google-antigravity/antigravity-cli/issues/1886)（安全监控器 429 升级）以及 [\[Bug\]: agy acp 1.5.17 启动时恢复另一个活跃进程的对话，且新会话可能获取该对话的 MCP 服务器 #1872](https://github.com/google-antigravity/antigravity-cli/issues/1872)/[\[Bug\]: 1.5.17 print-mode / 并发 CLI 启动自动恢复活跃对话 (server.go:5311)，导致指数级 fork-bomb 和失控支出 #1884](https://github.com/google-antigravity/antigravity-cli/issues/1884)（启动时对话恢复）无关：每次运行均使用零工具、发起零安全监控器调用、记录零 429 和零对话恢复，且仅发起恰好 2 次 `streamGenerateContent` 调用（标题生成 + 主轮次）。
- 1.5.17 中针对自定义 Agent 的 4× 配额权重是意外的回归，还是有意为之（但目前未文档化）的变更？

> ### Logs & Configurations

### 日志与配置

> Relevant lines from `~/.gemini/antigravity-cli/log/acp-server-*.log` for the two `--agent notools-custom` runs:

在 `~/.gemini/antigravity-cli/log/acp-server-*.log` 文件中，对于两个 `--agent notools-custom` 运行的相关行：

> **1.5.16:**

1.5.16：

```
Language server version: 1.5.16
Creating new cascade trajectory (agentScript=true)
# Exactly 2 streamGenerateContent calls in the log; 0 monitor calls; 0 resumes.
```

> **1.5.17:**

**1.5.17:**

```
Language server version: 1.5.17
Creating new cascade trajectory (agentScript=true)
# Exactly 2 streamGenerateContent calls in the log; 0 monitor calls; 0 resumes.
```

> Agent file (`.agents/agents/notools-custom.md`):

Agent 文件 (`.agents/agents/notools-custom.md`)：

```
---
name: notools-custom
description: Minimal custom agent with no tools
mainAgent: true
subagent: false
tools: []
inheritCustomizations: false
excludeDefaultComponents: true
---
You are a terse assistant. Answer directly.
```

> ---

您提供的消息中没有可翻译的正文内容，请发送需要翻译的英文原文。

> ## Comments

## 评论

> > **lolmatikx** ·
> > 
> > Experiencing this too. 5-hour Usage limits drained in 45 minutes Vs 4-5 hours before.

> **lolmatikx** ·
>
> 也遇到这个问题。5 小时使用限额在 45 分钟内耗尽，而之前可使用 4-5 小时。

> > **Pgooone** ·
> > 
> > Experiencing this too. 5-hour Usage limits drained in 10 minutes Vs 4-5 hours before.

> **Pgooone** ·
> 5-hour 使用限制在 10 minutes 内已耗尽， 而之前为 4-5 hours。

> > **uni1k** ·
> > 
> > 我是使用了一个完整的五小时配额，然后周配额也清空了，我记得在五小时配额使用之前当时周配额还有一半以上的。

这段内容已经是中文，无需翻译。请提供需要翻译的英文技术文档，或说明你希望我把这段中文翻译成哪种语言。

> > **EricGao-Byte** ·
> > 
> > Experiencing this too。

> **EricGao-Byte** ·
>
> 我也遇到了这个问题。

> > **dbrenzis** ·
> > 
> > same

> **dbrenzis** ·
> 同问

> > **yaoshengzhe** ·
> > 
> > This is intentional, not a regression. Conversations run by a custom agent (`.agents/agents/*`, plugin agents, and their subagents) are billed as custom-agent requests, which draw quota at a higher rate than the default agent. The default agent and built-in agents are unchanged.
> > 
> > For the standard rate, run without `--agent` and put your instructions in rules (`AGENTS.md`/`GEMINI.md`) or skills.

**yaoshengzhe** ·

这是有意为之，而非回归。由自定义代理 (`.agents/agents/*`、插件代理及其子代理）进行的对话被计入自定义代理请求，消耗比默认代理更高的配额率。默认代理和内置代理保持不变。

对于标准速率，请不使用 `--agent` 并将您的指令放在规则文件 (`AGENTS.md`/`GEMINI.md`) 或技能中。

> > **temporaryfix** ·
> > 
> > How can I budget if you change the price / utility of tokens like this? Where did you give warning? Would you like to be on the receiving end of this as a customer? No? Well then perhaps consider that we don't like it either.

> **temporaryfix** ·
> 
> 如果你这样更改 Token 的价格/效用，我该如何做预算？你在哪里发出过警告？你愿意作为客户承受这种对待吗？不愿意？那么请考虑一下，我们也不喜欢这样。

> > **nxtvoid** ·
> > 
> > google being google

> **nxtvoid** ·
> 
> google 仍是 google

> > **jin2lv** ·
> > 
> > The best Coding Agent harness is up for debate. The worst one isn't.  
> > At this point, the model team deserves an apology from the harness team.

> **jin2lv** ·

The best Coding Agent harness 存在争议。最差的一个不容置疑。此时 model team 理应获得 harness team 的道歉。

> > **lysanderboomer** ·
> > 
> > Defeat from the jaws of victory yet again, Google.

> **lysanderboomer** ·
> 
> 又是从胜利的牙缝中败给 Google。

> > **zeyangl** ·
> > 
> > 这啥畜生行为？ Got possesed by that misanthropic virus?

> **zeyangl** ·

> 这是什么野兽行为？ 我被那个不爱人的病毒控制了吗？

> > **aberoham** ·
> > 
> > I checked for the reported 4x difference on one Gemini Enterprise Plus project and didn't see it.
> > 
> > I ran agy 1.5.20 six times on Gemini 4 Neon (Medium), with about 150 seconds between runs. I alternated the default agent with a minimal custom agent (`tools: []`, `mainAgent: true`, `subagent: false`) selected with `--agent`. The custom runs sent about 7,000 fewer prompt tokens. The request logs omit the system prompt, so that drop is my only server-side sign of which agent ran.
> > 
> > The project exports its pooled Antigravity allowance to Cloud Monitoring as `discoveryengine.googleapis.com/quota/ratev2/agentic_wtu_tier_enterprise_plus_pp_weekly_regional/net_usage`. From the console total, one unit is about $0.000002. I matched each logged response to the counter's rise in that minute. I left out the first run, because the counter was still rising from the minute before and I couldn't separate it.
> > 
> > | Invocation | Uncached input | Cached input | Output + thinking | Response-minute rise (units) | Token-based estimate (units) |
> > | --- | --- | --- | --- | --- | --- |
> > | custom | 11,233 | 0 | 198 | 17,142 | 18,335 |
> > | default | 2,057 | 16,141 | 110 | 4,788 | 5,121 |
> > | custom | 11,241 | 0 | 236 | 17,420 | 18,632 |
> > | default | 10,004 | 8,192 | 154 | 15,684 | 16,775 |
> > | custom | 11,242 | 0 | 280 | 17,730 | 18,963 |
> > 
> > The estimates assume $3 per million uncached input tokens, $0.15 per million cached input tokens and $15 per million output tokens, including thinking. Every run, default or custom, came in at 0.935 of its estimate. In the following minute the counter rose another 845 to 3,074 units, with no logged response, after both kinds of run. All six responses were logged as `quotaType: REGULAR_QUOTA`.
> > 
> > So on this Enterprise Plus project, custom-agent requests drew the same allowance per token as default-agent requests. The counter is pooled, so this is a small sample rather than an exact charge per request, and I can't say anything about consumer plans. It would help if the docs said which plans the higher rate applies to.
> > 
> > I checked because my Claude Code plugin runs agy without `--agent` ([https://github.com/aberoham/contained-antigravity](https://github.com/aberoham/contained-antigravity)).

**aberoham** ·

我在 Gemini Enterprise Plus 项目上检查了报告的 4 倍差异，但没有看到。

我用 agy 1.5.20 六次在 Gemini 4 Neon（Medium）上运行，间隔大约 150 秒。我交替使用默认代理和一个最小化的自定义代理（`tools: []`，`mainAgent: true`，`subagent: false`），通过 `--agent` 选定。自定义运行比默认运行少约 7,000 个提示词。请求日志省略了系统提示，所以这种减少是我唯一能从服务器端判断哪个代理执行的迹象。

该项目将其聚合的 Antigravity allowance 导出至 Cloud Monitoring 为 `discoveryengine.googleapis.com/quota/ratev2/agentic_wtu_tier_enterprise_plus_pp_weekly_regional/net_usage`。从控制台总计来看，一单位大约是 $0.000002。我将每个记录的响应与该分钟的计数器上升相匹配。我跳过了第一条运行，因为计数器仍在前一分钟上升，我无法分离它。

| Invocation | Uncached input | Cached input | Output + thinking | Response-minute rise (units) | Token-based estimate (units) |
| --- | --- | --- | --- | --- | --- |
| custom | 11,233 | 0 | 198 | 17,142 | 18,335 |
| default | 2,057 | 16,141 | 110 | 4,788 | 5,121 |
| custom | 11,241 | 0 | 236 | 17,420 | 18,632 |
| default | 10,004 | 8,192 | 154 | 15,684 | 16,775 |
| custom | 11,242 | 0 | 280 | 17,730 | 18,963 |

估算假设每百万个未缓存输入令牌 $3，每百万缓存输入令牌 $0.15，每百万输出令牌（包括思考）$15。每一次运行，无论默认还是自定义，都只占其估算值的 93.5%。接下来的一分钟计数器又上升了 845 到 3,074 个单位，没有记录响应，在两类运行之后。所有六个响应都被记录为 `quotaType: REGULAR_QUOTA`。

所以在这个 Enterprise Plus 项目上，自定义代理的请求每单位获取的额度与默认代理请求相同。计数器是聚合的，所以这只是小样本，而不是每个请求的精确收费，我无法说关于消费者计划的情况。如果文档说明高额率适用的计划是什么，就会很有帮助。

我检查是因为我的 Claude Code 插件在不使用 `--agent` 时运行 agy ([https://github.com/aberoham/contained-antigravity](https://github.com/aberoham/contained-antigravity))。

> > **wbkepler** ·
> > 
> > Confirming on **`agy 1.5.17`** (Windows x86\_64, Gemini pool) that running workers via **headless `agy -p`** (no `--agent` / `--agents`, role loaded via `SKILL.md`) avoids the 4× quota bug and tracks cleanly at **~1.0×** normal consumption.
> > 
> > ### 1\. Quota Check (33-minute headless `agy -p` run, `+$17.67` spend)
> > 
> > | Metric | Expected at `1×` | Would be at `4×` | Actual Observed | vs. `1×` Baseline |
> > | --- | --- | --- | --- | --- |
> > | **5-hour quota used** | `~2.95%` | `~11.8%` | **`3.1%`** (`93.0% → 89.9%`) | **`1.05×`** (~74% lower than `4×`) |
> > | **Weekly quota used** | `~0.74%` | `~2.95%` | **`1.0%`** (`25.6% → 24.6%`)\* | **Normal** (~66% lower than `4×`) |
> > 
> > *\*Includes coordinator turns and normal active-lease reservation jitter.*
> > 
> > ### 2\. Built-in Subagents vs. Headless `agy -p` + `SKILL`
> > 
> > | Metric | Built-in Subagents (5 workers, stopped early) | Headless `agy -p` + `SKILL` (4 workers) | Difference |
> > | --- | --- | --- | --- |
> > | **Total tokens** | `86.69M` | `38.18M` | **`-56.0%`** |
> > | **Avg tokens / step** | `258.0K` (`336` steps) | `168.2K` (`227` steps) | **`-34.8%`** |
> > | **Peak tokens / step** | `532.3K` | `424.3K` | **`-20.3%`** |
> > | **Prompt cache hit rate** | `97.3%` | `96.8%` | `-0.5 pp` (healthy) |
> > 
> > ### 3\. Simple Per-Worker Breakdown (Headless `agy -p`, no `--agent`)
> > 
> > - **Smoke check** (`gemini-4-hydrogen-low`, 1 turn, 5.9s): `15.8K` total tokens (`70.3%` cache hit)
> > - **Worker 1** (`gemini-4-neon-medium`, done): `22` steps · `2.19M` tokens (**`5.7%`** of run) · `99.4K`/step
> > - **Worker 2** (`gemini-4-neon-medium`, done): `54` steps · `4.30M` tokens (**`11.3%`** of run) · `79.7K`/step
> > - **Worker 3** (`gemini-4-neon-high`, done): `72` steps · `9.59M` tokens (**`25.1%`** of run) · `133.2K`/step
> > - **Worker 4** (`gemini-4-neon-high`, step 79 running tests): `79` steps · `22.10M` tokens (**`57.9%`** of run) · `279.8K`/step
> > 
> > **Bottom line:** Headless `agy -p` + `SKILL.md` keeps quota burn at **`1.05×` (~1× normal)**, cuts total token volume by **`56%`**, and preserves **`~97%`** prompt caching.

> **wbkepler** ·
> 
> 在 **`agy 1.5.17`**（Windows x86\_64，Gemini 资源池）上确认，通过 **无头模式 `agy -p`** 运行 worker（无 `--agent` / `--agents`，角色通过 `SKILL.md` 加载）可规避 4× 配额 Bug，并能干净地维持在约 **1.0×** 的正常消耗水平。
> 
> ### 1. 配额核查（33 分钟无头 `agy -p` 运行，花费 `+$17.67`）
> 
> | 指标 | `1×` 时预期 | `4×` 时将达 | 实际观测值 | 对比 `1×` 基线 |
> | --- | --- | --- | --- | --- |
> | **5 小时配额已用** | `~2.95%` | `~11.8%` | **`3.1%`** (`93.0% → 89.9%`) | **`1.05×`** （比 `4×` 低约 74%） |
> | **周配额已用** | `~0.74%` | `~2.95%` | **`1.0%`** (`25.6% → 24.6%`)\* | **正常** （比 `4×` 低约 66%） |
> 
> *\*包含协调器轮次和正常的活跃租约预留抖动。*
> 
> ### 2. 内置 Subagent 对比 无头 `agy -p` + `SKILL`
> 
> | 指标 | 内置 Subagent（5 个 worker，提前停止） | 无头 `agy -p` + `SKILL`（4 个 worker） | 差异 |
> | --- | --- | --- | --- |
> | **总 Token 数** | `86.69M` | `38.18M` | **`-56.0%`** |
> | **平均 Token / 步** | `258.0K` (`336` 步) | `168.2K` (`227` 步) | **`-34.8%`** |
> | **峰值 Token / 步** | `532.3K` | `424.3K` | **`-20.3%`** |
> | **提示缓存命中率** | `97.3%` | `96.8%` | `-0.5 pp`（健康） |
> 
> ### 3. 简单的每 Worker 明细（无头 `agy -p`，无 `--agent`）
> 
> - **冒烟测试** (`gemini-4-hydrogen-low`, 1 轮, 5.9s)：`15.8K` 总 Token (`70.3%` 缓存命中)
> - **Worker 1** (`gemini-4-neon-medium`, 已完成)：`22` 步 · `2.19M` Token（**运行占比 `5.7%`**） · `99.4K`/步
> - **Worker 2** (`gemini-4-neon-medium`, 已完成)：`54` 步 · `4.30M` Token（**运行占比 `11.3%`**） · `79.7K`/步
> - **Worker 3** (`gemini-4-neon-high`, 已完成)：`72` 步 · `9.59M` Token（**运行占比 `25.1%`**） · `133.2K`/步
> - **Worker 4** (`gemini-4-neon-high`, 步骤 79 正在运行测试)：`79` 步 · `22.10M` Token（**运行占比 `57.9%`**） · `279.8K`/步
> 
> **结论：** 无头 `agy -p` + `SKILL.md` 将配额消耗控制在 **`1.05×`（约 1× 正常水平）**，总 Token 量降低 **`56%`**，并保持 **`~97%`** 的提示缓存命中率。

> > **anxkhn** ·
> > 
> > i wrote an open letter to google covering this issue along with the gemini cli shutdown and the third-party rules. the ask on this one is simple: announce quota changes in the release notes before they bill people. letter with sources: [https://labs.anaskhan.me/open-letter/](https://labs.anaskhan.me/open-letter/) (video thread: [https://x.com/AnxKhn/status/2127112418094641219](https://x.com/AnxKhn/status/2127112418094641219))

> **anxkhn** ·
> 
> 我写的一封针对 Google 的公开信涵盖此问题并涉及 Gemini CLI 停运和第三方规则。这次请求很简单：在发布说明中宣布配额变更，在他们开票之前。含来源的信：[https://labs.anaskhan.me/open-letter/](https://labs.anaskhan.me/open-letter/) (视频串: [https://x.com/AnxKhn/status/2127112418094641219](https://x.com/AnxKhn/status/2127112418094641219))

> > **MetcalfSolutions** ·
> > 
> > Seeing the same issue on 1.5.17, and it's a serious step in the wrong direction. One carbon and four hydrogens make methane. That's fitting, because this 4× quota burn stinks of it.
> > 
> > Charging 4× quota for third-party tools or external harnesses is one thing, assuming it's actually announced. Silently burning 4× quota just for running a named agent inside the native harness is hard to justify, and slipping it into a minor release without a single mention in the changelog is worse. That's core, first-party functionality getting penalized out of nowhere.
> > 
> > Can the team give a straight answer on whether this agentScript=true weighting is a bug or an intentional change? If it's intentional, why is native --agent functionality being charged 4×?

> **MetcalfSolutions** ·
> 
> 在 1.5.17 版本中看到了同样的问题，这完全是朝着错误的方向迈出的一大步。一个碳原子加四个氢原子组成甲烷。这很贴切，因为这 4 倍的配额消耗闻起来就像甲烷一样臭。
> 
> 对第三方工具或外部 harness 收取 4 倍配额是一回事，前提是真正对外公告了。仅仅因为在原生 harness 内运行一个命名代理就悄悄烧掉 4 倍配额，这很难让人信服，而且在次要版本发布中偷偷加入却在 changelog 中只字未提，这更糟糕。这是核心的、第一方的功能毫无征兆地被惩罚了。
> 
> 团队能否就 `agentScript=true` 这种加权究竟是 bug 还是有意为之给个明确答复？如果是有意为之，为什么原生的 `--agent` 功能要被收取 4 倍费用？

> > **Eneasf** ·
> > 
> > Same here. Quota burned without any notice...

> **Eneasf** ·
> 
> 我也是。配额在没有任何通知的情况下就已用尽...

> > **epiphanizer** ·
> > 
> > > This is intentional, not a regression. Conversations run by a custom agent (`.agents/agents/*`, plugin agents, and their subagents) are billed as custom-agent requests, which draw quota at a higher rate than the default agent. The default agent and built-in agents are unchanged.
> > > 
> > > For the standard rate, run without `--agent` and put your instructions in rules (`AGENTS.md`/`GEMINI.md`) or skills.
> > 
> > You guys are getting ratioed, and deserve it.

> **epiphanizer** ·
> 
> > 这是有意为之，不是倒退。对话由自定义 agent（`.agents/agents/*`、 plugin agents 及其 subagents）运行被计费为 custom-agent 请求，这些请求的 quota 消耗速率高于默认 agent。默认 agent 和内置 agents 没有变化。
> > 
> > 对于标准速率，运行时不使用 `--agent` 并将您的指令放在 rules（`AGENTS.md`/`GEMINI.md`）或 skills 中。
> 
> 你们被比例限制，理所当然。

> > **LeoNatan** ·
> > 
> > Yall be careful not to get your entire Google accounts banned for having opinions! 🤣

**LeoNatan · 大家小心别因为发表观点导致整个 Google 账号被封禁！🤣**
