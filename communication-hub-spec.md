# Communication Hub — Feature Specification

**Prototype:** `communication-hub.html`  
**Live preview:** https://thomzilla33.github.io/testing-test/communication-hub.html  
**Status:** Design prototype · Not production-ready  
**Audience:** Principal Engineer review

---

## What This Is

The Communication Hub is the unified control plane for all customer-facing communication channels in AIMS OS. It lets operators connect, configure, monitor, and govern the AI workers that handle outbound and inbound messages across Voice, Web Chat, WhatsApp, Email, and SMS — from a single interface.

The core design premise: **channels are not just integrations, they are governed entities**. Each channel has an AI worker attached to it, a response mode (Auto or Review), a confidence threshold, and a full operational history. Operators don't just "set up" a channel — they run it.

---

## Navigation Structure

### Global Sidebar
A collapsible icon sidebar (64px collapsed → 250px expanded). Contains the full AIMS OS nav: Home, Agents, Squads, Workflows, **Contacts (active)**, Playbooks, Admin.

The Communication Hub lives under **Contacts**. When expanded, the sidebar shows a submenu of active channels with color-coded status dots:
- Green dot = Active
- Yellow dot = Warning / high latency
- Red dot = Error / offline

Clicking any channel in the submenu navigates directly to that channel's instance list.

### Topbar
44px persistent bar across the full width. Contains:
- **Workspace selector** (left) — tenant name + chevron
- **Icon actions** (right) — search, notifications (with unread dot), settings, user avatar

### Channel Sub-navigation
Tabs rendered below the channel header when inside a specific channel type:

| Tab | Purpose |
|-----|---------|
| **Overview** | Health stats, recent activity, agent mapping summary |
| **Approvals** | HITL queue — messages pending human review before sending |
| **Outbound** | Campaign management — scheduled and running broadcast campaigns |
| **Analytics** | Cross-channel performance metrics |
| **Configure** | Provider credentials, phone numbers/identities, routing rules, danger zone |

Global actions (always visible in the subnav): **Activity Log** and **+ Add Channel**.

---

## Screens & Sections

### 1. Channel List — Landing View

**Route:** Default view on load  
**Purpose:** Entry point showing all connected channel types at a glance.

Each row shows:
- Channel icon + name + provider (e.g. "Twilio", "Meta API", "SendGrid")
- Status badge (Active / Review mode / High latency)
- Volume metric (38 live / 76 active / 21 threads / 4.2k sent / 480ms avg)
- Chevron → drills into the channel's instance list

**Current channels:**

| Channel | Provider | Status | Volume |
|---------|----------|--------|--------|
| Voice | Twilio | Active · Auto mode | 38 live calls |
| Web Chat | Widget | Active · **Review mode** | 76 active sessions |
| WhatsApp | Meta API | Active · Auto mode | 21 threads |
| Email | SendGrid | Active · Auto mode | 4.2k sent |
| SMS | Twilio | Active · **High latency** | 480ms avg |

> Web Chat is in Review mode — all AI responses require human approval before delivery. SMS has a latency alert (480ms average, threshold exceeded).

---

### 2. Instance List — Per Channel Type

**Route:** After selecting a channel type from the landing  
**Purpose:** Shows all configured instances (numbers, widgets, accounts, addresses) within a channel type.

Each instance card has three rows:
1. **Row 1:** Instance name · status badge · mode badge · "time ago" · kebab menu (Edit, Pause, Delete)
2. **Row 2:** Description · assigned worker · volume metric
3. **Row 3:** Tags — operational metadata chips (language, SLA%, delivery rate, latency, tier, region)

**Example — Voice instances:**

| Name | Mode | Worker | Volume |
|------|------|--------|--------|
| +1 (415) 555-0101 · Main IVR | Auto | Support Agent v2 | 38 live |
| +1 (415) 555-0102 · Support overflow | Auto | Support Agent v2 | 12 live |
| +1 (800) 555-0103 · Enterprise toll-free | **Review** | Sales Agent v1 | 7 live |

The "+ Add [Number/Widget/Account/Address]" button in the header initiates onboarding of a new instance for that channel type.

---

### 3. Overview Tab

**Purpose:** Operational summary for the selected channel instance.

Contains:
- **Key stats card** — primary KPI (live sessions, sent volume, avg latency) + a "Requires review" alert if the channel is in review mode
- **Channel Status card** — current mode, provider connection health, DNS/webhook verification status
- **Recent Activity snippet** — last 3–5 events with timestamps, linking to the full Activity Log modal

---

### 4. Approvals Tab — Human-in-the-Loop (HITL) Queue

**Purpose:** This is the core governance mechanism. When a channel is in **Review mode**, every AI-generated response is held here before delivery to the customer. Operators review, approve, reject, or edit each message.

**Summary bar** (top of tab):
- Pending count · Approved today · Rejected today · Avg review time
- Auto-approve warning: *"Auto-approve in 30 min if unreviewed"* — messages not actioned within the window are sent automatically

