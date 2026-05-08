# akong-skills

`akong` agent framework · **skill 系统** · SKILL.md 解析 + 多目录 registry.

8 仓拆分自 `akong-agent-harness` 的 `skills.py` (老板 5-9 拍).

## 内容

- `Skill` 数据类 · name / description / applies_to / tools / cooldown / prompt
- `SkillRegistry` · 扫一个或多个 skills_dir · 加载 SKILL.md
- `parse_skill_md(text)` · 解析单个 SKILL.md → Skill (frontmatter yaml + body)
- `default_registry()` · 进程级单例

## 依赖

- `pyyaml>=6.0,<7.0`
- 零内部依赖 (不依赖 akong-* 任何仓)

## SKILL.md 格式

```markdown
---
name: cast.post
description: 发布 post 的 skill (TRIGGER when 用户说"发个 post" / "po 一下")
applies_to: [xiaoxi, xiaoqiao]
tools: [cast.post, cast.dm]
cooldown: 5min
---

# Body 是 markdown · 拼进 system prompt
...
```

## 用法

```python
from akong_skills import SkillRegistry

registry = SkillRegistry("~/cast-skills/skills:~/agent-personal-skills")
post_skill = registry.get("cast.post")
all_skills = registry.load_all()
```

## env

- `AKONG_SKILLS_DIR` · 默认 `~/cast-skills/skills` · `:` 分割支持多目录 (后定义优先 · 跟 PATH 反向)

## 上下游

- 上游: pyyaml + Python stdlib
- 下游: `akong-runtime` · 各 agent 仓
