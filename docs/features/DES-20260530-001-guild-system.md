# DES-20260530-001 — Guild System

**Agent**: Design Director AI
**Tier**: TIER 2 — Major Feature
**Date**: 2026-05-30
**Status**: DRAFT → Pending CEO Approval

---

## 1. Overview

Hệ thống Guild cho phép người chơi thành lập và tham gia các tổ chức xã hội trong game, cung cấp nội dung co-op, phần thưởng tập thể, và tăng retention dài hạn thông qua social commitment.

---

## 2. Goals

- Tăng D30 retention thông qua social binding (mục tiêu: +15% D30)
- Cung cấp endgame content có tổ chức (Guild War, Guild Boss)
- Tạo monetization loop tự nhiên qua Guild Shop và Guild Buff
- Khuyến khích daily engagement qua Guild Contribution system

---

## 3. User Flow

1. Player mở màn hình Guild từ Main HUD
2. Chọn: Tạo Guild / Tìm Guild / Nhận lời mời
3. **Tạo Guild**: Nhập tên → chọn emblem → trả phí tạo → xác nhận
4. **Tìm Guild**: Browse danh sách → filter (level/min power/open) → Apply
5. Sau khi vào Guild → Xem Guild Hall (main hub)
6. Từ Guild Hall: Donate, Guild Boss, Guild Shop, Guild War registration

---

## 4. UI Flow

```
Main HUD → [Guild Button]
│
├── [Không có Guild]
│   ├── Tạo Guild Screen
│   │   ├── Nhập tên Guild (max 20 ký tự)
│   │   ├── Chọn Emblem (12 preset options)
│   │   ├── Set: Min Level Join, Auto-accept On/Off
│   │   └── Confirm (trả phí: 10,000 Gold)
│   │
│   └── Tìm Guild Screen
│       ├── Search by name
│       ├── Filter: Level / Min Combat Power / Open/Closed
│       ├── Guild Card: [Name, Level, Members, Guild Power, Description]
│       └── Apply button → Pending hoặc Auto-join
│
└── [Đã có Guild] → Guild Hall
    ├── Tab: Home (thông báo, online members)
    ├── Tab: Members (list, roles, contribution)
    ├── Tab: Donate (donate Gold/Items → Guild EXP + cá nhân nhận Contribution Points)
    ├── Tab: Guild Boss (schedule, damage, rewards)
    ├── Tab: Guild Shop (đổi Contribution Points)
    └── Tab: Guild War (đăng ký, lịch, kết quả)
```

---

## 5. Gameplay Rules

### Guild Membership
- Max members: 30 (Level 1) → 50 (Level 10)
- Roles: Master (1), Vice Master (3), Elder (10), Member (unlimited)
- Inactive kick rule: > 7 ngày offline → Elder có thể kick
- Leave cooldown: 48 giờ sau khi rời Guild

### Guild EXP & Level
- Guild Level 1–20
- EXP sources: Member Donate, Guild Boss defeat, Guild War win
- Mỗi level mở unlock: Buff slots, member cap, Guild Boss tier

### Guild Contribution System
- **Contribution Points (CP)**: cá nhân nhận khi Donate hoặc tham gia Guild activities
- CP reset về 0 nếu rời Guild
- CP dùng để mua items ở Guild Shop
- Daily Donate cap: 5 lần/ngày, mỗi lần donate 1,000 Gold → 100 CP + 500 Guild EXP

### Guild Boss
- Mở 3 lần/tuần (Mon/Wed/Fri)
- Thời gian: 24 giờ mỗi lần mở
- Mỗi member: max 3 lượt attack/lần mở
- Reward: CP + Equipment Fragment (dựa theo damage % cá nhân)
- Boss có 5 tier, mở theo Guild Level (Level 1-4/5-8/9-12/13-16/17-20)

### Guild War
- Mỗi tuần 1 lần (Thứ 7)
- Đăng ký: Thứ 4–Thứ 6
- Format: Bracket tournament, Guild vs Guild
- Reward: Guild War Medal → đổi exclusive items ở Guild Shop

---

## 6. Economy Impact

> **Flag cho Game Economy Analyst** (@economy):
> - Daily Gold sink: tối đa 5,000 Gold/member/ngày qua Donate (cần verify không gây deflation)
> - Guild creation fee: 10,000 Gold (one-time sink)
> - Guild Shop items: cần balance để không powercreep vs IAP items
> - Guild War Medal: new currency — cần xác định sink rate và exclusive item list
> - Risk: Guild Boss reward có thể bị farm nếu cooldown không đủ chặt

---

## 7. Dependencies

**Engineering**:
- Real-time member list (online status)
- Guild Boss server-side damage calculation (server authoritative)
- Guild War matchmaking system
- New DB tables: Guilds, GuildMembers, GuildBoss, GuildWar, GuildDonate
- Push notification cho Guild Boss open, Guild War result

**Other Systems**:
- Combat System (Guild Boss uses combat logic)
- Notification System (guild events)
- Player Profile (min level requirement for join)
- Inventory System (Guild Boss rewards)
- Chat System (Guild chat channel)

---

## 8. Risks

- **Toxicity**: Guild Master có quá nhiều quyền → cần appeal mechanism (future TIER 1)
- **Ghost Guilds**: Guild không hoạt động chiếm namespace → cần auto-disband rule (> 30 ngày inactive)
- **Pay-to-win Guild Shop**: Items phải cosmetic hoặc convenience, không power advantage vs F2P
- **Guild Boss lag**: Đồng thời nhiều Guild boss → cần load test
- **Scope creep**: Guild War là complex feature → có thể tách thành TIER 3 riêng nếu timeline tight

---

```
ASSUMPTIONS:
- Guild War và Guild Boss là MVP scope (có thể delay nếu timeline tight)
- Donate dùng Gold (không phải Premium Currency) để duy trì F2P friendliness
- Guild chat đã có hoặc được build song song bởi Engineering

DEPENDENCIES:
- Engineering: 5 DB tables mới, real-time status, server-auth boss combat
- Combat System: phải available trước khi Guild Boss có thể launch
- Notification System: phải available trước Guild War

RISKS:
- Timeline: Guild War có thể delay → Phase 2
- Load: Guild Boss concurrent sessions cần stress test
- Economy: Daily donate sink cần Economy Analyst validate

NEXT ACTIONS:
- Economy: @economy review DES-20260530-001 (validate Gold sink, CP rate, Guild Shop balance)
- Engineering: @eng TDD TIER 2 — Guild System (sau khi Economy review xong)
- QA: @qa review sau khi TDD được duyệt
- CEO: Review & Approve design này trước khi chuyển sang Engineering
```
