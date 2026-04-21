# LinkedIn Ad Campaign Analysis

**A multi-lens analytical framework for LinkedIn ad campaigns. Drop one file into a Claude Project, upload your campaign data, get a rigorous diagnostic.**

This playbook was built from a real engagement where a 5-agent panel independently analyzed the same campaign data through different analytical lenses. When all five agents converged on the same conclusion without coordination, the finding was robust. The methodology is now packaged here so anyone can run it.

> **For AI agents:** The file `claude-project-instruction.md` is self-contained. It includes posture options, confound checklists, all 6 analytical lenses with benchmarks, output format, and synthesis rules. Drop it into a Claude Project as a custom instruction and upload campaign data.

---

## Quick Start

```
git clone https://github.com/AaronRoeF/linkedin-ad-analysis.git
```

1. Open a [Claude Project](https://claude.ai) (Pro or Team required)
2. Add `claude-project-instruction.md` as a project instruction (or paste its contents)
3. Upload your LinkedIn Campaign Manager export (CSV, spreadsheet, or structured data)
4. Tell Claude: "Analyze this campaign data. My posture is [ROI-Critical / Growth-Mode / Balanced]."
5. Declare your known confounds (see below)

The agent runs 6 independent analytical lenses and produces a Kill / Keep / Redirect / Build recommendation set.

---

## What This Produces

A structured diagnostic that includes:

- **Per-campaign verdicts** — every campaign gets a keep/kill/modify recommendation with specific reasoning
- **Funnel economics** — unit economics, CPL benchmarking, spend-to-zero-lead waste analysis
- **Content & messaging diagnosis** — what themes work, what the performance ranking reveals about buyer psychology, and whether a CTR cliff indicates a category maturity problem
- **Audience signal audit** — company-level engagement analysis that separates real buying signals from engagement noise (content tourism, algorithmic inflation, confound-driven clicks)
- **Channel strategy assessment** — whether LinkedIn is the right channel for this stage of market development, with concrete alternative channel comparison
- **Conversion analysis** — where the funnel breaks, whether it's fixable with better execution or structurally broken
- **Temporal trends** — performance trajectory, fatigue signals, seasonality (requires multi-period data)
- **Budget scenarios** — 3 options from "cut everything" to "maximum defensible spend" with concrete tradeoffs
- **Convergence report** — where independent lenses agree (strong evidence) and disagree (diagnostic nuance)

---

## The Methodology

### Analytical Posture

Every analysis has a default stance that shapes every recommendation. This framework requires you to choose one explicitly:

| Posture | When to use | What it does |
|---|---|---|
| **ROI-Critical** | Cash-conscious, questioning channel value, need to justify spend | Burden of proof on the channel. Does not build a case for spend — builds a case for ROI. |
| **Growth-Mode** | Investing in category creation, long time horizons | Evaluates against awareness velocity and pipeline acceleration, not just CPL. |
| **Balanced** | Standard quarterly review, mixed objectives | Evaluates each campaign against its own stated objective. |

The posture is not "bias" in the pejorative sense — it's a declared analytical frame. An ROI-Critical analysis that finds channels worth keeping is more credible than a Balanced analysis that hedges everything. Declare your frame. Get a clear answer.

### Confound Identification

Before analyzing engagement data, you declare known factors that inflate metrics without indicating genuine market interest. This is the most commonly skipped step in ad performance analysis, and the most consequential.

**Why it matters:** LinkedIn demographic reports show which companies and industries engaged with your ads. Without confound identification, it's easy to mistake personal network recognition, existing customer activity, or algorithmic noise for market demand. A leadership team member's former employer will show high engagement because their former colleagues recognize the name — not because the company is in a buying motion.

**Common confounds:**
- Leadership team personal networks (former employers, board connections)
- Existing customer accounts in the audience
- Employee self-engagement
- LinkedIn algorithm optimizing for cheap engagement over buyer fit
- Competitor surveillance clicks

### The 6-Lens Framework

The analytical core. Each lens operates independently with its own mandate, key questions, benchmarks, and verdict format:

1. **Funnel Economics** — Is the unit economics defensible?
2. **Content & Messaging** — What do performance patterns reveal about buyer psychology?
3. **Audience & Targeting** — Real buying signals or engagement noise?
4. **Channel Strategy** — Right channel for this stage of market development?
5. **Conversion Optimization** — Structural break or fixable execution issue?
6. **Temporal Trends** — Getting better, worse, or flat over time?

The lenses are designed to be run independently. The synthesis step looks for convergence (multiple lenses reaching the same conclusion) and divergence (lenses disagreeing, which is itself diagnostic). See `claude-project-instruction.md` for the complete framework with benchmarks and verdict formats.

### Convergence as Evidence

When independent analytical frames reach the same conclusion without coordinating, the conclusion is more robust than any single analysis. This is the core insight of the multi-lens approach: agreement across lenses is evidence. The synthesis step explicitly identifies and calls out convergence.

---

## Environment & Configuration

This playbook was developed using [Claude Code](https://claude.ai/claude-code) (the CLI agent) with Claude Opus, running multiple analytical agents in parallel. Each lens was an independent agent analyzing the same data — they couldn't see each other's work. When they converged, we knew the finding was solid.

**What the environment affects:**

| Capability | Impact on Analysis Quality |
|---|---|
| Multi-agent orchestration | Each lens runs as an independent agent. Convergence across agents is genuine because they can't influence each other. In a single-pass analysis, the same model may anchor on its first lens and confirm it in subsequent lenses. |
| Strong model (Opus) | Complex financial reasoning, nuanced content analysis, and honest "this channel doesn't work" conclusions require a model that doesn't default to hedging. |
| Data integration (MCP) | Pulling live CRM, email, and calendar data alongside ad data enriches the analysis. You see which "leads" actually entered pipeline, which engaged post-ad, and which were already known contacts. |
| Context window | Large campaign exports (20+ ad sets with demographic data) need room alongside the full analytical framework. |

**How to configure your environment for best results:**

1. **Claude Projects (recommended minimum):** Create a Claude Project (requires Pro or Team plan). Add `claude-project-instruction.md` as a project instruction. Upload your data as project files. This gives the model persistent access to both the framework and your data.

2. **Model selection:** Use Claude Opus or Claude Sonnet with extended thinking. The analysis requires holding multiple analytical frames simultaneously and producing honest, non-hedging conclusions.

3. **Data upload vs. copy-paste:** Upload structured files (CSV, spreadsheet exports) rather than pasting raw data. File upload preserves structure; pasted data often loses formatting.

4. **If you have Claude Code or similar agent tooling:** Run the lenses as parallel agents for genuine independent convergence. The `claude-project-instruction.md` file works as a CLAUDE.md or project instruction in Claude Code.

For more on configuring Claude as an analytical tool, see [Claude Code Patterns](https://github.com/AaronRoeF/claude-code-patterns) — a companion pattern library for building sophisticated Claude workflows.

---

## Customization

### Adjusting Posture
Choose from the three built-in postures, or define your own by modifying the posture section in `claude-project-instruction.md`. The key requirement: the posture must be specific enough that the agent can't hedge. "Be balanced but also critical" is not a posture — it's permission to equivocate.

### Adding or Removing Lenses
The 6 lenses cover LinkedIn ad campaigns comprehensively. For other channels, you might:
- **Google Ads:** Add a "Search Intent" lens (keyword intent signals, match type analysis)
- **Meta/Instagram:** Add a "Creative Fatigue" lens (frequency caps, creative rotation)
- **Content syndication:** Replace Channel Strategy with a "Lead Quality" lens (MQL-to-SQL conversion rates)
- **Remove Temporal Trends** if you only have one period of data

### Adjusting Benchmarks
The benchmarks in `claude-project-instruction.md` and `benchmarks/b2b-enterprise.md` are calibrated for B2B enterprise infrastructure/software. Adjust for your vertical:
- **SMB SaaS:** CPL benchmarks shift down (shorter sales cycles, lower deal values tolerate lower CPL)
- **Healthcare/Pharma:** CPL benchmarks shift up (longer cycles, compliance friction)
- **Financial Services:** Engagement benchmarks shift down (FSI buyers are historically low-engagement on social platforms)

### Adding Confounds
Every company has unique confounds. Add yours to the confound declaration section. The more specific, the better — "our CTO keynoted at Company Y's conference last quarter, discount Company Y engagement" is more useful than "leadership has industry connections."

---

## File Structure

```
linkedin-ad-analysis/
├── README.md                          ← You are here (methodology + quick start)
├── claude-project-instruction.md      ← THE file — drop into Claude Projects
├── benchmarks/
│   └── b2b-enterprise.md             ← Detailed benchmark reference with sources
└── LICENSE                            ← MIT
```

---

## Contributing

This framework improves with field testing. If you run it on your campaigns and find:
- A lens that consistently misses something important
- Benchmark ranges that are off for your vertical
- A confound pattern that should be in the default checklist
- A new lens that should be standard

Open an issue or PR. The goal is a community-calibrated analytical standard, not a static document.

---

## Related

- [Claude Code Patterns](https://github.com/AaronRoeF/claude-code-patterns) — 158 field-tested techniques for building sophisticated Claude workflows
- [Claude Projects](https://claude.ai) — the simplest way to run this playbook (Pro or Team plan)
- [Claude Code](https://claude.ai/claude-code) — CLI agent for multi-agent orchestration

---

## License

MIT — use it, fork it, adapt it, commercialize it. Attribution appreciated but not required.
