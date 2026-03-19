# Use Case 06 — SLA Monitoring & Breach Alert Automation

**Category:** IT Operations & ITSM
**Author:** Christopher Ayodeji Ojo — [Trublshut](https://whop.com/trublshut)
**Tools:** Microsoft Power Automate · Jira REST API · Microsoft Teams · SharePoint

---

## 🔴 The Problem

SLA breaches are discovered after the fact. IT managers have no real-time visibility into tickets approaching their deadlines — customers experience service failures before IT has even noticed the SLA is at risk.

By the time a breach is identified manually, it is already too late. The only way to prevent breaches is to know they are coming before they happen — and manual queue monitoring cannot do that reliably.

---

## ✅ The Solution

A scheduled automation that continuously monitors open Jira tickets against their SLA deadlines, sends proactive warnings when tickets are approaching breach, and escalates immediately to managers when breaches occur — all without anyone having to watch a dashboard.

Early warning replaces reactive firefighting.

---

## ⚙️ How It Works

```
Power Automate scheduled trigger (every 30 mins)
        ↓
Query Jira API: all open tickets + SLA due timestamps
        ↓
For each ticket: calculate time remaining vs SLA threshold
        ↓
Ticket using > 80% of SLA time → warning alert to assignee
        ↓
Ticket past 100% of SLA → breach alert to manager + team
        ↓
Post structured alert card to Teams channel with ticket details
        ↓
Update Jira ticket: add SLA warning / breach comment + flag
        ↓
Log all breach events to SharePoint reporting dashboard
```

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| Power Automate | Scheduling + logic + alert orchestration |
| Jira REST API | Open ticket query + SLA data + ticket update |
| Microsoft Teams | Warning and breach alert cards |
| SharePoint | Breach log + SLA performance reporting |

---

## 🔧 Key Logic

- **SLA thresholds** configured per priority level (P1: 1hr, P2: 4hr, P3: 8hr, P4: 24hr — all configurable)
- **Warning threshold:** 80% of SLA time elapsed → warning sent to assignee only
- **Breach threshold:** 100% of SLA time elapsed → breach alert sent to assignee + IT Manager + Teams channel
- **Deduplication:** tickets already flagged in this run are skipped in the next run to avoid repeat alert spam — only new threshold crossings trigger alerts
- **Alert card fields:** ticket ID, title, priority, assignee, SLA type, time remaining / elapsed, direct Jira link
- **SharePoint log:** one row per breach event — ticket ID, breach time, priority, assignee, resolution time (updated when ticket closes)
- **Weekly summary:** Power Automate generates a weekly SLA performance digest from the SharePoint log and emails it to IT management

---

## 📊 Outcomes

- ✅ Proactive SLA management — teams know a ticket is at risk before it breaches
- ✅ Breach rates reduced through consistent early warning
- ✅ Managers have real-time SLA visibility without manual monitoring
- ✅ Historical breach data available for trend analysis and process improvement
- ✅ No human needs to watch a dashboard — the system watches it for them

---

## 📁 How to Use This

1. In Power Automate, create a Recurrence trigger (every 30 minutes)
2. Use an HTTP action to call the Jira REST API: `GET /rest/api/3/search` with JQL `status != Done` to retrieve all open tickets
3. For each ticket, read the `created` timestamp and `priority` — calculate SLA due time based on your SLA policy
4. Use a Condition block: if `(current_time - created) / sla_duration > 0.8` → warning branch; if `> 1.0` → breach branch
5. Warning branch: post Teams card to assignee's channel
6. Breach branch: post Teams card to IT Manager + IT channel + update Jira with breach comment
7. Write breach events to a SharePoint list: ticket ID, priority, assignee, breach timestamp
8. Add a separate weekly scheduled flow to aggregate the SharePoint breach list into a summary email

---

## 🔗 Related Use Cases

- [Use Case 01 — IT Service Request Auto-Routing](./UC-01-IT-Service-Request-Auto-Routing.md)
- [Use Case 05 — IT Incident Triage & Escalation Bot](./UC-05-IT-Incident-Triage-Escalation-Bot.md)

---

*© 2026 Christopher Ayodeji Ojo · Trublshut AI Automation · christopherayodeji131@gmail.com*
