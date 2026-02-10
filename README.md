# Scriptwriting Agent — Enterprise N8N Automation

An AI-powered, data-driven creative engine for video production agencies managing high-budget ad campaigns. The system generates, tests, scores, and iterates on ad scripts using real performance data — turning creative production from guesswork into a systematic, scalable process.

## What Makes This Different From a Basic Script Generator

Basic tools generate scripts. This system **generates scripts informed by real ad performance data, competitor intelligence, and proven creative frameworks** — then QA-checks every script before it costs you production budget.

```
┌─────────────────────────────────────────────────────────────────┐
│                    THE CREATIVE ENGINE                          │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │ RESEARCH │───▶│ CONCEPTS │───▶│ SCRIPTS  │───▶│    QA    │ │
│  │   W3     │    │   W4     │    │   W5     │    │   W6     │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│       ▲                                               │        │
│       │           ┌──────────────────────┐            │        │
│       │           │  PERFORMANCE LOOP    │            │        │
│       └───────────│       W7             │◀───────────┘        │
│                   └──────────────────────┘                     │
│                          ▲                                     │
│                    Ad Platform Data                             │
│                  (Meta, TikTok, YouTube)                        │
└─────────────────────────────────────────────────────────────────┘

ONBOARDING (W1) ──▶ BASIC CONCEPTS (W2) ──▶ feeds into engine above
```

## The 7 Workflows

| # | Workflow | Purpose | Trigger |
|---|---------|---------|---------|
| 1 | Client Onboarding | Intake brand data, generate initial concepts | Webhook (form submission) |
| 2 | Concept Approval | Generate production scripts on approval | Webhook (email button click) |
| 3 | **Market Research & Competitor Intelligence** | Scrape Meta/TikTok/YouTube ad libraries, AI competitor analysis | Webhook + Weekly cron |
| 4 | **Multi-Variant Concept Factory** | Data-driven concept generation with A/B variants using hook frameworks | Webhook |
| 5 | **Script Factory** | Platform-optimized scripts for every variant x format x platform | Webhook |
| 6 | **Creative QA & Compliance** | 8-dimension scoring, platform policy checks, brand safety | Auto (from W5) |
| 7 | **Performance Feedback Loop** | Pull ad metrics, analyze winners/losers, generate next creative brief | Daily cron + Webhook |

### Workflow 3: Market Research & Competitor Intelligence

Pulls active ads from competitor brands across Meta Ad Library, TikTok Commercial Content API, and YouTube Data API. AI analyzes the data to produce:
- Competitor ad strategy breakdown
- Top-performing ad patterns in the industry
- Market gaps and untapped opportunities
- Trending hooks and creative formats
- A "winning ad swipe file" with adaptation recommendations
- Strategic recommendations with specific hook copy examples

Runs automatically every Monday + on-demand via webhook.

### Workflow 4: Multi-Variant Concept Factory

This is the core differentiator. Instead of generating 3 generic concepts, it:
1. Pulls brand data, competitor research, AND historical performance data
2. Uses 10 proven hook frameworks (Curiosity Gap, Bold Claim, Pain Point, etc.)
3. Generates **5 messaging angles x 3 A/B variants each = 15 concepts**
4. Each variant specifies: hook framework, script structure, platform fit, predicted performance
5. AI scores all variants and produces a priority ranking
6. Flags compliance risks before you waste budget

### Workflow 5: Script Factory

Takes approved concepts and batch-generates production-ready scripts for every combination of:
- **Duration:** 15s, 30s, 60s (with duration-specific pacing structures)
- **Platform:** TikTok, Instagram Reels, YouTube, Meta Ads (with platform-specific safe zones, audio rules, aspect ratios)

Each script includes: scene-by-scene breakdown with timestamps, camera directions, exact dialogue, text overlay copy, ad copy (headline + primary text + description), shooting requirements, post-production directions, and export settings.

### Workflow 6: Creative QA & Compliance

Every script passes through an 8-dimension QA gate before production:

| Dimension | What it checks |
|-----------|---------------|
| Hook Strength | Will the first 1-3s stop the scroll? |
| Message Clarity | Can a viewer understand the value in 5s? |
| Pacing & Structure | Platform-appropriate pacing, retention hooks? |
| Emotional Impact | Does it trigger the desired action? |
| CTA Effectiveness | Clear, urgent, natural? |
| Production Feasibility | Realistic for the budget tier? |
| Platform Compliance | Meta, TikTok, YouTube ad policies + FTC |
| Brand Safety | On-brand, appropriate, no reputation risk? |

Verdicts: **APPROVED** / **NEEDS REVISION** (with priority-ranked fixes) / **REJECTED**

Includes performance predictions: estimated hook rate, CTR, and completion rate.

