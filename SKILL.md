---
name: review-proposals
description: "审 playbook 更新提案：把审合同时发现的新偏差做法逐条过（采纳/改/拒），采纳后再写进立场手册。用户说「看看有哪些手册更新提案」时用。"
metadata:
  version: "today.1"
  today:
    category: legal
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# review-proposals（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：审了几份合同后攒了一堆「下次按这个」
- **用**：要更新立场手册
- **用**：同一条偏差反复出现想定规则
- **不用**：审合同本身（用对应审阅技能）
- **不用**：没有提案的时候

## 怎么做

1. 列出待定项：哪条反复出现、建议立场是什么、依据是哪份合同。
2. 逐条问用户：采纳 / 改措辞 / 拒绝；显示写进手册后的样子。
3. 采纳的写进 `playbook.md` 对应章节，并保留一条变更说明（日期、来源）。
4. 拒绝的给理由，留在记录里防下次重提。

## 规则

- 未经确认不改手册。
- 每条改动可追溯来源。
