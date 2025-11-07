# BuyerExperience Research System

AI-powered B2B sales intelligence system that transforms company names into comprehensive prospect qualification reports.

**Built for:** [BuyerExperience](https://www.buyerexperience.io/) - Revenue recovery from closed-lost B2B deals

**[GitHub Repository](https://github.com/jmor1234/buyer_exp_research)**

**Foundation:** Built on [Agentic Research Core](https://github.com/jmor1234/agentic-research-core) - same hierarchical attention architecture and research engine, customized for B2B sales intelligence.

---

## What BuyerExperience Does

BuyerExperience recovers revenue from B2B deals marked "closed-lost" in CRM systems. Research shows that 40-60% of lost B2B deals don't go to competitors—they go nowhere. These stalled deals represent millions in recoverable revenue at 5-25× lower cost than acquiring new pipeline.

**The service:**
- Systematic research and outreach to closed-lost prospects
- Third-party research positioning (non-threatening)
- Gift card incentives driving 15-40% response rates
- 8-question survey extracting real loss reasons
- AI prioritization and routing to sales teams
- Result: 10-15% of lost deals recovered

**The challenge:** To target the right prospects, BuyerExperience needs deep intelligence on potential clients—company fit, stakeholder contacts, competitive landscape, timing signals. Manual research is time-intensive and inconsistent. Popular CRM tools don't have this level of depth and quality built in.

---

## The Research System

An AI research system that automates prospect qualification and intelligence gathering. Input a company name from an ICP-filtered list, get a professional PDF with everything needed to engage effectively.

### How It Works

**Input:**
- Company name (typically from Exa Webset ICP filtering)
- Website URL
- Brief company description

**Process:**
- 4-phase sequential research with qualification gate
- Phase 1 determines fit—stops immediately if not qualified
- Phases 2-4 conduct deep intelligence gathering if qualified
- All research documented internally via thinkTool
- Only final deliverable output to user

**Output:**
- Professional PDF with strategic intelligence
- Why they need BuyerExperience
- Whom to contact (8-15 stakeholders with contact details)
- What they care about (priorities, pain points, timing signals)
- Competitive intelligence and strategic context

---

## The 4-Phase Research Process

**Phase 1: Qualification (Gate)**
- Research company fit: size, ACV, sales team structure, competitive landscape
- Assess revenue recovery opportunity ($1M+ target)
- Decision: PROCEED or STOP
- If STOP: Output disqualification rationale and end
- If PROCEED: Continue to full intelligence gathering

**Phase 2: Stakeholder Discovery**
- Identify 8-15 stakeholders across 6 tiers (C-Suite → Individual Contributors)
- Capture: name, title, LinkedIn, email, employment verification
- Target mix: executives, revenue leaders, product/marketing, sales ops, managers, high-impact ICs

**Phase 3: Deep Intelligence**
- Research each stakeholder: recent content, quotes, priorities, pain points
- Map connections to BuyerExperience value (recovery + competitive intelligence)
- Identify timing signals and engagement approaches
- Document competitive dynamics and urgency indicators

**Phase 4: Final Deliverable**

Professional PDF with four sections:

| Section | Content |
|---------|---------|
| **Executive Summary** | Engagement urgency, revenue recovery opportunity (quantified), competitive intelligence value, strategic pressure |
| **Priority Contacts** | 8-15 stakeholders with contact info, current priorities, quotes, pain points, engagement approach |
| **Competitive Intelligence** | Market context, decision factors, competitor threat profiles |
| **Strategic Context** | Hiring patterns, job posting analysis, messaging opportunities |

All content evidence-based with inline citations. Scan-optimized for 30-second consumption.

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    USER INTERFACE                            │
│  Input: Company name → Output: Professional PDF              │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ↓
┌──────────────────────────────────────────────────────────────┐
│                  PRIMARY AGENT                               │
│          (Claude Sonnet 4.5)                                 │
│                                                              │
│  • BuyerExperience context and objectives                   │
│  • Sequential 4-phase orchestration                          │
│  • Qualification gate logic                                  │
│  • Uses thinkTool for internal documentation                 │
└───────────┬──────────────────────────────────────────────────┘
            │
            ├──→ THINK TOOL
            │    └─ Internal documentation of Phases 1-3
            │       (not visible to user)
            │
            ├──→ RESEARCH ORCHESTRATOR
            │    └─ Web-scale research for each phase
            │       ├─ Query Generation (Claude)
            │       ├─ Exa Neural + Keyword Search
            │       ├─ Signal Quality Assessment (Gemini)
            │       ├─ Content Analysis (Gemini)
            │       ├─ Consolidation (Gemini)
            │       └─ Final Synthesis (Claude)
            │
            └──→ TARGETED EXTRACTION
                 └─ Deep analysis of specific URLs
                    (LinkedIn profiles, company pages, job postings)
```

### The Exa Foundation

The entire research system depends on [Exa](https://exa.ai/)—an AI-native search engine built specifically for agent-driven research.

**Why Exa is critical:**

Traditional search APIs (Google, Bing) were designed for humans typing keywords. Exa was built from the ground up for AI agents:

- **Neural + keyword hybrid search**: Handles complex natural language queries ("B2B SaaS companies with 20+ sales reps losing deals to competitors") alongside precise keyword searches ("CRO site:linkedin.com")
- **Agent-optimized results**: Returns pre-cleaned markdown content, not HTML that needs parsing
- **High-quality sourcing**: Accesses LinkedIn profiles, company pages, job postings, news articles—exactly what's needed for prospect intelligence
- **Comprehensive coverage**: Query generation agent crafts 10-15 optimized queries per research phase, returning 50-100 results filtered to highest-quality sources

**What wouldn't be possible without Exa:**
- Stakeholder discovery across LinkedIn at scale
- Job posting analysis for timing signals
- Competitive landscape research from multiple sources
- Company financial and strategic context gathering

Traditional search APIs would require extensive HTML scraping, lower-quality results, and couldn't handle the nuanced queries needed for B2B sales intelligence. Exa enables the system to research like a human analyst but at scale.

---

## Technical Stack

**Models:**
- Claude Sonnet 4.5 (primary agent, orchestration, synthesis)
- Gemini 2.5 Flash (quality assessment, analysis, extraction)

**Infrastructure:**
- Next.js 15.5, AI SDK v5, Exa API, Vercel
- IndexedDB for persistence, AsyncLocalStorage for context
- Three-tier prompt caching (60-80% cost reduction)

---

## What Makes This Different

### vs. Manual Research

Manual prospect research is:
- Time-intensive (hours per prospect)
- Inconsistent quality across researchers
- Limited depth (surface-level LinkedIn browsing)
- No systematic competitive intelligence gathering
- Difficult to scale

This system:
- Completes in 6-12 minutes per prospect
- Consistent methodology and output quality
- Deep intelligence (8-15 stakeholders with contextual research)
- Systematic competitive landscape analysis
- Scales effortlessly

### vs. Traditional Sales Intelligence Tools

Traditional tools (ZoomInfo, Apollo, etc.) provide:
- Contact databases with basic info
- Generic enrichment data
- No contextual intelligence
- No qualification logic
- No strategic recommendations

This system provides:
- Qualification assessment before deep research
- Contextual intelligence per stakeholder (priorities, quotes, pain points)
- Competitive intelligence impossible to obtain directly
- Strategic timing signals
- Actionable engagement recommendations

---

## Current State

System actively used by BuyerExperience team for prospect qualification and intelligence gathering.

**Workflow:**
1. Identify potential prospects via Exa Webset (ICP filtering)
2. Input company name into research system
3. System conducts 4-phase research (6-12 minutes)
4. Review professional PDF with strategic intelligence
5. Use intelligence to engage qualified prospects

**Research output:**
- Company qualification with revenue opportunity assessment
- 8-15 stakeholder contacts with contextual intelligence
- Competitive landscape analysis
- Strategic timing signals
- Engagement recommendations per stakeholder

---

**Built by:** [jmor1234](https://github.com/jmor1234)
**For:** [BuyerExperience](https://www.buyerexperience.io/)
**Status:** Active internal use
