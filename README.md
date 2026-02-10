# Scriptwriting Agent — N8N Automation

An AI-powered scriptwriting automation for video production agencies. When a client submits a brand onboarding form, the agent researches the brand, generates video concepts, and — upon approval — develops full production-ready scripts with shooting directions and video editing instructions.

## How It Works

```
Client fills onboarding form
        │
        ▼
┌─────────────────────────────┐
│  WORKFLOW 1                 │
│  Client Onboarding &        │
│  Concept Generation         │
│                             │
│  1. Receive form data       │
│  2. Store brand info        │
│  3. Fetch brand document    │
│  4. AI generates concepts   │
│  5. Email concepts + links  │
│  6. Log & notify team       │
└──────────┬──────────────────┘
           │
    Client clicks
   "Approve Concept"
           │
           ▼
┌─────────────────────────────┐
│  WORKFLOW 2                 │
│  Concept Approval &         │
│  Script Development         │
│                             │
│  1. Receive approval        │
│  2. Fetch brand + concepts  │
│  3. AI writes full script   │
│  4. Email production script │
│  5. Log & notify team       │
└─────────────────────────────┘
```

## Project Structure

```
├── workflows/
│   ├── 01-client-onboarding-concept-generation.json   # Workflow 1
│   └── 02-concept-approval-script-development.json    # Workflow 2
├── prompts/
│   ├── concept-generation.md       # AI prompt docs for concept generation
│   └── script-development.md       # AI prompt docs for script writing
├── templates/
│   └── brand-onboarding-form-fields.json   # Form field definitions + sample payload
├── .env.example                    # Environment variable template
├── .gitignore
└── README.md
```

## Setup

### Prerequisites

- [N8N](https://n8n.io/) instance (self-hosted or cloud)
- OpenAI API key (GPT-4 recommended)
- Google Sheets API credentials (for data storage)
- SMTP email credentials (Gmail, SendGrid, etc.)
- Slack webhook URL (optional, for team notifications)

### Step 1: Import Workflows

1. Open your N8N instance
2. Go to **Workflows** → **Import from File**
3. Import `workflows/01-client-onboarding-concept-generation.json`
4. Import `workflows/02-concept-approval-script-development.json`

### Step 2: Configure Credentials

In N8N, set up the following credentials:

| Credential       | Where to get it                                     |
| ---------------- | --------------------------------------------------- |
| **OpenAI API**   | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| **Google Sheets** | Google Cloud Console → APIs → Sheets API → OAuth2  |
| **SMTP Email**   | Your email provider (Gmail app password, SendGrid, etc.) |

### Step 3: Set Up Google Sheets

Create a Google Spreadsheet with 3 sheets (tabs):

1. **Clients** — columns: `clientName`, `clientEmail`, `brandName`, `industry`, `targetAudience`, `brandVoice`, `brandValues`, `competitors`, `contentGoals`, `platforms`, `videoStyle`, `budgetTier`, `brandDocUrl`, `referenceVideos`, `numberOfConcepts`, `submissionDate`, `status`

2. **Concepts** — columns: `brandName`, `clientEmail`, `concepts`, `status`, `generatedAt`

3. **Scripts** — columns: `brandName`, `clientEmail`, `approvedConcept`, `script`, `status`, `completedAt`

### Step 4: Configure Environment Variables

Copy `.env.example` to `.env` and fill in your values. Then set these as N8N environment variables via:
- **Self-hosted:** Add to your `.env` file or `docker-compose.yml`
- **N8N Cloud:** Settings → Environment Variables

### Step 5: Connect Your Form

The webhook endpoint for client onboarding is:

```
POST https://your-n8n-instance.com/webhook/client-onboarding
```

Connect this to your form tool of choice:

- **Typeform**: Use webhook integration to POST to the endpoint
- **Google Forms**: Use Apps Script or Zapier to forward submissions
- **Tally**: Native webhook integration
- **Custom form**: POST JSON matching the payload in `templates/brand-onboarding-form-fields.json`

### Step 6: Activate Workflows

1. Open each workflow in N8N
2. Click **Active** toggle in the top-right
3. Test with the sample payload from `templates/brand-onboarding-form-fields.json`

## Testing

Send a test request using curl:

```bash
curl -X POST https://your-n8n-instance.com/webhook/client-onboarding \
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

## What the Scripts Include

When a concept is approved, the AI generates a full production script with:

- **Scene-by-scene script** with exact dialogue, camera directions, and timestamps
- **Shooting directions** — locations, talent, props, lighting, camera equipment
- **Video editing directions** — pacing, color grading, music cues, text animations
- **Export settings** — resolution, frame rate, and codec per platform
- **Production notes** — shoot duration estimate, deliverables checklist

## Customization

### Changing the AI Model

In each workflow, find the OpenAI node and change the `model` parameter. Options:
- `gpt-4` — Best quality (recommended)
- `gpt-4-turbo` — Faster, slightly lower quality
- `gpt-3.5-turbo` — Cheapest, less detailed scripts

### Modifying Prompts

AI prompts are built in the **Code nodes** within each workflow. Reference the docs in `prompts/` for the full prompt structure. Key parameters:
- **Temperature**: 0.8 for concepts (creative), 0.7 for scripts (structured)
- **Max tokens**: 4000 for concepts, 8000 for scripts

### Adding More Concept Options

Change `numberOfConcepts` in the form (default: 3). The prompt and approval email dynamically adjust.

## Integrations

| Service         | Purpose                          | Required |
| --------------- | -------------------------------- | -------- |
| OpenAI (GPT-4)  | Concept generation & scriptwriting | Yes     |
| Google Sheets    | Brand data storage & tracking    | Yes      |
| SMTP Email       | Client communication & delivery  | Yes      |
| Slack            | Team notifications               | No       |
| Typeform/Tally   | Client onboarding form           | No       |
