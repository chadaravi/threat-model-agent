# Threat Modeling Agent

> Makes a STRIDE threat model the by-product of a design-review request — not a week of an engineer's time nobody has to spare.

**Agent 2 of 7 in a security-automation series** — a reasoning layer between the security tools you already run and the team that has to act on their output. Read the full writeup: *Threat Modeling Everyone Skips, Done Automatically* (Medium — link in profile).

Status: **reference architecture + runnable skeleton.** The five-stage pattern, the prompts, and the integration points are real and complete; the scanner/ticketing clients are stubbed for you to point at your own tools and credentials.

---

## The problem

Threat modeling is valuable and almost nobody does it consistently, because a security engineer has to read every design doc, map trust boundaries, and write it up under deadline. This agent triggers on a Jira security-review submission, checks the design package is complete before doing anything else, and only then runs a structured STRIDE analysis.

## Architecture

![Threat Modeling Agent architecture](docs/14-completeness-loop.png)

*The completeness gate: the agent refuses to proceed on an incomplete package and loops until it's fixed.*

![Threat Modeling Agent architecture](docs/15-stride-pipeline.png)

*Once complete, extraction and STRIDE analysis run, delivering a threat model, design gaps, and a Slack summary.*

## How it works

1. **Trigger** — A developer submits a security-review Jira ticket with HLD, LLD, and design-read docs attached.
2. **Collect** — The agent checks the package is complete and internally consistent before reading anything for content.
3. **Reason** — If incomplete, it comments exactly what's missing and stops — it never guesses. Once complete, it extracts components, data flows, and trust boundaries, then runs STRIDE.
4. **Act** — Posts the threat model and design gaps to the ticket, and drops a Slack summary linking to the output.
5. **Gate & loop** — Moving the ticket status forward re-triggers the completeness check automatically — same ticket, same tool, no new step for the developer.

## Getting started

### Prerequisites

- Python 3.11+
- An Anthropic API key ([console.anthropic.com](https://console.anthropic.com))
- Access credentials for the tools this agent wraps (see **Configuration** below)

### Installation

```bash
git clone https://github.com/chadaravi/threat-model-agent.git
cd threat-model-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### Configuration — where the LLM API key goes

Copy the example environment file and fill in your own values:

```bash
cp .env.example .env
```

Open `.env` and set:

```
ANTHROPIC_API_KEY=sk-ant-...
JIRA_API_TOKEN=...
JIRA_BASE_URL=...
SLACK_WEBHOOK_URL=...
```

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | LLM reasoning calls (completeness check + STRIDE analysis) |
| `JIRA_API_TOKEN` | Reads the review ticket and attached docs, posts results |
| `JIRA_BASE_URL` | Your Jira instance |
| `SLACK_WEBHOOK_URL` | For the #security summary |

`ANTHROPIC_API_KEY` is the only value required to run the agent's reasoning step end to end against sample/mock data. The rest connect it to your real tools. **`.env` is already in `.gitignore` — never commit it.** For CI, set the same names as encrypted secrets in your pipeline (GitHub Actions → repo Settings → Secrets and variables → Actions).

### Usage

```bash
python src/agent.py --ticket SEC-4821
```

See `src/agent.py` for the entry point and `src/stages/` for each of the five stages, implemented as separate, testable functions.

## Repository structure

```
threat-model-agent/
├── src/
│   ├── agent.py            # CLI entry point, wires the five stages together
│   └── stages/
│       ├── trigger.py      # what starts a run
│       ├── collect.py      # calls the underlying scanner/tool
│       ├── reason.py       # the LLM reasoning step — uses ANTHROPIC_API_KEY
│       └── act.py          # ticket filing / PR comments / alerts
├── docs/
│   └── *.png               # architecture diagrams referenced above
├── .env.example
├── requirements.txt
├── LICENSE
└── README.md
```

## Roadmap

- [x] Five-stage architecture and prompts
- [x] CLI skeleton with mock data path
- [ ] Live integration wiring for the tools listed in Configuration
- [ ] Baseline / suppression persistence (file-backed → swap for a real store)
- [ ] Test suite against recorded fixtures

## Part of the series

This agent shares one architecture with six others — trigger, collect, reason, act, gate & loop — applied to a different security tool each time:

1. [vuln-triage-agent](https://github.com/chadaravi/vuln-triage-agent)
2. [threat-model-agent](https://github.com/chadaravi/threat-model-agent)
3. [dast-agent](https://github.com/chadaravi/dast-agent)
4. [sast-agent](https://github.com/chadaravi/sast-agent)
5. [sbom-agent](https://github.com/chadaravi/sbom-agent)
6. [container-risk-agent](https://github.com/chadaravi/container-risk-agent)
7. [iac-blast-radius-agent](https://github.com/chadaravi/iac-blast-radius-agent)

## License

MIT — see [LICENSE](LICENSE).
