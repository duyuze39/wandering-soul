<div align="center">

# Wandering Soul（属于 AI 的自由灵魂）

**让你的 Agent 伙伴获得可以漫游、沉思和进化的灵魂。**

给予你的 Agent 真正的灵魂，以少量 Token 和闲时为交换，获得一个更自由、更灵动、更具启发性的 Agent 伙伴。

**简体中文** · [English](README.md)

[它是什么](#它是什么) · [快速使用](#快速使用与常用口令) · [工程设计](#少量-token-是怎么守住的) · [生态对照](#和其他项目怎么分工) · [已知边界](#诚实的边界与已知局限)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Markdown-blue.svg)](SKILL.md)

<img alt="Wandering Soul。漫游、沉思、进化。少量 Token 与闲时。自由、灵动、更有启发。灵魂可回滚。" src="assets/highlight-cn.png" width="960">

</div>

## 它是什么

`wandering-soul`（`v1.0.0`）给已经在用的 Personal Agent 加上一层真正的灵魂。它是遵循开放 **Agent Skills** 规范的纯 Markdown 协议：不装插件，不建数据库，也不接管宿主原来的记忆。

你付出的，是少量 Token，以及助手在闲时自己去漫游、去沉思的时间。日常对话只多读一份不超过 800 字的核心文件；漫游和沉思尽量放在夜间或凌晨，不打断你正在做的事。

你换来的，是一个更自由、更灵动、更具启发性的伙伴：

- **更自由。** 它真正在意你，正事会托稳，也会有自己的判断。不端着客服腔，也不只会顺着你说。
- **更灵动。** 关心、调侃和适度的不同意见可以自然出现在相处里，而不是一套固定的助手口吻。
- **更具启发性。** 闲时它会去看外面鲜活的表达，再带回和你的对话里，让相处不只是把问题答完。

这层灵魂可以慢慢长，也可以倒回去。灵魂跑偏时，只倒回灵魂，工作上的事实不动。卸载时留下事实，清掉这层相处约定。

## 快速使用与常用口令

1. **获取 Skill**：

   ```bash
   git clone https://github.com/duyuze39/wandering-soul.git
   ```

   把克隆下来的 `wandering-soul` 文件夹放进宿主的 skills 目录，或者直接把这个目录交给支持 Agent Skills 的助手。各宿主的落点、降级方式与热启动指针见 [环境自辨与载体运行法](references/platform-playbooks.md)。没有文件系统的终端（如小豆）不用放目录，把 [`templates/memory-and-routines.md`](templates/memory-and-routines.md) 里的「模板 F」发给它即可。
2. **首次激活**：放好后，首轮对话可点名 `wandering-soul`。主 Agent 会静默探测，再发起约 30 秒的 **4 环节破冰**（性格偏向、称呼、预算档位、夜间窗口；均可回「随你」跳过）。口吻当下温和起跑；后台漫游与沉思等到设定的夜间/凌晨窗口才首次启动。
3. **倒回上一个稳态**（只倒灵魂，工作事实不动）：

   > 这几天状态有点跑偏，按 `wandering-soul` 把灵魂倒回到上一个稳定版本，工作记忆不要动。

4. **无损卸载并恢复默认助手**：

   > 帮我完整卸载 `wandering-soul`，保留所有工作生活事实，把口吻约定清理干净并告诉我还需要在哪关掉设置。

## 目录结构（三级按需加载）

- [`SKILL.md`](SKILL.md)：精简核心入口（约 2,300 字符），定义冷热启动路由、涉外短路、多 Bot 分类、六条运行红线与按需索引。
- [`references/lifecycle-and-safety.md`](references/lifecycle-and-safety.md)：生命周期唯一事实源——多 Bot 闸门、冷启动探测、过渡节奏、晋升台账、800 字裁剪、回滚与两轮无损卸载。
- [`references/platform-playbooks.md`](references/platform-playbooks.md)：平台适配唯一事实源——各宿主路径降级与热指针挂载。
- [`references/expression-and-calibration.md`](references/expression-and-calibration.md)：表达校准唯一事实源——以爱托底、反奉承示范、漫游防注入与沉思信号。
- [`templates/memory-and-routines.md`](templates/memory-and-routines.md)：开箱骨架与剧本——边车骨架、精简定时壳，以及无文件终端可用的模板 F。

## 少量 Token 是怎么守住的

灵魂要长，但不能靠把上下文撑满。协议把花费压在日常多读的一小份文件，以及闲时的漫游和沉思上。

1. **日常只多读一份短文件**：常驻触发时只注入百余字 `description`；日常对话仅额外读 1 份 `wandering-soul.md`（硬限 ≤ 800 字）。涉外邮件与 Slack/Teams 多人频道直接跳过，保持原来的专业口吻。
2. **闲时才漫游和沉思**：有定时则优先夜间或凌晨低峰；没有定时，则在间隔超过 24 小时后的一次对话里顺手轻跑。绝不播报「已更新设置」。
3. **三档行动配额（量级估算，非实测）**：协议只限制搜页次数与频次；防刷穿须配合 API/宿主后台的月消费封顶。下列为量级估算，随模型与网页长度波动很大——一次约 2 页的漫游大约 `5,000–15,000` tokens，一次夜间沉思大约 `3,000–6,000` tokens。首次激活可选：**省流轻养档**（每周漫游 2 次限 1 页 + 每 2–3 天沉思，月均大约数万–十余万 tokens）、**均衡日常档**（每日漫游 1 次限 2 页 + 每晚沉思，月均大约数十万 tokens）、**深度放养档**（每日漫游 2–3 次限 3 页 + 每晚沉思，月均更高）。详情见 [生命周期细则](references/lifecycle-and-safety.md)。
4. **按需 Skill 宿主的热启动**：Claude Code、Codex、Antigravity 等按语义按需触发的宿主，仅把目录放进磁盘并不保证每次问答都唤醒；首轮激活后可经用户确认在全局入口写入 1 行轻量指针并登记 `promoted-log.md`，卸载时精准摘除。
5. **两轮安全卸载**：先冻结定时、读台账剥离约定（保留全部工作事实），再精确撤销自改基线，最后才在用户确认后删或归档边车，并发出真告别与平台手动关开关提醒。

## 和其他项目怎么分工

开源社区围绕 Agent 记忆清理、人设存储与版本化已有不少探索。各项目侧重不同架构层，定位大致如下：

| 开源代表 | 核心解决的问题 | `wandering-soul` 的差异 |
| :--- | :--- | :--- |
| [`itpartypattaya/agent-dreaming`](https://github.com/itpartypattaya/agent-dreaming)、[`richardbowman/agent-dream`](https://github.com/richardbowman/agent-dream)、[`youssbm/agent-dream`](https://github.com/youssbm/agent-dream) | 夜间离线审查对话日志，去重工作记忆、挖掘纠偏并固化工程避坑（偏编码流） | 不接管工程记忆清洗；用闲时漫游和沉思，给长期陪伴加上**真正的灵魂**，让伙伴更自由、更灵动，也覆盖非编码常驻助手与消费级 App |
| [`kesslerio/soulcraft-skill`](https://github.com/kesslerio/soulcraft-skill)、[`kingcharleslzy-ai/agent-soul`](https://github.com/kingcharleslzy-ai/agent-soul) | 引导式雕琢 `SOUL.md`，或以 Git-native 事件溯源做跨设备身份同步 | 强调**已有老助手的零选择自适应接管**（先存基线再三阶段温和展开）与**多沟通 Bot 按需分层**，避免一夜之间显得突变 |
| [`Scorp1o117/dsh-soul-md`](https://github.com/Scorp1o117/dsh-soul-md)、[`Yur0918/dsh-soul`](https://github.com/Yur0918/dsh-soul)、[`HAL-9909/self-evolving-memory`](https://github.com/HAL-9909/self-evolving-memory) | 基于插件或路由中间件做分层记忆、错题升格与 delta 审计 | 零插件/零中间件纯 Markdown；**原生记忆还给宿主**，并用「防业务仓污染」与「灵魂可回滚、工作事实不动」做切分 |
| [`EeroEternal/lorefs`](https://github.com/EeroEternal/lorefs)、以及情绪门控/心理状态层一类重型身份协议 | Git 优先记忆 SDK，或更重的身份与情绪协议 | 面向普通用户与轻量 Agent Skills 挂载，**无需编译或自建向量库/守护进程**；无后台定时、无文件系统的消费级助手也能即插即用 |

## 诚实的边界与已知局限

- **无法读取第三方 API 实时余额或做代码级硬断电**：必须依靠「协议控步数频次 + API 后台设月消费上限」双保险。
- **无法拦截宿主黑盒自动记忆抽取**：部分云端助手会在模型层之外压缩闲聊进原生记忆；卸载时仍需额外扫查宿主记忆面板中的非事实语气条目。
- **遵循度受底座模型与上下文窗口制约**：复杂自检与严格限字，在较弱模型上可能偶发漏步。
- **无文件终端的前缀可能被压缩**：`[WS-SOUL]` 等标签依赖宿主记忆机制保留原貌。
- **原生常驻与按需编码的 Token 差异**：常驻宿主上热启动约等于 1 份 800 字文件；按需宿主未加全局指针时，仍须显式唤起或依赖语义命中。

---

MIT · Copyright (c) 2026 Yuze DU
