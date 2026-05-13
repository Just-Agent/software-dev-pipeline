<div align="center">

# Software Dev Pipeline

把一个模糊的软件想法，推进成可设计、可开发、可验证、可发布、可长期维护的生产级项目。

![Status](https://img.shields.io/badge/status-ready-16a34a)
![Codex Skill](https://img.shields.io/badge/Codex-Skill-111827)
![Workflow](https://img.shields.io/badge/workflow-PRD%20%7C%20UI%2FUX%20%7C%20Build%20%7C%20Release-2563eb)

**适用范围**：网站、Web App、桌面端、移动端、后端服务、CLI、插件、自动化工具、内部系统和全栈产品。

</div>

## Why

很多软件项目不是输在代码能力，而是输在流程断裂：需求不够清楚、PRD 不可执行、UI 没有验收标准、实现缺少容错、上线前没有质量门禁。

`software-dev-pipeline` 是一个面向 Codex 的开发总控 skill。它把产品、设计、工程、测试、部署和迭代串成一条可执行链路，让 Codex 在开发软件时不只会“写代码”，还会主动考虑稳定性、性能、安全、UI 体验、可维护性和交付文档。

## What It Covers

| Stage | Output |
| --- | --- |
| Product framing | 产品目标、用户、核心流程、MVP、风险 |
| PRD | 用户故事、验收标准、边界、非功能需求 |
| Architecture | 技术选型、模块边界、数据模型、部署方案 |
| UI/UX | 页面结构、交互反馈、响应式、可访问性 |
| Implementation | 垂直切片实现、错误处理、持久化、测试 |
| Hardening | 稳定性、性能、安全、日志、兼容性检查 |
| Release | README、部署说明、打包、维护和升级计划 |

## Workflow

```mermaid
flowchart LR
    A["Idea"] --> B["Product Brief"]
    B --> C["Lean PRD"]
    C --> D["Architecture"]
    D --> E["UI/UX"]
    E --> F["Vertical Slice Build"]
    F --> G["Quality Gates"]
    G --> H["Release Package"]
    H --> I["Iteration"]
```

## Quick Start

Install this folder into your Codex skills directory:

```powershell
C:\Users\<you>\.codex\skills\software-dev-pipeline
```

Then invoke it in Codex:

```text
Use $software-dev-pipeline to turn this software idea into a production-ready build:
[paste your idea]
```

For prompt-only use:

```text
Use $software-dev-pipeline to create a multi-stage prompt pack for building this product:
[paste product idea]
```

For an existing repository:

```text
Use $software-dev-pipeline to audit this repo, improve the UI, harden reliability, and prepare it for release.
```

## Skill Structure

```text
software-dev-pipeline/
├─ SKILL.md
├─ agents/
│  └─ openai.yaml
└─ references/
   ├─ acceptance-checklists.md
   ├─ architecture-decision-guide.md
   ├─ prd-template.md
   ├─ quality-standards.md
   ├─ related-skills.md
   ├─ stage-prompts.md
   └─ ui-ux-standards.md
```

## Included References

- `stage-prompts.md`: 多阶段提示词，覆盖产品简报、PRD、架构、UI、实现、加固、发布和迭代。
- `prd-template.md`: 精简但可落地的 PRD 模板。
- `quality-standards.md`: 稳定性、工程化、性能、安全、UI 和交付标准。
- `ui-ux-standards.md`: 产品级界面和交互验收标准。
- `architecture-decision-guide.md`: 软件类型、技术栈、存储、API、部署和打包决策。
- `acceptance-checklists.md`: PRD、构建、UI、性能、安全和发布验收清单。
- `related-skills.md`: 与 `frontend-design`、`readme-design`、`browser-use`、`openai-docs` 等 skill 的组合指南。

## Quality Levels

| Level | Meaning |
| --- | --- |
| Level 1 Prototype | 核心流程可跑，具备最小错误处理和运行说明 |
| Level 2 MVP | 空状态、错误状态、响应式、基础持久化和构建验证齐全 |
| Level 3 Production-ready | 容错、安全、性能、可访问性、日志、测试和部署文档达标 |
| Level 4 Scale-ready | 可观测性、迁移、权限隔离、回滚、CI/CD 和运维手册完善 |

## Related Skills

This skill intentionally works well with:

- `$frontend-design` for polished product UI
- `$image-to-ui-skill` for screenshot or mockup implementation
- `$browser-use:browser` for local UI verification
- `$readme-design` for GitHub-ready documentation
- `$openai-docs` for OpenAI API and Agents SDK projects
- `$app-preview-lab` for packaged app preview workflows
- `$gh-account-router` for safe GitHub publishing across accounts

## Validation

Validate the skill with the official skill creator script:

```powershell
python C:\Users\<you>\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\<you>\.codex\skills\software-dev-pipeline
```

Expected result:

```text
Skill is valid!
```

## Roadmap

- Add optional starter templates for common product types.
- Add example PRDs and before/after delivery traces.
- Add CI validation for skill structure.
- Add bilingual examples for Chinese and English software teams.

## License

No license has been specified yet. Add one before encouraging public reuse or external contributions.
