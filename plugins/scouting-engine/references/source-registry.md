# Source Registry — Scouting Engine

Canonical bookmark list. All signal sources organized by layer. Bookmark URLs for browser/connector access. Search patterns are copy-paste ready. GitHub date filters use a **dynamic** `CUTOFF_DATE` — compute it at run time, never hardcode a year.

## Contents

- [Layer 1: Regulatory Proximity (Highest Alpha)](#layer-1-regulatory-proximity-highest-alpha)
- [Layer 2: Technical Signals](#layer-2-technical-signals)
- [Layer 3: Market Signals](#layer-3-market-signals)
- [Layer 4: Competitor & Ecosystem Mapping](#layer-4-competitor--ecosystem-mapping)
- [Anti-Source List (Don't Use for Discovery)](#anti-source-list-dont-use-for-discovery)

---

## LAYER 1: REGULATORY PROXIMITY (Highest Alpha)

### EU AI Act Ecosystem

| Source | URL | What to Look For | Frequency |
|---|---|---|---|
| EU AI Office | https://digital-strategy.ec.europa.eu/en/policies/european-approach-artificial-intelligence | Sandbox announcements, implementing acts, consultations | Weekly |
| EU AI Pact | https://digital-strategy.ec.europa.eu/en/policies/ai-pact | Signatory companies — especially small ones | Monthly |
| CNIL (France) AI Sandbox | https://www.cnil.fr/en/sandbox | Participant announcements | Monthly |
| BfDI (Germany) | https://www.bfdi.bund.de/EN/Home/home_node.html | AI regulatory sandbox participants | Monthly |
| AESIA (Spain) | https://www.aesia.gob.es/ | Spanish AI sandbox, pilot projects | Monthly |
| Dutch DPA | https://www.autoriteitpersoonsgegevens.nl/en | AI sandbox, regulatory guidance | Monthly |
| CEN-CENELEC JTC 21 | https://www.cencenelec.eu/areas-of-work/cen-cenelec-topics/artificial-intelligence/ | Working group membership, standards drafts | Monthly |
| ISO/IEC JTC 1/SC 42 | https://www.iso.org/committee/6794475.html | AI standards, participating members | Quarterly |
| EU AI Act Observatory | https://artificialintelligenceact.eu/ | Implementing act updates, enforcement timelines | Weekly |

### Sector-Specific Regulators

| Source | URL | Sector | What to Look For |
|---|---|---|---|
| EBA Innovation Hub | https://www.eba.europa.eu/financial-innovation-and-fintech | Banking/Finance | Innovation hub participants, AI fintech guidance |
| ESMA Fintech | https://www.esma.europa.eu/policy-activities/fintech | Capital Markets | AI in trading/compliance sandbox |
| EIOPA | https://www.eiopa.europa.eu/browse/digitalisation-and-financial-innovation_en | Insurance | InsurTech innovation sandbox |
| EMA | https://www.ema.europa.eu/en/about-us/how-we-work/innovation-regulatory-science | Pharma/Health | Regulatory sandbox for AI in pharma |
| Findata (Finland) | https://findata.fi/en/ | Health Data | Data access partnerships |
| Health Data Hub (France) | https://www.health-data-hub.fr/ | Health Data | Project partnerships, calls |
| EHDS | https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space_en | Health Data | European Health Data Space participants |

---

## LAYER 2: TECHNICAL SIGNALS

### GitHub Search Patterns

**Governed Agentic Ops (GAO):**
```
# Copy-paste these into github.com/search
# Compute CUTOFF_DATE = today - 30 days before running. Replace CUTOFF_DATE below.

"EU AI Act" risk classification language:python created:>CUTOFF_DATE
"conformity assessment" AI language:python OR language:typescript pushed:>CUTOFF_DATE
"agent audit" OR "agent logging" OR "agent monitoring" compliance pushed:>CUTOFF_DATE
"human-in-the-loop" "agent" "guardrail" stars:>10 pushed:>CUTOFF_DATE
"AI risk" "high-risk" classification tool pushed:>CUTOFF_DATE
OpenTelemetry "AI" "agent" "traces" created:>CUTOFF_DATE
"model card" "EU" template tool pushed:>CUTOFF_DATE
"NeMo Guardrails" fork stars:>5 created:>CUTOFF_DATE
"guardrails-ai" integration pushed:>CUTOFF_DATE
"ai-act" OR "aiact" OR "eu-ai-act" pushed:>CUTOFF_DATE
```

**Vertical SoR AI (VSRAI):**
```
FHIR "AI" language:python OR language:typescript created:>CUTOFF_DATE
"Temenos" integration AI stars:>5 pushed:>CUTOFF_DATE
"Guidewire" AI integration pushed:>CUTOFF_DATE
"ACORD" insurance data AI pushed:>CUTOFF_DATE
"Epic" FHIR AI clinical pushed:>CUTOFF_DATE
"clinical decision support" open source created:>CUTOFF_DATE
"insurance claims" AI automation
"AML" "anti-money laundering" AI tool
"KYC" AI automation fintech
"underwriting" AI model
```

**Architecture Quality Signals to Check:**
```
# In any promising repo, check:
ls -la /audit /compliance /monitoring /guardrails
git log --since="30 days ago" --oneline | grep -i "compliance\|audit\|monitor\|guardrail" | wc -l
cat requirements.txt | grep -i "opentelemetry\|guardrails\|instructor\|outlines\|arize\|langsmith"
```

### Developer Tool Ecosystems to Monitor

| Tool/Framework | URL | Why It Matters |
|---|---|---|
| LangSmith | https://smith.langchain.com/ | Companies building on tracing infrastructure |
| Arize AI | https://arize.com/ | AI observability adopters |
| Guardrails AI | https://www.guardrailsai.com/ | Guardrailing infrastructure adopters |
| NeMo Guardrails | https://github.com/NVIDIA/NeMo-Guardrails | NVIDIA's guardrailing — fork/contributor signal |
| Weights & Biases | https://wandb.ai/ | Experiment tracking for regulated AI |
| MCP ecosystem | https://github.com/modelcontextprotocol | MCP connector builders |

---

## LAYER 3: MARKET SIGNALS

### EU Public Procurement

| Source | URL | How to Search |
|---|---|---|
| TED (Tenders Electronic Daily) | https://ted.europa.eu/ | Search: "artificial intelligence" + sector filter |
| OpenTender.eu | https://opentender.eu/start | Cross-reference procurement with company names |
| UK Contracts Finder | https://www.contractsfinder.service.gov.uk/ | "AI" + "compliance" OR "healthcare" OR "financial" |

**TED Search Patterns:**
```
"artificial intelligence" healthcare contract
"machine learning" "compliance" public sector
"AI system" "high-risk" procurement
"agentic" OR "autonomous system" government
"conformity assessment" AI tender
```

### Accelerator & Ecosystem Sources

| Source | URL | What to Look For |
|---|---|---|
| EU AI Startups List | https://www.eu-startups.com/directory/ | New additions in AI/compliance categories |
| EIC Accelerator | https://eic.ec.europa.eu/eic-funding-opportunities/eic-accelerator_en | Funded companies in AI — especially in regulated sectors |
| Horizon Europe CORDIS | https://cordis.europa.eu/ | EU research grants -> companies |
| Entrepreneur First | https://www.joinef.com/ | Demo day companies |
| Antler | https://www.antler.co/ | Portfolio additions in Europe |
| Seedcamp | https://seedcamp.com/portfolio/ | New investments |
| EF & Antler demo day recaps | Search: "[accelerator] demo day 2026 AI compliance" | Recent cohort companies |

### Hiring Signal Sources

| Source | Search Pattern |
|---|---|
| LinkedIn Jobs | `"AI" "compliance" "Head of" site:linkedin.com/jobs Europe` |
| LinkedIn Jobs | `"regulatory affairs" "AI startup" Europe` |
| LinkedIn People | `"joined" "Head of" AI startup Europe` (filter: past month) |
| Wellfound (AngelList) | Filter: AI + Europe + <50 employees |
| Otta | AI companies hiring in European cities |

### Industry Events (Speaker Lists = Signal)

| Event | Typical Date | Domain | URL |
|---|---|---|---|
| InsurTech Connect Europe | Q3 | Insurance | https://europe.insurtechconnect.com/ |
| HIMSS Europe | Q2 | Healthcare IT | https://www.himss.org/global-conference |
| Money20/20 Europe | Q2 | Fintech | https://europe.money2020.com/ |
| RegTech Summit (A-Team) | Q1-Q2 | Regulatory Tech | https://a-teamgroup.com/events/ |
| AI & Big Data Expo Europe | Q4 | General AI | https://www.ai-expo.net/europe/ |
| European Health Data Space conf | Various | Health Data | Search: "EHDS conference 2026" |
| LegalTech Europe | Various | Legal | Search: "legaltech conference Europe 2026" |

---

## LAYER 4: COMPETITOR & ECOSYSTEM MAPPING

### When you find ONE strong company, map its orbit:

1. **Customers:** Who are their listed customers? (Case studies, logo walls)
2. **Competitors:** Who do they compare against? (G2, Capterra, their own "vs" pages)
3. **Integration partners:** Who have they partnered with? (Marketplace listings, press releases)
4. **Investor portfolio:** What else has their lead investor backed in Europe?
5. **Team alumni:** Where did their team come from? (Previous companies = potential targets)
6. **Conference co-presenters:** Who else presented at the same industry events?

---

## ANTI-SOURCE LIST (Don't Use for Discovery)

These are CONFIRMATION sources, not discovery sources. Everyone reads them.

| Source | Why Not |
|---|---|
| "Top 50 European AI Startups" listicles | Zero alpha — every VC reads these |
| Crunchbase browse (unfiltered) | Too broad, too late — by the time it's on Crunchbase, it's not under-the-radar |
| TechCrunch front page | Signal already priced in |
| Twitter/X trending | Hype cycle, not buyer signal |
| LinkedIn "trending" posts | Engagement != traction |
| AI Summit speaker lists | These companies are selling to other AI companies, not regulated enterprise |

**Exception:** Use these to CONFIRM a company you already found via Layer 1-2 sources. If a company from a regulatory sandbox also shows up on TechCrunch, that's confirmatory. But never start here.
