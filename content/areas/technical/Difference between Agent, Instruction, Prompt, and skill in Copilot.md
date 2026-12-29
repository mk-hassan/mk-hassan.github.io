---
tags:
  - AI
type: permanent
date: 19-11-2026
time: 11:32
parent:
childs:
reference:
---
![[Copilot folder structure.png]]

## 1. Instructions
Rules that copilot should follow. They are considered generally or you can specify certain files that those rules must be followed while dealing with them.

```markdown
---
applyTo: "**/**.java"
---
# Backend Development Guidelines

- Follow the existing layered architecture.
- Keep business logic out of controllers.
- Use dependency injection for services.
- Prefer asynchronous I/O operations.
- Write unit tests for new business logic.
```

These rules will be applied only for java files

> It's applied automatically, copilot consider these files as context.
## 2. prompts
A task you execute explicitly such as `/review-code`

> Unlike instructions, a prompt file doesn't apply to unrelated requests automatically.

## 3. Agent
A specialized version of Copilot with a particular responsibility, workflow and set of tools

```makrdown

---
name: Code Reviewer
description: Review code quality and identify issues
tools: ['read', 'search']
---

You are an experienced backend code reviewer.

Your responsibilities:

1. Analyze code without modifying files.
2. Identify concurrency and performance issues.
3. Check for security vulnerabilities.
4. Suggest architectural improvements.

Return findings grouped by severity.

```

So its responsibility is to Review code, just a reviewer and no thing else. It can read and search but not write any file > **`tools`**. Also has a specified workflow as the points explains.

## 4. skills
you teach Copilot how to perform a particular piece of work, you automate your experience by giving them in shape of roles to the AI

```

---
name: debug-kafka
description: Diagnose Kafka consumer problems, including lag, rebalancing, and failed message processing.
---

# Kafka Debugging Workflow

When investigating Kafka consumer issues:

1. Inspect consumer group configurations.
2. Check consumer lag per partition.
3. Identify rebalancing events.
4. Inspect retry and DLQ handling.
5. Analyze exceptions in consumer logs.
6. Recommend fixes based on the findings.

Use the diagnostic script when appropriate:
`scripts/diagnose.py`

Do not modify production configurations.

```

> You don't necessarily have to mention the skill by name. Copilot will find it if it's useful


## Difference between Prompts and Skills from my point of view
### Meaning
- You are writing the same prompt frequently, so why not to write it once on .prompt file and use it anytime (Saving time).
- Skill is about automating a repetitive task by documenting how you usually achieve it.

### Where to put the file
- Prompt -> .github\prompts\\\*.prompt.md
- Skill -> .github\skills\\\<Skill Name\\\>\SKILL.md