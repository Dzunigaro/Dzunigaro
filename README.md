```text
$ whoami
Daniel Zuniga · Full-Stack AI Developer
I build the internal platforms companies actually run on.
```

At an AI product agency, I build and ship custom internal web platforms for companies, from first call to production: data pipelines, AI assistants, dashboards and the automations around them.

<table>
  <tr>
    <td align="center" width="25%"><b>19</b><br><sub>client projects shipped or maintained</sub></td>
    <td align="center" width="25%"><b>1</b><br><sub>shared engine behind all of them</sub></td>
    <td align="center" width="25%"><b>10+</b><br><sub>industries, from manufacturing to the public sector</sub></td>
    <td align="center" width="25%"><b>235+</b><br><sub>sources one platform scrapes and summarizes daily</sub></td>
  </tr>
</table>

## What I ship

```json
{
  "ai_assistants": {
    "what": "chat over a company's own data, with reports",
    "example": "chat -> versioned PPTX / XLSX / DOCX / PDF reports",
    "industries": ["manufacturing", "research", "tourism"]
  },
  "ai_search": {
    "what": "find the closest past work in years of docs",
    "example": "top 5 similar quotes from 10 years of proposals",
    "industries": ["industrial manufacturing"]
  },
  "intelligence_and_dashboards": {
    "what": "live KPIs on top of the tools a team uses",
    "example": "235+ sources scraped daily, AI exec summary",
    "industries": ["electrical", "real estate", "public sector"]
  },
  "validation_and_reconciliation": {
    "what": "check docs and numbers so people don't",
    "example": "30k-row Amazon/Shopify/Walmart -> one report",
    "industries": ["consumer goods", "field service", "procurement"]
  },
  "workflow_automation": {
    "what": "n8n and code that remove a weekly chore",
    "example": "timesheets -> bill descriptions, emailed",
    "industries": ["professional services"]
  }
}
```

## How it's built

Every platform runs on one modular engine, so a new client starts from working auth, roles and AI chat instead of a blank repo.

```mermaid
flowchart LR
  Core["Shared engine<br/>FastAPI + plugin modules"] --> Mods["Modules<br/>auth · roles · AI chat · artifacts · analytics · data store"]
  Mods --> A["Branded platform<br/>client A"]
  Mods --> B["Branded platform<br/>client B"]
  Mods --> C["... and more"]
```

`Python` `FastAPI` `React` `TypeScript` `Supabase` `PostgreSQL` `n8n` `Claude` `Gemini` `Render` `Vercel`

## How I work

```text
* keep the engine shared, keep each client's changes in its own instance
* don't pay a model to do a regex's job
* the tool should fit the team's day, not the other way around
* ship small, get it in front of the user, iterate on real feedback
* irreversible actions wait for a human yes
```

## Latest project

**[Jarvis](https://github.com/Dzunigaro/jarvis-showcase)**: a voice-first AI that runs my own computer, a team of AI agents and itself.

---

Available for freelance work: **[Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6)**
