# Daniel Zuniga

### I build AI systems that hear, decide, use tools, and show their work.

Full-Stack AI Developer. Voice agents, browser and desktop automation, n8n workflows, and the web apps around them, end to end.

```text
intent -> route the work -> act with tools -> check the result -> remember what matters
```

## Currently building: [Jarvis](https://github.com/Dzunigaro/jarvis-showcase)

A voice-first agent that runs my own PC. It hears its name, controls the desktop and browser, reads the screen, keeps my day on track, works from my notes, and hands coding tasks to AI agents.

https://github.com/user-attachments/assets/16b4cf62-1638-421b-9e94-96fca62ffc0b

<table>
  <tr>
    <td align="center" width="25%"><b>73 ms</b><br><sub>a real "set the volume to 30" turn on the fast path, no model involved</sub></td>
    <td align="center" width="25%"><b>3-rung brain</b><br><sub>Gemini, Claude, Groq, with automatic fallback</sub></td>
    <td align="center" width="25%"><b>2 machines</b><br><sub>Linux GPU server runs the brain, Windows laptop does the hands</sub></td>
    <td align="center" width="25%"><b>Taint gate</b><br><sub>web or email text can't trigger privileged tools in the same turn</sub></td>
  </tr>
</table>

**[See the case study, architecture and full walkthrough](https://github.com/Dzunigaro/jarvis-showcase)**

## How I think about AI software

The interesting part starts after the model produces text. A request should end in a result you can see: a task done in the browser, a window moved, a workflow run, a decision surfaced.

- **Don't pay a model to do a regex's job.** Predictable requests take a deterministic path. Models handle ambiguity and planning.
- **Route by capability, latency and cost.** The cheapest model that can do the job goes first.
- **Narrow tools, real feedback, clear approval lines.** Agents check what actually happened, and irreversible actions wait for a yes.
- **Memory is a product feature.** Durable notes and decisions beat an ever-growing chat transcript.
- **Build the interface that earns trust.** People should be able to see, interrupt and correct what the system is doing.

## What I build

| | |
|---|---|
| **AI agents that use tools** | browser, desktop, APIs, data, coding-agent workflows |
| **Voice interfaces** | wake word, streaming speech, barge-in, natural replies |
| **Automation that holds up** | n8n, integrations, scrapers, scheduled jobs, guardrails |
| **Full-stack AI products** | FastAPI backends, React frontends, real-time state, deployment |

<details>
<summary><b>Working set</b></summary>
<br>

**AI and voice:** Claude · Gemini · Groq · local models · Pipecat · Whisper · tool use<br>
**Backend and data:** Python · FastAPI · Node.js · Supabase · PostgreSQL · SQLite<br>
**Frontend:** React · Vite · TypeScript<br>
**Automation:** n8n · browser automation · Windows UI Automation · scrapers<br>
**Infrastructure:** Linux · Docker · Tailscale

</details>

## Let's build something useful

I take freelance work on AI agents, automation, voice interfaces and full-stack products.

**[Work with me on Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6)**