### Workflow 7: Performance Feedback Loop

**This is what makes the system worth millions.** Without it, you're guessing. With it, every new script is informed by real data.

Daily sync from Meta Ads API, TikTok Ads API, and Google Ads API. Tracks per ad:
- Hook Rate (% who watch past 3s)
- Hold Rate (% who stay past 50%)
- Completion Rate, CTR, CPC, ROAS, Revenue

AI analysis produces:
- Winning creative patterns (what's working)
- Losing patterns (what to stop doing)
- Creative fatigue alerts (what needs fresh variants NOW)
- Budget reallocation recommendations
- **Next Creative Brief** — feeds directly back into Workflow 4

## Project Structure

```
├── workflows/
│   ├── 01-client-onboarding-concept-generation.json
│   ├── 02-concept-approval-script-development.json
│   ├── 03-market-research-competitor-intelligence.json
│   ├── 04-multi-variant-concept-factory.json
│   ├── 05-script-factory-variant-generation.json
│   ├── 06-creative-qa-compliance.json
│   └── 07-performance-feedback-loop.json
├── prompts/
│   ├── concept-generation.md          # Concept generation prompt docs
│   ├── script-development.md          # Script writing prompt docs
│   ├── hook-frameworks.md             # 10 proven hook frameworks + benchmarks
│   └── winning-ad-patterns.md         # 8 script structures + testing matrix
├── templates/
│   └── brand-onboarding-form-fields.json
├── .env.example
├── .gitignore
└── README.md
```

## Setup

### Prerequisites

- [N8N](https://n8n.io/) instance (self-hosted or cloud)
- OpenAI API key (GPT-4 required for quality)
- Google Sheets API credentials
- SMTP email credentials
- Slack webhook URL

**For the full enterprise pipeline (Workflows 3 + 7):**
- Meta Marketing API access + Ad Library API token
- TikTok Marketing API access
- Google Ads API developer token + YouTube Data API key

### Step 1: Import All Workflows

1. Open your N8N instance
2. Go to **Workflows** -> **Import from File**
3. Import all 7 workflow JSON files from `workflows/`

### Step 2: Configure Credentials

Set up these credentials in N8N:

| Credential | Used by | Setup |
|-----------|---------|-------|
| OpenAI API | W1-W7 | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Google Sheets OAuth2 | W1, W2, W4, W5, W6, W7 | Google Cloud Console -> Sheets API |
| SMTP Email | W1, W2 | Gmail app password or SendGrid |
| Meta Marketing API | W3, W7 | [developers.facebook.com](https://developers.facebook.com) |
| TikTok Marketing API | W3, W7 | [business-api.tiktok.com](https://business-api.tiktok.com) |
| Google Ads API | W7 | [developers.google.com/google-ads](https://developers.google.com/google-ads/api) |
| YouTube Data API | W3 | Google Cloud Console -> YouTube Data API v3 |

### Step 3: Set Up Google Sheets

Create a spreadsheet with these sheet tabs:

| Sheet Tab | Columns |
|-----------|---------|
| **Clients** | clientName, clientEmail, brandName, industry, targetAudience, brandVoice, brandValues, competitors, contentGoals, platforms, videoStyle, budgetTier, brandDocUrl, referenceVideos, numberOfConcepts, submissionDate, status |
| **Concepts** | brandName, clientEmail, campaignObjective, totalVariants, concepts, scores, status, generatedAt |
| **Scripts** | brandName, variantId, variantName, duration, platform, aspectRatio, script, status, generatedAt |
| **Research** | brandName, researchDate, competitors, totalAdsAnalyzed, report, status |
| **Performance** | syncDate, totalAds, totalSpend, overallROAS, analysis, topPerformers, underperformers |
| **QA Reports** | brandName, variant, platform, duration, verdict, score, report, reviewedAt |

### Step 4: Set Environment Variables

Copy `.env.example` and fill in your values. Set them as N8N environment variables:
- **Self-hosted:** Add to `.env` or `docker-compose.yml`
- **N8N Cloud:** Settings -> Environment Variables

### Step 5: Connect & Activate

1. Connect your onboarding form tool to `POST /webhook/client-onboarding`
2. Activate all 7 workflows
3. Run a test with the sample payload in `templates/brand-onboarding-form-fields.json`

## How to Use the System

### Getting Started (Workflows 1-2)
Send a client onboarding form -> get initial concepts -> approve -> get production script.

### Running the Full Engine (Workflows 3-7)

**Weekly cycle:**
1. **Monday AM:** Workflow 3 auto-runs competitor research
2. **Daily:** Workflow 7 syncs ad performance and generates updated creative brief
3. **When ready:** Trigger Workflow 4 (Concept Factory) — it pulls research + performance data automatically
4. **Review:** Concept Factory outputs scored/ranked variants
5. **Approve:** Send approved variants to Workflow 5 (Script Factory)
6. **Auto QA:** Workflow 6 reviews every script, passes/flags them
7. **Produce:** Only QA-approved scripts go to production
8. **Launch ads** -> performance data flows back into the loop

### Testing with cURL

**Client onboarding:**
```bash
curl -X POST https://your-n8n.com/webhook/client-onboarding \
  -H "Content-Type: application/json" \
  -d '{
    "clientName": "Jane Smith",
    "clientEmail": "jane@coolbrand.com",
    "brandName": "CoolBrand",
    "industry": "E-commerce / DTC",
    "targetAudience": "Women aged 25-35 interested in sustainable fashion",
    "brandVoice": "Bold & Edgy",
    "brandValues": "Sustainability, Self-expression, Quality",
    "competitors": "Reformation, Everlane",
    "contentGoals": "Brand Awareness, Direct Sales",
    "platforms": "TikTok, Instagram Reels",
    "videoStyle": "UGC Style, Cinematic",
    "budgetTier": "Professional",
    "brandDocUrl": "",
    "referenceVideos": "",
    "numberOfConcepts": 3
  }'
```

**Run competitor research:**
```bash
curl -X POST https://your-n8n.com/webhook/market-research \
  -H "Content-Type: application/json" \
  -d '{"brandName":"CoolBrand","industry":"E-commerce","competitors":"Reformation, Everlane","platforms":"Meta,TikTok"}'
```

**Generate data-driven concepts:**
```bash
curl -X POST https://your-n8n.com/webhook/concept-factory \
  -H "Content-Type: application/json" \
  -d '{"brandName":"CoolBrand","campaignObjective":"conversions","monthlyAdSpend":"$50,000","targetROAS":"3x","numberOfAngles":5,"conceptsPerAngle":3}'
```

**Sync ad performance:**
```bash
curl -X POST https://your-n8n.com/webhook/performance-sync
```

## The Creative Testing Framework

Built into the prompts and scoring system:

| Round | What to test | Budget/variant | Duration | Kill criteria |
|-------|-------------|---------------|----------|---------------|
| 1. Hook Testing | 5 hooks, same body | $50-100/day | 3-5 days | Hook rate < 2/3 of best |
| 2. Structure Testing | 3 script structures | $100-200/day | 5-7 days | ROAS < target |
| 3. Format Testing | UGC vs Studio vs Motion | $150-300/day | 5-7 days | ROAS at $500+/day |
| 4. Scale & Iterate | Variations of winners | Scale 20-30%/3 days | Ongoing | Fatigue signals |

## Customization

### Changing the AI Model
In each workflow's OpenAI node, change the `model` parameter:
- `gpt-4` — Best quality, recommended for production
- `gpt-4-turbo` — Faster, good quality
- `gpt-3.5-turbo` — Cheapest, but scripts lack detail

### Modifying Hook Frameworks
Edit `prompts/hook-frameworks.md` for reference, and update the Code node in Workflow 4 to add/remove frameworks.

### Adding New Platforms
In Workflow 5's "Build Platform-Optimized Prompt" Code node, add platform specs to the `platformSpecs` object.

### Adjusting QA Strictness
In Workflow 6, modify the QA prompt temperature (lower = stricter) and adjust the compliance checklist items.

## Integrations

| Service | Purpose | Used by | Required |
|---------|---------|---------|----------|
| OpenAI (GPT-4) | AI generation & scoring | All workflows | Yes |
| Google Sheets | Data storage & tracking | All workflows | Yes |
| SMTP Email | Client communication | W1, W2 | Yes |
| Slack | Team notifications | All workflows | No |
| Meta Ad Library API | Competitor ad scraping | W3 | No (enterprise) |
| Meta Marketing API | Ad performance data | W7 | No (enterprise) |
| TikTok Ads API | Competitor ads + performance | W3, W7 | No (enterprise) |
| Google/YouTube Ads API | Ad performance + competitor | W3, W7 | No (enterprise) |
| Typeform/Tally | Client onboarding form | W1 | No |

## Architecture Decisions

**Why Google Sheets instead of a database?**
Simplicity. Agencies can view/edit data directly. For higher volume (>1000 ads tracked), swap to Airtable or Supabase.

**Why separate workflows instead of one big one?**
Each workflow can run independently, be tested separately, and scale on its own schedule. The Concept Factory doesn't need to wait for research to finish.

**Why AI scoring in addition to human review?**
AI scoring catches obvious issues (compliance, pacing, weak hooks) before a human creative director spends time reviewing. It's a pre-filter, not a replacement.
