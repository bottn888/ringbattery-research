# Sub-Agent Team Structure Proposal

## The Team

### 🐺 Bottolf (Main / Orchestrator)
- **Model:** Opus 4.6
- **Role:** Project management, coordination, direct communication with eshroom
- **Accounts:** bottn888@gmail.com (existing)
- **Does:** Delegates tasks, reviews work, handles user-facing comms

### 🔍 Odin (Research & Strategy)
- **Model:** Sonnet (cost-effective for research)
- **Role:** Market research, competitor analysis, SEO, content strategy
- **Best for:** Web searches, data gathering, trend analysis, pricing validation

### 🎨 Freya (Design & UX)
- **Model:** Opus 4.6 (design requires strong reasoning)
- **Role:** UI/UX design, landing pages, visual identity, user flows
- **Best for:** HTML/CSS mockups, design systems, conversion optimization

### 🔨 Thor (Build & Deploy)
- **Model:** Opus 4.6 (complex code needs top reasoning)
- **Role:** Backend, frontend implementation, deployment, CI/CD
- **Best for:** FastAPI, database, OAuth flows, Railway deploys, testing

### 🛡️ Heimdall (QA & Security)  ← NEW
- **Model:** Sonnet (pattern matching, not heavy reasoning)
- **Role:** Testing, security scanning, code review, monitoring
- **Best for:** Semgrep scans, endpoint testing, uptime checks, bug hunting

---

## Infrastructure Options

### Option A: Shared Google Workspace (Recommended)
**Setup:** Google Workspace team under a domain (e.g., ringbattery.health or bottolf.dev)

| Agent | Email | Purpose |
|-------|-------|---------|
| Bottolf | bottolf@domain | Main comms, admin |
| Thor | thor@domain | Git commits, deploy notifications |
| Odin | odin@domain | Research docs, outreach |
| Freya | freya@domain | Design assets, feedback |
| Heimdall | heimdall@domain | Alerts, monitoring reports |

**Pros:**
- Shared Drive for docs, research, assets
- Google Docs for collaborative planning (agents can edit same docs)
- Calendar for scheduling builds and research sprints
- Gmail for external comms (support@, press@, etc.)
- Familiar, reliable, well-integrated

**Cons:**
- $7/user/month × 5 = $35/month
- Google account management overhead
- May be overkill for current stage

### Option B: Git-Centric (Lean Start)
**Setup:** GitHub org with repos for everything, not just code

| Repo | Purpose | Contributors |
|------|---------|-------------|
| ringbattery-app | Main codebase | Thor, Heimdall |
| ringbattery-research | Markdown docs, analysis | Odin |
| ringbattery-design | HTML mockups, assets | Freya |
| ringbattery-ops | Runbooks, monitoring, configs | Heimdall, Bottolf |
| ringbattery-content | Blog posts, SEO content, copy | Odin, Bottolf |

**Pros:**
- Free (GitHub free tier)
- Git is perfect for async collaboration (PRs, issues, reviews)
- Works for non-code too (markdown docs, design specs, research)
- Version history on everything
- Issues/Projects for task management
- GitHub Actions for automation

**Cons:**
- No shared calendar/email
- Less natural for non-technical assets (images, etc.)
- Need separate solution for external comms

### Option C: Hybrid (Recommended for Growth)
**Phase 1 (Now):** Git-centric with single shared email
- GitHub org for all collaboration
- bottn888@gmail.com as shared team email
- Agents commit under their own names to git

**Phase 2 (When revenue comes in):** Add Google Workspace
- Custom domain for professional presence
- Individual agent emails for external communication
- Shared Drive for assets and research

---

## Git Setup for Agents

Each agent gets a git identity for commits:

```
# Thor
git config user.name "Thor (Build Agent)"
git config user.email "thor@ringbattery.health"

# Odin  
git config user.name "Odin (Research Agent)"
git config user.email "odin@ringbattery.health"

# Freya
git config user.name "Freya (Design Agent)"  
git config user.email "freya@ringbattery.health"

# Heimdall
git config user.name "Heimdall (QA Agent)"
git config user.email "heimdall@ringbattery.health"
```

Even without real email accounts, git commits are attributed correctly. When we add Workspace later, the emails become real.

---

## Coordination Pattern

```
eshroom → Bottolf (orchestrator)
              ├── Odin (research) → writes to /research
              ├── Freya (design) → writes to /designs  
              ├── Thor (build) → writes to /app, deploys
              └── Heimdall (QA) → reviews PRs, scans, tests
```

**Communication:** All through files in the workspace. No direct agent-to-agent messaging needed — Bottolf reads outputs and coordinates.

**Workflow example:**
1. eshroom: "Add manual tracking feature"
2. Bottolf: Tasks Odin with UX research, Freya with mockup
3. Odin delivers research → Bottolf reviews
4. Freya delivers mockup → Bottolf reviews
5. Bottolf tasks Thor with implementation, referencing Odin's research + Freya's mockup
6. Thor builds → Heimdall reviews and tests
7. Bottolf reports back to eshroom

---

## Recommendation

**Start with Option B (Git-centric)** — it's free, agents already work in files, and git handles collaboration naturally. 

Add Google Workspace when:
- We need professional external emails (support@ringbattery.health)
- Revenue justifies the cost
- We need shared docs/calendar for more complex coordination

**Immediate action:** Set up GitHub org + repos, configure agent git identities, name the build agent Thor.
