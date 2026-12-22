# Customer Storefront Multi-Agent Prototype

A sample **Customer Storefront** website that takes orders for shoes, processed via a multi-bot / multi-agent workflow.

This repository contains the Grok-built prototypes, product images, system design, workflow logic, and plans for mapping to Microsoft Agent 365 / Copilot Studio / Foundry.

![Multi-Agent Orchestration for Customer Order Workflow](images/multi-agent-workflow.png)

*Sequential and conditional handoff flow: Intake Bot → RegisterBot → ClarityNeeded Bot → Order Processing Bot → Response Bot, with loop-back for clarification.*

## Overview

- **10 mock shoe products** (names inspired by quality athletic/casual brands)
- Single-page ordering form (website channel) + simulated email channel
- Multi-agent orchestration with specialized bots:
  - **IntakeBot** – accepts website form or email orders
  - **RegisterBot** – checks sender against registered list; holds PendingRegistration for 5 minutes or trashes
  - **ClarityNeeded** – AI intent matching for free-text email orders (skipped for structured web forms)
  - **OrderProcessor** – writes to system of record, reserves inventory
  - **ResponseBot** – sends confirmation (or registration request)
- Live demo dashboard that lights up the request path and shows status / system-of-record updates

## Prototypes

| File | Description |
|------|-------------|
| `storefront.html` | Original single-page storefront + workflow dashboard |
| `grok_bots_storefront.html` | Enhanced version with explicit Grok bot simulation, channel selector (website vs email), and live agent log |

Both are self-contained HTML/CSS/JS. Open them in a browser. Product images are referenced from the `images/` folder (relative paths).

### Demo registered emails
- `demo@registered.com`
- `customer@example.com`

Any other email triggers the RegisterBot pending / trash path.

## Multi-Agent Workflow

```
Intake (Website or Email)
        ↓
   RegisterBot
   (check registered list)
        ↓
   ┌─────────────┐
   │ Unregistered│ → RegisterBot emails customer
   │             │   Hold in PendingRegistration (5 min)
   │             │   → Trash if not completed
   └────────────┘
        ↓ (registered)
   ClarityNeeded
   (AI intent check – mainly for email)
        ↓
   OrderProcessor
   (system of record + inventory)
        ↓
   ResponseBot
   (confirmation to customer)
```

### Key Logic
- Website form orders are structured → ClarityNeeded is skipped.
- Email orders are free-text → ClarityNeeded agent interprets intent and matches products (or flags none available).
- Registration check is always performed.
- Live dashboard visualizes the active path, sender, and value changes.

## System Design & Plans

1. **Request intake**: Rockbot / Intake agents create text or email flows for purchase orders, support, or other requests.
2. **Agent processing**: Incoming requests trigger agents that call other agents, record requests, enter values into a system of record, and email customers.
3. **Live demo view**: Flow chart lights up along the request path; shows sender, changed values, and live system-of-record updates; then routes response to a bot that replies to the audience member.
4. **Build and conversion path**: Designed and prototyped in Grok first (time-to-demo). Target is to show it in **Microsoft Agent 365** (most customers use Microsoft). Once Agent 365 / Autopilot is available in the test tenant, convert the flow and address issues.

### Mapping to Microsoft Ecosystem
- **Copilot Studio**: Orchestrator + child/connected agents (RegisterBot, ClarityNeeded, etc.) with generative orchestration.
- **Microsoft Agent Framework** (successor to AutoGen + Semantic Kernel): Sequential or Handoff patterns.
- **Microsoft Foundry**: Host agents; enable A2A for agent-to-agent calls; publish as Autopilots (own Entra identity).
- **Agent 365**: Control plane for registry, governance, observability, and Agent Map visualization of the multi-agent flow.

## Products (mock quality-brand style)

| Product | Price | Style |
|---------|-------|-------|
| AirStride Runner | $129 | Athletic running |
| PeakFlex Trail | $149 | Trail |
| UrbanStep Casual | $89 | Casual canvas |
| EliteCourt Pro | $119 | Court / tennis |
| NightGlow Fashion | $139 | Fashion sneaker |
| ComfortSole Daily | $99 | Walking |
| SpeedDash Trainer | $109 | Training |
| ClassicLeather Oxford | $159 | Formal |
| AquaFlex Sandal | $69 | Sandal |
| WinterGrip Boot | $179 | Winter boot |

Images are in the `images/` directory.

## How to Run
1. Clone the repo.
2. Open `storefront.html` or `grok_bots_storefront.html` in a browser.
3. Ensure the `images/` folder is next to the HTML files (relative paths).
4. Select quantities, enter email, choose channel, and submit to watch the bots orchestrate.

## Next Steps
- Map bots to real Agent 365 / Copilot Studio / Foundry agents with A2A.
- Add real email intake simulation.
- Expand ClarityNeeded with actual Grok API calls for intent matching.
- Surface live path in Agent 365 Agent Map.

---
Prototype built in Grok. Designed for demonstration of multi-agent order processing and later conversion to Microsoft Agent 365.
