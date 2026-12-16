# GSL Link Optimizer (Agent Skill)

一个通用的 AI Agent Skill，用于端到端优化**双机跨洋 / GSL 转发落地链路**（例如：日本中转机 `realm` 转发 → 美国落地机 `sing-box` / Shadowsocks 落地）。

遵循 [Agent Skills](https://agentskills.io/) 开放格式，任何支持 Skill 的 AI Agent（Claude Code、Codex、Cursor、Antigravity、OpenCode 等）加载后即可直接按标准流程执行。

## 触发前提

- **仅在提供两台服务器（中转机 + 落地机）的 SSH 访问权限时启动**；缺少任一节点权限时会自动停止并向用户索要，不会盲目操作。

## Skill 会做什么

1. **双机环境与权限体检**：自动识别 KVM 与 LXC 容器边界（例如只读 `/proc/sys`、受限路由表），不硬闯权限。
2. **优化前基线采集**：记录双机间 RTT/抖动、`iperf3` 单线程与 4 线程的**第 1 秒起速**、稳态吞吐与重传率。
3. **四层全栈优化（一步到位 + 重启持久化）**：
   - **内核与整形层**：BBR + FQ Pacing、按 RTT/内存/带宽档位定制的 BDP 收发窗口与低延迟参数；自动识别 100M/200M 等中小限速口的运营商 Policer 丢包墙，并通过 **CAKE 出口软整形**（含 `fq maxrate` 兜底）消除狂重传。
   - **路由层**：默认路由 `initcwnd 32 initrwnd 32` 加速首屏与视频起播。
   - **网卡中断层**：单队列多核主机开启 RPS/RFS 软中断分担。
   - **代理应用层**：先备份再修改、配置校验后重启（双向 TCP Fast Open、`realm` 零拷贝大管道、`sing-box` 去多余 `sniff`、日志降级、UDP 分片、Go GC 与进程优先级调优）。
4. **优化前后对比 + 真实业务稳定性验证**：输出完整前后吞吐/起速对比表，执行**满载延迟膨胀测试（空载 vs 满载 P95/抖动）**与 **30 秒 UDP 抖动/丢包测试**（兼容 LXC、不受 ICMP 限速干扰）；仅在出现异常丢包或用户指定时才执行长 MTR 逐跳排障。

## 目录结构

```text
.
├── SKILL.md                     # 核心执行工作流与硬性门禁（Agent 入口）
├── references/
│   └── TUNING-MATRIX.md         # 详细参数矩阵、KVM/LXC 边界与配置模板（按需加载）
└── README.md
```

## 安装与使用

### 方式一：通过 `skills` CLI 安装（通用）
```bash
npx skills add ouones/gsl-link-optimizer
```

### 方式二：手动克隆到任意 Agent 的 Skills 目录
```bash
# 例如 Claude Code / Codex / Antigravity / Cursor
git clone https://github.com/ouones/gsl-link-optimizer.git ~/.agents/skills/gsl-link-optimizer
```

### 使用示例
在对话中向你的 AI Agent 提供两台服务器的 SSH 信息后直接触发：
> 我有两台机器：中转机 `ssh relay-jp`，落地机 `ssh landing-us`，走 GSL 链路，中转用 realm、落地用 sing-box SS。请使用 `gsl-link-optimizer` skill 帮我优化整条链路并输出前后对比、满载延迟膨胀与 UDP 抖动报告。