**Approval card anatomy:**
- Customer name + channel badge + session ID + assigned worker
- **Customer message** (what the customer said)
- **Worker's draft response** (what the AI wants to send)
- **Confidence score badge** — color-coded:
  - `0.91` = neutral (safe to approve)
  - `0.88` = neutral (review recommended)
  - `0.61` = red **"Review carefully"** — card highlighted with red border

**Actions per card:**
- **Approve & Send** — sends the draft as-is
- **Reject** — discards the draft (customer receives nothing from this turn)
- **Edit & Send** — opens the Edit modal with the draft pre-filled for modification

**Empty state:** "All caught up" message when queue is clear.

**Engineering note:** The confidence threshold that determines whether a response goes to the queue (vs. auto-sends) is configurable per instance in the Configure tab. Default is 0.72.

---

### 5. Outbound Tab — Campaign Management

**Purpose:** Create and monitor broadcast campaigns across channels.

**Campaign card anatomy:**
- Campaign name · channel · audience size · schedule
- Status badge (Scheduled / Running / Paused / Completed)
- Stats: Recipients · Sent · Open rate · Send time (or Sent today · Click rate · Conversion · Latency for running campaigns)
- Actions: Edit · Preview · Pause/Resume

**Current campaigns:**

| Campaign | Channel | Status | Audience |
|----------|---------|--------|----------|
| Q2 Promo — Premium Upgrade | Email | Scheduled · Apr 25 | 12,400 |
| Abandoned Cart Recovery | SMS | Running | 1,100/day |

The **+ New Campaign** button opens the campaign creation modal (name, channel, schedule, message body).

---

### 6. Analytics Tab

**Purpose:** Cross-channel performance overview.

**KPI cards (top row):**
- Total Messages: **174,218** (↑ 22% WoW)
- Resolution Rate: **94.7%** (↑ 2.1% WoW)
- Avg Response Time: **1.4s** (↓ 0.3s WoW)
- CSAT Average: **4.8/5** (↑ 0.2 WoW)

**Volume by Channel** (horizontal bar chart):
| Channel | Volume |
|---------|--------|
| Voice | 107,895 |
| Web Chat | 83,610 |
| WhatsApp | 55,700 |
| Email | 48,730 |
| SMS | 22,800 ⚠ (amber — high latency warning) |

---

### 7. Configure Tab

**Purpose:** Deep settings for a specific channel instance. Rendered dynamically based on channel type.

Contains the following sections (rendered via `agentMappingSection`, `responseModeSection`, `channelNumbersSection`, `dangerZoneSection`):

#### Agent Mapping
- **Assigned worker** — dropdown to select which AI worker handles this channel
- **Confidence threshold** — numeric input (default: 0.72). Responses below this score go to the Approvals queue. Responses above auto-send (if in Auto mode).
- **Max turns** — maximum conversation turns before escalation (default: 8)

#### Response Mode
Toggle between:
- **Auto mode** — responses above the confidence threshold are sent immediately without review
- **Review mode** — all responses queue in Approvals regardless of confidence score

When in Review mode, shows a link to the Approvals queue with pending count.

#### Channel Numbers / Identities
Per-channel identity management (phone numbers for Voice/SMS, domains for Web Chat/Email, accounts for WhatsApp). Each identity shows:
- Number/address + status
- Add / remove controls
- For Voice/SMS: a number picker modal to provision new numbers from available inventory

#### Danger Zone
- **Pause Channel** — temporarily suspends the channel (reversible)
- **Disable Channel** — permanently disconnects the channel (triggers confirmation modal, irreversible)

---

## Modals

| Modal ID | Trigger | Purpose |
|----------|---------|---------|
| `modal-add-channel` | "+ Add Channel" button | Select a new channel type to connect (Email, SMS, WhatsApp, Slack, Telegram, Voice/IVR) |
| `modal-disable` | "Disable Channel" in danger zone | Confirmation dialog before permanent disconnection |
| `modal-edit` | "Edit & Send" on an approval card | Editable textarea pre-filled with the AI draft; submit sends to customer |
| `modal-new-campaign` | "+ New Campaign" in Outbound tab | Form: name, channel, schedule (datetime), message body |
| `modal-activity` | "Activity Log" button in subnav | Full chronological event log with actor (user or system) and timestamps |

---

## Data Model

### Channel Type
```
{
  name: string,
  iconBg: string,
  iconColor: string,
  instanceLabel: string,   // "Number", "Widget", "Account", "Address"
  instances: Instance[]
}
```

### Instance
```
{
  name: string,            // phone number, domain, email address, etc.
  desc: string,            // human-readable description
  time: string,            // "connected X days ago"
  mode: 'auto' | 'review' | 'warn',
  vol: string,             // display volume ("38 live", "76 active", "480ms avg")
  worker: string,          // assigned AI worker name
  threshold: string,       // confidence threshold ("0.72")
  tags: string[],          // operational metadata chips
  warn?: boolean           // true if this instance has an alert
}
```

