# today-review-proposals

```yaml
skill: review-proposals
repo: https://github.com/AlibabaDamo888/today-review-proposals
for: Today (todayai.cn) local skill
category: legal
what: "审 playbook 更新提案：把审合同时发现的新偏差做法逐条过（采纳/改/拒），采纳后再写进立场手册。"
use_when:
  - "审了几份合同后攒了一堆「下次按这个」"
  - "要更新立场手册"
  - "同一条偏差反复出现想定规则"
not_for:
  - "审合同本身（用对应审阅技能）"
  - "没有提案的时候"
triggers:
  - "看看有哪些手册更新提案"
  - "把手里的偏差变成规则"
  - "定一下以后这类条款怎么处理"
  - "更新立场手册"
skill_path: ~/.today/skills/user/review-proposals/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-review-proposals.git ~/.today/skills/user/review-proposals
commands:
  - "读 references/upstream-skill.md 的完整流程（anthropics/claude-for-legal）"
input: "待定的偏差项或提案清单"
output: "逐条裁决 + 已更新的 playbook.md"
runtime: "纯提示词；可写文件"
upstream: https://github.com/anthropics/claude-for-legal
upstream_stars: "10348"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)（2026-12-28：10348 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-review-proposals.git ~/.today/skills/user/review-proposals
```

说「把刚才那几条偏差逐条过一下，听我定」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)

## 许可证

Apache-2.0，见 `LICENSE`。
