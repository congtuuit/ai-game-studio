# DECISION LOG — AI GAME STUDIO

> Format: Each entry max 200 tokens. Never delete entries. Use Status: SUPERSEDED to retire old decisions.
> Agents: Load last 10 entries on task start. Load full log only when explicitly needed.

---

## Log Entries

---

### DEC-20260530-001
```
ID:        DEC-20260530-001
Date:      2026-05-30
Decision:  Adopt Constitution V2.0.0 as the governing document for all AI agents
Rationale: V1 lacked Token Economy, Tier System, Autonomy Matrix — insufficient for cost-optimized agent workflow
Owner:     CEO
Status:    APPROVED
Supersedes: N/A
```

---

### DEC-20260530-002
```
ID:        DEC-20260530-002
Date:      2026-05-30
Decision:  Unity 6 LTS as the target engine (minimum Unity 2022 LTS)
Rationale: Unity 6 offers better performance for mobile MMORPG, improved rendering pipeline, better memory management
Owner:     Engineering
Status:    APPROVED
Supersedes: N/A
```

---

### DEC-20260530-003
```
ID:        DEC-20260530-003
Date:      2026-05-30
Decision:  Backend stack: Go (Golang) + PostgreSQL + Redis
Rationale: Go = high throughput for game servers, low memory; PostgreSQL = relational for game data; Redis = session/cache
Owner:     Engineering
Status:    APPROVED
Supersedes: N/A
```

---

### DEC-20260530-004
```
ID:        DEC-20260530-004
Date:      2026-05-30
Decision:  Server authoritative architecture for all critical game logic (combat, inventory, economy)
Rationale: Prevents client-side cheating — non-negotiable for MMORPG integrity
Owner:     Engineering
Status:    APPROVED
Supersedes: N/A
```

---

### DEC-20260530-005
```
ID:        DEC-20260530-005
Date:      2026-05-30
Decision:  Feature Tier System adopted (TIER 0 Hotfix → TIER 3 Epic), each tier has distinct pipeline
Rationale: Eliminate 9-step overhead for small changes; reduce agent call cost by 40-70% on TIER 0-1
Owner:     CEO
Status:    APPROVED
Supersedes: N/A
```

---

### DEC-20260530-006
```
ID:        DEC-20260530-006
Date:      2026-05-30
Decision:  VContainer as the Dependency Injection framework for Unity client
Rationale: Lightweight, Unity-native, better performance than Zenject; active maintenance
Owner:     Engineering
Status:    APPROVED
Supersedes: N/A
```

---

### DEC-20260530-007
```
ID:        DEC-20260530-007
Date:      2026-05-30
Decision:  UniTask as async/await library (instead of standard C# Tasks)
Rationale: Avoids thread allocation overhead on mobile; integrates with Unity lifecycle
Owner:     Engineering
Status:    APPROVED
Supersedes: N/A
```

---

*Add new entries below this line. Do not delete or modify existing entries.*