### Phone Numbers / Channel Identities
```
CHANNEL_NUMBERS: {
  [channelKey: string]: {
    label: string,
    available: { id, display, sub }[],
    active: { id, display, sub, status }[]
  }
}
```

---

## Key User Flows

### Flow 1 — Reviewing a Pending Message
1. Operator sees badge count on "Approvals" tab
2. Reads the customer message + AI draft side-by-side
3. Checks confidence score badge
4. Chooses: **Approve** (sends immediately) · **Reject** (discards) · **Edit & Send** (modifies before sending)
5. Card collapses/removes; count decrements

### Flow 2 — Switching a Channel to Review Mode
1. Navigate to channel instance → Configure tab
2. Toggle "Response Mode" from Auto → Review
3. Save — all future responses from that worker now queue in Approvals before sending

### Flow 3 — Adding a New Channel Instance
1. Click "+ Add [Number/Widget/Account/Address]" from the instance list
2. Select or provision the new identity
3. Assign a worker + set confidence threshold
4. Set response mode (Auto recommended to start, switch to Review once stable)

### Flow 4 — Launching a Campaign
1. Go to Outbound tab
2. Click "+ New Campaign"
3. Fill name, channel, schedule, message body
4. Create — campaign appears in list with Scheduled status
5. On send time, transitions to Running with live stats

---

## Engineering Notes

### Rendering Pattern
The prototype uses a **dynamic render** approach rather than pre-authored HTML for channel views. Key functions:

| Function | What it renders |
|----------|----------------|
| `renderTypeHeader(typeIdx)` | Channel type header (icon, name, instance count, add button) |
| `renderInstanceHeader(typeIdx, instIdx)` | Individual instance header |
| `renderInstanceList(typeIdx)` | Full instance card grid for a channel type |
| `agentMappingSection(threshold, maxTurns)` | Configure tab: agent assignment + threshold fields |
| `responseModeSection(isReview, pendingCount)` | Configure tab: mode toggle + queue link |
| `channelNumbersSection(channelKey, iconBg, iconColor)` | Configure tab: identity management |
| `dangerZoneSection(name)` | Configure tab: pause + disable actions |
| `panelHeader(...)` | Reusable channel header with status badges |

### State
Three global state variables drive navigation:
- `currentTypeIdx` — which channel type is selected (0–4)
- `currentInstanceIdx` — which instance within a type is selected
- `currentChannelIdx` — alias used by tab rendering

### Tab Routing
`showChannelTab(name, typeIdx)` is the central router. It hides all `.page` elements, shows the target tab, updates the active tab indicator, and calls the appropriate render function for dynamic content (e.g. re-renders the Configure tab with the correct channel's data on each tab switch).

### Confidence Threshold Logic
The confidence threshold (`0.72` default) is the key governance lever:
- Responses **above** threshold → auto-send (if Auto mode) or queue (if Review mode)
- Responses **below** threshold → always queue regardless of mode
- Threshold is **per instance**, not per channel type — allowing different standards for enterprise vs. standard lines

### Responsive Breakpoints
- `≤ 1100px` — 4-col grid collapses to 2-col
- `≤ 860px` — sidebar hidden, page padding reduced, channel split stacks vertically
- `≤ 600px` — single column, topbar simplified, subnav right side hidden

### What's Mocked vs. Real
Everything in this prototype is frontend-only with hardcoded mock data. In production, the following would require real integrations:
- Channel connectivity (Twilio, Meta Business API, SendGrid)
- Worker assignment and confidence scoring → Agentic Studio / Worker runtime
- Approval queue → real-time event stream from worker execution engine
- Analytics → aggregated from message logs
- Campaign scheduling → a dedicated campaign service or workflow trigger
- Number provisioning → Twilio Programmable Numbers API

---

## Open Questions for Engineering Review

1. **HITL real-time delivery** — The approval queue assumes near-real-time delivery of pending messages to operators. What's the acceptable latency between a worker generating a response and it appearing in the queue? WebSocket or polling?

2. **Auto-approve timeout** — The prototype shows "auto-approve in 30 min if unreviewed." Is this a product-level guarantee or should it be configurable per channel? What happens to the customer session state while waiting?

3. **Multi-tenant isolation** — The workspace selector in the topbar implies multi-tenancy. Is channel configuration isolated per tenant from day one, or is that a v2 concern?

4. **Confidence score provenance** — The score displayed on approval cards (0.91, 0.88, 0.61) — is this a property of the worker's output, the message content classifier, or something we compute separately? Affects how threshold configuration is surfaced.

5. **Campaign + approval queue collision** — If a campaign message falls below the confidence threshold while in Review mode, does it queue individually per recipient or block the entire campaign?
