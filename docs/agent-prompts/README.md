# Agent Prompts

System prompts for each AI agent role in AI Game Studio.

---

## ⚡ Quick Call — Shorthand Prefixes

Dùng prefix này khi gọi agent trong khung chat:

| Prefix | Agent | Token Budget | Trigger điển hình |
|--------|-------|-------------|-------------------|
| `@studio` | **Studio Manager AI** ⭐ | 400 | Không biết giao cho ai — dùng cái này trước |
| `@design` | Design Director AI | 800 | Feature proposal, UX flow, gameplay rules |
| `@economy` | Game Economy Analyst AI | 600 | Drop rate, currency, IAP, balance review |
| `@eng` | Engineering Director AI | 1000 | API design, DB schema, Unity architecture |
| `@qa` | QA Auditor AI | 600 | Test cases, exploit scenarios, security review |
| `@devops` | DevOps / Automation AI | 500 | CI pipeline, build report, cost tracking |

---

## 📋 Message Templates

### @studio — Không biết giao cho ai (dùng đây trước)
```
@studio [mô tả yêu cầu tự nhiên, không cần format]

Ví dụ:
@studio tôi muốn thêm tính năng PvP
@studio login bị lỗi sau khi update
@studio cần tối ưu game cho máy yếu
@studio review feature guild trước khi build
```
> Studio Manager sẽ tự phân loại Tier, Type và route đúng agent.

---

### @design — Đề xuất Feature mới
```
@design TIER [0/1/2/3] — [Tên Feature]

Mô tả ngắn: [1-2 câu về feature]
Mục tiêu: [goal chính]
Tham khảo gốc (PC game): [tên hệ thống gốc nếu có]
```

### @design — Review/Refine design đã có
```
@design review DES-YYYYMMDD-NNN

Yêu cầu cụ thể: [điều cần review hoặc refine]
```

---

### @economy — Review economy của feature
```
@economy review [Tên Feature / DES-YYYYMMDD-NNN]

Economy elements cần check:
- Currency: [loại tiền tệ liên quan]
- Rewards: [loại phần thưởng]
- IAP: [có liên quan không?]
```

### @economy — Mô phỏng balance
```
@economy simulate [Tên hệ thống]

Input params:
- [param 1: giá trị]
- [param 2: giá trị]
Mục tiêu: [kỳ vọng về balance]
```

---

### @eng — Technical Design cho feature đã duyệt
```
@eng TDD TIER [0/1/2/3] — [Tên Feature]

GDD Reference: DES-YYYYMMDD-NNN
Focus: [API / DB / Unity / All]
Constraints: [constraint đặc biệt nếu có]
```

### @eng — Review technical risk
```
@eng review technical risk cho [Tên Feature / TDD-YYYYMMDD-NNN]

Concern: [điều lo ngại cụ thể]
```

---

### @qa — Full QA Review
```
@qa review TIER [0/1/2/3] — [Tên Feature]

GDD: DES-YYYYMMDD-NNN
TDD: TDD-YYYYMMDD-NNN
Focus areas: [combat / economy / auth / inventory / all]
```

### @qa — Targeted security audit
```
@qa security audit [Tên endpoint hoặc hệ thống]

Concern: [điều cần kiểm tra cụ thể]
```

---

### @devops — Báo cáo CI/Build
```
@devops ci report [branch-name]
```

### @devops — Cost report
```
@devops cost report [tuần / tháng]
```

### @devops — Propose automation
```
@devops automate [tác vụ cần tự động hóa]

Trigger: [khi nào chạy]
Expected output: [kết quả mong đợi]
```

---

## Usage

Copy the content of each file as the **system prompt** when initializing the corresponding AI agent in your tool of choice (Claude, GPT-4, Gemini, etc.).

## Agents

| File | Agent Role | Token Budget |
|------|-----------|-------------|
| [studio-manager.md](./studio-manager.md) | **Studio Manager AI** ⭐ | 400 tokens/response |
| [design-director.md](./design-director.md) | Design Director AI | 800 tokens/response |
| [economy-analyst.md](./economy-analyst.md) | Game Economy Analyst AI | 600 tokens/response |
| [engineering-director.md](./engineering-director.md) | Engineering Director AI | 1000 tokens/response |
| [qa-auditor.md](./qa-auditor.md) | QA Auditor AI | 600 tokens/response |
| [devops-automation.md](./devops-automation.md) | DevOps / Automation AI | 500 tokens/response |

## Context to Always Inject

Before any agent starts work on a task, inject these documents:

1. **Constitution** → `AI GAME STUDIO CONSTITUTION.md` (always)
2. **Decision Log** → `DECISION_LOG.md` (last 10 entries)
3. **Feature Document** → relevant GDD/TDD file (task-specific)

## Onboarding Template

```
[PASTE AGENT SYSTEM PROMPT HERE]

---

CONTEXT LOADED:
- Constitution: [version 2.0.0]
- Decision Log: [last 10 entries — paste here]
- Current Task: [TIER X] — [Feature Name]
- Feature Doc: [paste or "None"]
- Knowledge Base: [relevant entries or "None"]
```

## File Naming Convention for Feature Docs

```
docs/
├── features/
│   ├── DES-YYYYMMDD-NNN-feature-name.md    ← Design proposal
│   └── TDD-YYYYMMDD-NNN-feature-name.md    ← Technical design
├── agent-prompts/                            ← This folder
└── architecture/
    ├── client-architecture.md
    └── server-architecture.md
```
