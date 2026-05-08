# CONTRACTS · akong-skills

## 上游

- `pyyaml>=6.0,<7.0` · frontmatter 解析

## 下游

- `akong-runtime` · `run()` / `tick()` 按 agent.skills 调 `SkillRegistry.get()` · 拼进 system prompt + tools
- 各 agent 仓 ad-hoc 调 `parse_skill_md()`

## 公开 API

```python
from akong_skills import (
    Skill, SkillRegistry, SkillError,
    parse_skill_md,
    default_registry, reset_default_registry,
    DEFAULT_SKILLS_DIR,
)
```

## SKILL.md frontmatter schema (强约束)

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| name | str | 是 (或 default_name from dir) | slug · 同目录名 |
| description | str | 否 | 一句话 + TRIGGER / DO NOT TRIGGER |
| applies_to | list[str] | 否 | agent 白名单 (空 = 全适用) |
| tools | list[str] | 否 | tool id 列表 (`cast.post` / `harness.update_memory`) |
| cooldown | str | 否 | `24h` / `never` (留接口 · runtime 暂不强制) |

## 不在本仓负责

- skill 触发判定 (LLM 自决 + runtime 决策)
- tool 注册中心 (akong-tools)
- 凭证管理 (vault skill)
