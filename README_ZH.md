# AgentOptSys（中文导览）

**面向 AI Agent 与系统维护者的跨平台、非特异性系统优化方向指导与高危红线框架。**

[English README](./README.md) | [Agent 接入协议 (`AGENTS.md`)](./AGENTS.md) | [机读路由索引 (`manifest.yaml`)](./manifest.yaml) | [安全与免责声明](./SECURITY.md)

---

## 项目定位

AI Agent 在执行本机或家庭网络优化时，最容易陷入两类问题：
1. **视野盲区**：遗漏高收益但隐蔽的系统级问题（如电源叠加层暗锁频、双杀毒文件过滤驱动重叠、调色 API 静默返回 `0` 但硬件未生效、IPv6 透传场景边界裸奔等）。
2. **过度优化与网文陷阱**：盲从过时的“一键调优配方”，导致现代待机（S0ix）低电保护失效、更新回滚链被毁、远程运维通道锁死或代理/VPN 多平面冲突。

**AgentOptSys** 不提供面向具体机型、特定路由器型号或特定软件的一键脚本，而是沉淀**普适性、OS/协议原生原语级的优化方向与不可逾越的高危红线**，帮助 AI Agent 在面对任意一台陌生设备时，知道**该查什么、如何权衡、何时必须止步、哪些底线绝不能碰**。

---

## 核心双支柱架构

仓库在顶层明确拆分为两大平行体系，内部按平台分区：

- **`guides/`（优化指导）**：按平台提供「适用信号 → **何时不要优化（止步条件）** → 只读探索方向 → 权衡决策树 → 分层验收标准 → 关联红线」。
- **`redlines/`（高危红线）**：全仓唯一的红线真值源（SSOT），按严格三级编码管理：
  - **`P0`（严禁逾越）**：可能导致锁死、失联、数据损坏、严重提权面或未备恢复密钥的致命操作。
  - **`P1`（条件陷阱）**：在特定共存或硬件前提下极易翻车，必须前置验证并转人工确认（HITL）。
  - **`P2`（伪优化 / 反模式）**：零收益或负收益的常见调优误区，Agent 应主动劝阻。
- **防绕过机制**：每份 `guides/` 文档顶部均内联对应的 `P0/P1` 红线速览，确保 Agent 即使只读取单份指南也无法跳过红线约束。

---

## 仓库内容总览（v1.0 实战核心版）

v1.0 刻意只收录经过真实多轮实操、翻车回滚与重启验收的实战平台，拒绝用通用 AI 八股文注水。核心正文统一采用英文编写以面向国际开源社区与通用 Agent 生态，下表提供中文索引：

| 平台 / 场景层 | 优化指导 (`guides/`) | 高危红线 (`redlines/`) | 覆盖的核心方向 |
| :--- | :--- | :--- | :--- |
| **通用方法论** | [`guides/_common/methodology.md`](./guides/_common/methodology.md) | [`redlines/_common.md`](./redlines/_common.md) | 六步闭环工作流、只读前置、ROI 与止步原则、L0→L3 排障心智模型；加密恢复密钥/带外兜底/带内远控自更新红线 |
| **场景包：多平面网络** | [`guides/_scenarios/multi-plane-networking.md`](./guides/_scenarios/multi-plane-networking.md) | [`redlines/_scenarios-networking.md`](./redlines/_scenarios-networking.md) | 物理双栈 + 虚拟网卡代理 + Overlay VPN 的路由/DNS 职责边界、无损服务恢复与 DNS 策略表巡检；虚拟平面禁绕过 DoH 红线 |
| **场景包：网络吞吐与稳定性** | [`guides/_scenarios/network-throughput-and-stability.md`](./guides/_scenarios/network-throughput-and-stability.md) | [`redlines/_scenarios-throughput.md`](./redlines/_scenarios-throughput.md) | MTU/MSS 黑洞与隧道开销、Bufferbloat 负载延迟治理（SQM/硬件卸载权衡）、网卡物理协商/Offload/TCP 栈完整性、Wi-Fi 频宽/DFS/Mesh 回程、DNS 延迟与 CDN 精准度 |
| **Windows 通用基座** | [`guides/windows-common/security-and-network.md`](./guides/windows-common/security-and-network.md)<br>[`guides/windows-common/runtime-drivers-storage.md`](./guides/windows-common/runtime-drivers-storage.md) | [`redlines/windows-common.md`](./redlines/windows-common.md) | 防火墙按唯一 GUID 收敛、Wi-Fi 加密属性审计、LLMNR/WPAD/WinRM 加固、高权限任务防提权；驱动离线回退 SOP、过滤驱动/双杀毒治理、缓存与虚拟内存基线、去 OEM 套件体验断层审计 |
| **Windows 笔记本增量** | [`guides/windows-laptop/laptop-hardware-and-power.md`](./guides/windows-laptop/laptop-hardware-and-power.md) | [`redlines/windows-laptop.md`](./redlines/windows-laptop.md) | S0ix 与电源叠加层限频排查、硬件 EC/ACPI 滞回充电原语、条件触发的显示四层模型与原生校准单主控、双卡/OEM 驱动边界 |
| **路由器与边界网关** | [`guides/router-and-gateway/boundary-wifi-and-nat.md`](./guides/router-and-gateway/boundary-wifi-and-nat.md) | [`redlines/router-and-gateway.md`](./redlines/router-and-gateway.md) | 区分封闭固件（Class A）与开源固件（Class B）；多级边界 IPv6 SPI 防火墙、云管理收敛、Wi-Fi 加密与旧 IoT 兼容权衡、Mesh 漫游与 UPnP/P2P 平衡 |

> 后续规划：`windows-desktop`、`linux-common`、`linux-server`、`linux-desktop` 将在经过真实环境实战沉淀并通过 [贡献与抽象标准](./CONTRIBUTING.md) 后逐步扩充。

---

## 快速使用方式（给你的 AI Agent）

在启动系统体检或优化会话时，直接向 Agent 发送如下指令即可：

```text
请先阅读 AgentOptSys 仓库中的 AGENTS.md 与 manifest.yaml。
先对我当前环境执行只读基线探测，按需加载匹配平台的 guides 与 redlines，
然后输出按优先级排序的优化提案（必须包含命中的红线检查、回滚方案与验收指标）。
在我逐项确认前，不要修改任何系统配置。
```

---

## 适用边界（Out of Scope）与免责声明

- **不在 v1.0 范围内**：macOS、移动端（iOS/Android）、高并发分布式集群/数据库生产调优、硬件极限超频、以及封装好的一键写配置脚本。
- **许可协议**：[MIT License](./LICENSE)。系统与网络边界修改具有固有风险，执行前请务必核对全盘加密恢复密钥、系统还原点与本地物理/带外接入兜底，详见 [SECURITY.md](./SECURITY.md)。
