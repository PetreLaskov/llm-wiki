# LLM-Maintained Knowledge Wiki: Technical Design Document

## Purpose

This document specifies an LLM-maintained knowledge wiki system. A coding agent (Claude Code) reads this document and implements: a vault directory structure, a CLAUDE.md bootstrap, a schema.md specification, and initial system files. The implemented system then operates autonomously — the LLM ingests sources, maintains wiki pages, answers queries, and performs health checks with minimal human involvement.

The human steers direction, taste, and priorities. The LLM does all knowledge compilation, cross-referencing, filing, and maintenance.

## How to use this document

A coding agent should:
1. Read this document in full
2. Create the directory structure (§2)
3. Generate CLAUDE.md from the template (§10.1)
4. Generate schema.md containing the operative specification (§10.2)
5. Create initial system files (index.md, log.md, calibration.md)
6. The system is then ready to accept sources and operate

---

## 1. Core Model

### 1.1 The Compilation Metaphor

This is a **compiler for knowledge**. Raw sources are source code. The wiki is compiled output. The schema is the compiler specification.

Like a compiler: new sources trigger targeted incremental updates, not full rebuilds. Knowledge is compiled once and maintained — not re-derived on every query.

### 1.2 Three Layers

| Layer | Owner | Mutability | Purpose |
|-------|-------|------------|---------|
| **Raw sources** | Human | Immutable (LLM reads, never modifies) | Source of truth — articles, transcripts, papers, data |
| **Wiki** | LLM | LLM-maintained | Compiled knowledge — theses, concepts, entities, synthesis |
| **Schema** | Human + LLM co-evolve | Versioned | Compiler specification — conventions, workflows, standards |

### 1.3 Design Principles

1. **Autonomous operation.** The system runs without babysitting. Human involvement limited to: adding sources, asking questions, updating calibration, and occasional taste feedback during lint review.
2. **Progressive disclosure.** Every layer compresses the next. The agent reads the minimum tokens necessary to navigate to relevant knowledge.
3. **Context engineering.** Each subagent gets clean, isolated, focused context. No agent sees more than it needs. Context is task-shaped, not source-shaped.
4. **Compounding.** Every operation — ingest, query, lint — adds value to the wiki. Queries that produce useful answers get filed back. The wiki gets richer over time.
5. **Compression quality as cardinal rule.** Title, thesis, and summary fields at every level must be eval-grade, information-theoretically dense, high-signal compression. This is the single highest-leverage quality criterion. If compression is vague, navigation fails, context bloats, and quality degrades system-wide.

---

## 2. File Structure

```
vault/                              # Obsidian vault = project root
├── _raw/                           # Immutable source documents
│   ├── articles/
│   ├── transcripts/
│   ├── papers/
│   ├── books/
│   └── assets/                     # Downloaded images, PDFs
├── _system/                        # System infrastructure
│   ├── schema.md                   # Full system specification
│   ├── calibration.md              # User priorities and quality criteria
│   ├── index.md                    # Master wiki index
│   ├── indexes/                    # Domain sub-indexes
│   │   ├── agentic-engineering.md
│   │   └── [domain-name].md
│   └── log.md                      # Chronological activity record
├── _archive/                       # Superseded/deprecated pages
├── theses/                         # Thesis pages (claims with evidence)
├── concepts/                       # Concept pages (defined ideas, techniques)
├── entities/                       # Entity pages (people, orgs, tools)
├── sources/                        # Source provenance pages
├── synthesis/                      # Higher-order integration pages
└── CLAUDE.md                       # Bootstrap for coding agents
```

**Conventions:**
- Underscore-prefixed directories (`_raw/`, `_system/`, `_archive/`) are system infrastructure, sorted to top in file explorers
- Wiki content directories (`theses/`, `concepts/`, `entities/`, `sources/`, `synthesis/`) are first-class knowledge pages
- All files are Obsidian-flavored markdown with YAML frontmatter
- Wikilinks use `[[page-name]]` without folder prefix (Obsidian resolves across directories)
- Images stored in `_raw/assets/`, referenced as `![[filename.png]]`

### 2.1 Naming Conventions

| Page Type | Convention | Example |
|-----------|-----------|---------|
| Thesis | claim-as-kebab-case | `tight-feedback-loops-beat-architectural-elegance.md` |
| Concept | noun-phrase-kebab-case | `retrieval-augmented-generation.md` |
| Entity | name-kebab-case | `john-carmack.md` |
| Source | author-title-date | `carmack-dwarkesh-interview-2026-03.md` |
| Synthesis | descriptive-kebab-case | `the-emerging-agent-architecture-stack.md` |

Thesis filenames ARE claims. `ls theses/` reads as a table of contents of everything the wiki argues. The filename is the first byte of progressive disclosure — before the file is opened.

---

## 3. Page Specification

### 3.1 Page Types

**Thesis** — A declarative claim with supporting evidence. The atomic unit of argued knowledge. A thesis page exists to make ONE claim and support it. Multiple sources can contribute evidence to the same thesis.

**Concept** — A defined idea, technique, or pattern. Definitional, not argumentative. The page explains what the concept IS, its essential properties, and where it applies.

**Entity** — A person, organization, tool, or other named thing relevant to the wiki's concerns. The page explains why this entity matters and what they've contributed.

**Source** — A lightweight provenance record for a raw source document. Links to the thesis/concept/entity pages that the source contributed to. The knowledge lives in those pages, not here — the source page tracks where information came from.

**Synthesis** — Higher-order integration across multiple theses and concepts. Emerges when connections between existing pages reveal something that no individual page contains. The crown jewel of the wiki.

### 3.2 Unit Philosophy

Pages are **thesis-based and concept-based, not source-based**. When a podcast transcript is ingested, the output is NOT "Podcast Episode 47 Summary." The output is individual thesis and concept pages: "Tight Feedback Loops Beat Architectural Elegance" (thesis), "Iterative Refinement" (concept). The source gets a provenance page that links to its extractions.

This is how compounding works — a thesis page drawing evidence from 8 sources is far more valuable than 8 source summaries.

**Exception**: When a source is so unique and self-contained that decomposition loses value (a deeply original essay, a manifesto), it may get a dedicated page that transcends the type taxonomy. The schema permits this as exception, not default. The orchestrator makes this call.

**Granularity rule**: A concept/thesis gets its own page when (a) it has or could have inbound links from 3+ other pages, OR (b) there's enough to say that it would exceed ~300 words. Otherwise, it's a section within a broader page.

### 3.3 Frontmatter Schema

#### Shared Fields (all page types)

```yaml
---
title: ""                    # Human-readable title
type: thesis                 # thesis | concept | entity | source | synthesis
thesis: ""                   # REQUIRED — the bone. Declarative claim (see §4)
status: developing           # Type-dependent (see below)
importance: 7                # 1-10 — how central to the wiki's concerns
confidence: 6                # 1-10 — how well-supported / reliable
domain: [agentic-engineering] # List — enables cross-domain routing
created: 2026-04-06
modified: 2026-04-06
summary: >                   # Compressed page content (see §4)
  2-4 sentences. Thesis + key evidence sketch.
tags: []                     # Secondary index, free-form
aliases: []                  # Alternative names for wikilink resolution
---
```

#### Thesis-Specific Fields

```yaml
evidence: theoretical         # tested | theoretical | mixed
time_horizon: 1Y              # 10Y | 5Y | 1Y | Now
review: quarterly             # monthly | quarterly | yearly
sources: 3                    # Count of raw sources contributing evidence
```

**Status values for thesis**: `seed | developing | mature | contested`
- **seed** — extracted from 1 source, minimal synthesis. Claim exists but undeveloped.
- **developing** — multiple sources, synthesis in progress. Claims taking shape.
- **mature** — well-supported, stable. The page has converged.
- **contested** — sources conflict. The page explicitly holds the tension.

#### Concept-Specific Fields

```yaml
sources: 2                    # Count of raw sources informing this concept
```

**Status values for concept**: `seed | developing | mature`

**Thesis field for concepts**: Definitional claim — "what this concept IS and why it matters." Not a topic label.

#### Entity-Specific Fields

```yaml
entity_type: person           # person | organization | tool | other
sources: 4                    # Count of raw sources mentioning this entity
```

**Status values for entity**: `stub | developing | mature`

**Thesis field for entities**: "Why this entity matters to the wiki" — not a biography, but a relevance claim.

#### Source-Specific Fields

```yaml
source: "Dwarkesh Patel – YouTube – 2026-03-15"  # Author – Work – Location/URL
author: [John Carmack, Dwarkesh Patel]
extractions: 4                # Count of thesis/concept pages this source fed into
```

**Status values for source**: `queued | partial | processed`

**Thesis field for sources**: "The key takeaway — what matters most from this source."

#### Synthesis-Specific Fields

```yaml
evidence: mixed               # tested | theoretical | mixed
time_horizon: 5Y              # 10Y | 5Y | 1Y | Now
review: quarterly             # monthly | quarterly | yearly
sources: 7                    # Count of raw sources informing this synthesis
```

**Status values for synthesis**: `draft | developing | mature`

**Thesis field for synthesis**: The integrative claim — what emerges from connecting the component theses.

### 3.4 Body Structure

#### Thesis Page

```markdown
[Opening paragraph: the thesis stated with context for why it matters]

## Evidence

[Key evidence supporting the thesis, with source citations as wikilinks]

## Mechanism

[How/why the thesis works — the causal model, not just correlation]

## Qualifications

[Where the thesis breaks down, edge cases, counter-evidence. 
Omit if none known — don't manufacture hedging.]

## Related

- [[page-name]] — one-line description of the connection
```

#### Concept Page

```markdown
[Definition: what this concept IS, precisely. Not a topic overview — a definition.]

## Key Properties

[What makes this concept distinct. Essential characteristics, not exhaustive list.]

## Applications

[Where and how this concept manifests or is used]

## Related

- [[page-name]] — connection description
```

#### Entity Page

```markdown
[Who/what this entity is and why they matter to the wiki's concerns]

## Key Contributions

[What this entity has produced, argued, or built that's relevant]

## Related

- [[page-name]] — connection description
```

#### Source Page

```markdown
[Source metadata, context, and quality assessment]

## Key Extractions

- [[thesis-or-concept-page]] — what was extracted and contributed
- [[thesis-or-concept-page]] — what was extracted and contributed

## Notes

[Optional: observations that didn't fit into extractions but may be relevant later]
```

#### Synthesis Page

```markdown
[The integrative argument — what emerges from connecting multiple theses/concepts]

## Components

[The individual claims/concepts being synthesized, with wikilinks]

## Integration

[How they connect. What the combined picture reveals that no component contains alone.]

## Implications

[What follows from this synthesis — predictions, recommendations, open questions]

## Related

- [[page-name]] — connection description
```

---

## 4. Compression Quality Standard (Cardinal Rule)

The progressive disclosure architecture only works if each level is high-signal compression of the level below. If any level is vague, the agent must read deeper to compensate, collapsing the navigation funnel and bloating context.

### 4.1 The Disclosure Stack

Each level roughly doubles the token budget and adds a layer of evidence/nuance:

```
Filename        (~5-12 words)     The claim, maximally compressed
    ↓
Thesis field    (~15-40 words)    The claim, precise and falsifiable
    ↓
Summary field   (~40-100 words)   The claim + key evidence sketch
    ↓
Page body       (~200-2000 words) Full argument, evidence, mechanism, qualifications
```

### 4.2 Quality Criteria

**Title / Filename**

Must be maximum-entropy compression of the page into ~10 tokens. For theses, the title IS the claim. An agent reading only filenames should grasp what the wiki argues.

| FAIL | PASS |
|------|------|
| "Thoughts on context windows" | "Context engineering matters more than window size" |
| "Notes from Carmack interview" | "Tight feedback loops beat architectural elegance" |
| "RAG overview" | "Retrieval-augmented generation" |

**Thesis Field**

The bone. A single declarative sentence. Must be falsifiable or contestable. If you cannot write a sharp thesis, the page does not know what it is about.

| FAIL | PASS |
|------|------|
| "This page discusses various approaches to context engineering" | "The quality of context construction is the primary differentiator in agent performance, outweighing raw context window size" |
| "An overview of John Carmack's engineering philosophy" | "Carmack exemplifies the tight-feedback-loop school: iterate fast on working systems rather than architect upfront" |
| "RAG is a useful technique for LLMs" | "RAG trades inference-time compute for knowledge currency, augmenting generation with retrieved context to reduce hallucination" |

**Summary Field**

The thesis PLUS the key evidence/reasoning. 2-4 sentences. A reader of the summary should understand WHY the thesis is believed, not just WHAT it claims.

| FAIL | PASS |
|------|------|
| "This page covers context engineering, including various techniques and their effectiveness." | "Three independent benchmarks show context engineering yielding 2-5x performance gains over equivalent window size increases. The mechanism: structured context reduces the model's search space, concentrating compute on reasoning over retrieval. Key techniques: progressive disclosure, domain-specific schemas, claim-density optimization." |

### 4.3 Evaluation Criteria

The lint agent evaluates compression quality using these criteria:

1. **Information density**: What fraction of tokens carry novel, decision-relevant information? Filler words, hedging, and topic-labeling reduce density.
2. **Specificity**: Could this title/thesis/summary describe a different page? If yes, it is too generic. Each field must uniquely identify its page.
3. **Falsifiability**: Does the thesis make a claim that could be wrong? "X is important" is not falsifiable. "X outperforms Y because Z" is.
4. **Compression ratio**: Does the summary convey the page's core argument in <10% of the body's tokens? If the summary is just a shortened version of the intro paragraph, it is not compressing — it is truncating.

### 4.4 Agent Instructions

The extractor and writer agents must treat this standard as a hard constraint, not a suggestion. Every title, thesis, and summary field is evaluated against §4.2 before a page is written. If the agent cannot produce a thesis that passes, the page's claim is not yet clear enough — the agent should flag this rather than write a vague page.

---

## 5. Linking Framework

### 5.1 Purpose

In this system, wikilinks are **traversal edges for agent navigation**. A link from page A to page B means: "reading B materially changes your understanding of A." Links are navigation infrastructure, not bibliographic decoration.

### 5.2 Two Tiers

**Inline wikilinks** — embedded in body text. Strong connections. The page is actively reasoning about or with the linked content. The agent follows these first.

**Related section** — structured list at page bottom. Weak but navigable connections. Contextually relevant, not directly used in the argument. The agent follows these when broader context is needed.

This gives the agent a built-in priority signal:
- Inline links = hot paths (follow first)
- Related links = warm paths (follow when exploring)
- Index/search = cold paths (fallback when links don't cover it)

### 5.3 Warranting Criteria for Inline Links

A wikilink in body text is warranted when ONE of these holds:

1. **Evidential**: B provides evidence for or against a claim in A
2. **Definitional**: A uses a concept that B defines substantively (not passing mention)
3. **Generative**: reading B after A produces insight that neither contains alone — the connection IS knowledge
4. **Conflicting**: B contradicts or qualifies something A asserts

### 5.4 Anti-Patterns

A link is NOT warranted when:
- **Incidental mention**: A mentions B's topic in passing but doesn't engage with it
- **Taxonomic**: The connection is categorical but not informational (every page linking to "Artificial Intelligence")
- **Redundant path**: A and B are already connected through a shared synthesis page, and the direct link adds no navigational value

### 5.5 Lint Thresholds

| Signal | Threshold | Interpretation |
|--------|-----------|----------------|
| Outbound inline links | <2 | Potential underfitting — isolated node, likely missing connections |
| Outbound inline links | >12 | Potential overfitting — probably linking incidental mentions |
| Inbound links (any tier) | 0 | Orphan — unreachable knowledge, needs integration |
| Inbound links (any tier) | >25 | Hub overload — consider decomposing into sub-concepts |

Thresholds are guidelines, not rigid rules. A mature synthesis page may legitimately have 15 outbound links. A niche entity may have 1. The lint agent flags for review; the orchestrator or human decides.

---

## 6. Index Architecture

### 6.1 Design Principle

The index layer is **organized by domain**. Each domain sub-index is a compressed higher-level abstraction of that domain's knowledge — not a different sort order on a flat list, but a genuine semantic compression. The agent navigates by domain first, then by relevance within the domain.

### 6.2 Master Index

`_system/index.md` — the entry point for all navigation.

**Structure:**

```markdown
# Wiki Index

## State

- [N] pages: [n] theses, [n] concepts, [n] entities, [n] sources, [n] syntheses
- [n] contested claims | [n] seeds | [n] known gaps
- Last ingest: [date] | Sources this month: [n]

## Domains

| Domain | Pages | Thesis |
|--------|-------|--------|
| [[agentic-engineering]] | 82 | [Compressed thesis of the domain — what this body of knowledge argues] |
| [[cognitive-prosthetics]] | 44 | [Domain-level thesis] |
| [[distributed-systems]] | 29 | [Domain-level thesis] |
```

**Key design choice**: Each domain entry in the master index has its own **thesis** — a compressed claim about what the wiki knows in that domain. This is not a topic description ("pages about agentic engineering") but a substantive claim ("Agent architectures are converging on orchestrator-specialist patterns, with context engineering as the primary differentiator"). The agent reads the master index and knows not just WHAT domains exist but WHAT the wiki argues in each domain.

**Token budget**: The master index should stay under ~1K tokens. At scale, this means each domain entry is 1-2 lines. The compression must be aggressive.

### 6.3 Domain Sub-Indexes

`_system/indexes/[domain-name].md` — compressed view of all pages in a domain.

**Structure:**

```markdown
# [Domain Name]

[Domain thesis — 2-3 sentences summarizing the wiki's current understanding of this domain.
This is the highest level of synthesis for the domain, updated as pages are added/revised.]

[n] pages | [n]% of wiki

## Theses

| Page | Thesis | Imp | Conf | Status |
|------|--------|-----|------|--------|
| [[page-name]] | [thesis field from frontmatter] | 9 | 7 | mature |
| [[page-name]] | [thesis field] | 8 | 6 | developing |

## Concepts

| Page | Thesis | Imp | Status |
|------|--------|-----|--------|
| [[page-name]] | [thesis field] | 7 | mature |

## Entities

| Page | Thesis | Imp |
|------|--------|-----|
| [[page-name]] | [thesis field] | 6 |

## Key Sources

| Page | Thesis | Imp |
|------|--------|-----|
| [[page-name]] | [thesis field] | 8 |

## Syntheses

| Page | Thesis | Imp | Status |
|------|--------|-----|--------|
| [[page-name]] | [thesis field] | 9 | developing |
```

**Key design choices:**
- The domain index opens with a **domain thesis** — a synthesized claim about the domain's collective knowledge. This is the most compressed representation of everything the wiki knows about this domain. Updated on every ingest that touches the domain.
- Tables are sorted by importance (descending) within each type.
- The thesis field in each row does the heavy lifting — the agent can scan the domain index and understand every claim without opening a single page.
- Sources listed are "Key Sources" — not every source, only those with high importance or many extractions. Full source list can be found via frontmatter queries.

**Cross-domain pages**: A page with `domain: [agentic-engineering, distributed-systems]` appears in both domain indexes. This is by design — cross-domain pages are often the most valuable.

**Domain management**: Domains emerge from content. When a source introduces a domain not covered by existing indexes, the orchestrator creates a new domain sub-index. Domains can be split when they grow past ~100 pages. New domains should be noted in the log.

### 6.4 Navigation Funnel

```
Master Index       (~500-1K tokens)    "Which domain(s)?"
    ↓
Domain Index       (~1-3K tokens)      "Which pages? What do they claim?"
    ↓
Page Frontmatter   (~200 tokens/page)  "Full metadata, summary"
    ↓
Page Body          (~500-2K tokens)    "Full argument, evidence, links"
```

The agent reads the minimum necessary at each level. For a query about context engineering:
1. Master index → identifies "agentic-engineering" domain (500 tokens)
2. Domain index → scans theses, finds 3-5 candidates by thesis field (2K tokens)
3. Frontmatter of candidates → confirms relevance via summary (600 tokens)
4. Full body of 2-3 pages → reads arguments (3K tokens)

Total: ~6K tokens of highly targeted context. Compare to reading all 82 pages in the domain: ~100K+ tokens.

### 6.5 Index Maintenance

Indexes are cheap to rebuild from frontmatter. Two maintenance modes:

- **Incremental**: After each ingest, update affected domain indexes and master index. This is the default.
- **Full rebuild**: Regenerate all indexes from scratch by reading all frontmatter. Used as a lint operation to ensure consistency. No complex incremental logic needed.

---

## 7. Agent Architecture

### 7.1 Overview

```
ORCHESTRATOR (main Claude Code session)
│
│  Context: CLAUDE.md → schema.md → calibration.md → index.md → log.md (tail)
│  Role: coordination, routing decisions, index/log maintenance, human interface
│
├── EXTRACTOR (subagent, isolated context)
│     Context: raw source + schema extraction guidelines + calibration
│     Output: structured extraction
│     Does NOT see: wiki content, indexes
│
├── WRITER (subagent, parallelizable, isolated context)
│     Context: target page + extraction slice + 2-3 nearby pages + schema style guide
│     Output: updated/new page content
│     Does NOT see: full index, raw source, unrelated pages
│
├── SEARCHER (subagent, isolated context)
│     Context: query + master index + domain index(es)
│     Output: ranked page list with relevance rationale
│
└── SYNTHESIZER (subagent, isolated context)
      Context: query + retrieved pages (full content) + schema style guide
      Output: answer, optionally flagged for wiki filing
```

### 7.2 Orchestrator

The main Claude Code session. Reads the schema and coordinates all operations.

**Context budget**: CLAUDE.md (~200 tokens) + schema.md (~3-5K tokens) + calibration.md (~500 tokens) + index.md (~1K tokens) + log.md tail (~500 tokens) = ~5-7K tokens of system context, leaving ample room for routing decisions and coordination.

**Responsibilities:**
- Receive human instructions (ingest, query, lint)
- Dispatch to specialized subagents with engineered context
- Routing: after extraction, decide which pages to update/create (see §8.1 step 5-6)
- Index maintenance: update master + domain indexes after page changes
- Log maintenance: append entries after every operation
- Git: commit after every completed operation
- Quality gate: verify subagent outputs meet compression standard before accepting

**The orchestrator does routing directly** (not delegated to a subagent) because routing requires global awareness (index + log) and is where human override is most likely needed. If a routing decision is ambiguous (e.g., "is this a new thesis or an update to an existing one?"), the orchestrator can ask the human.

### 7.3 Extractor Agent

Reads a raw source and produces a structured extraction.

**Context (isolated):**
- The raw source file
- Schema §3 (page types), §4 (compression standard) — extraction guidelines only
- Calibration file (current priorities, quality criteria)

**Does NOT see:** Wiki content, indexes, log, other pages. The extractor works from the source alone. This is by design — it prevents the extractor from being biased by existing wiki content.

**Output format:**

```markdown
## Source Metadata
- Title: [source title]
- Author: [author(s)]
- Date: [publication date]
- Type: article | transcript | paper | book-chapter | other
- Quality: [1-10, source reliability assessment]

## Extracted Claims

### 1. [Claim as declarative sentence — thesis-grade compression]
- Evidence: [what in the source supports this]
- Confidence: [1-10]
- Domain: [domain(s)]
- Suggested type: thesis | concept-update | new-concept
- Notes: [any qualifications, context]

### 2. [Claim as declarative sentence]
...

## Entities Mentioned
- [Entity name] — [role in source, relevance to wiki concerns]

## Potential Connections
- Claim #1 may relate to [topic X] because [reason]
- Claim #3 appears to contradict [common assumption Y]

## Source Assessment
[2-3 sentences: overall value, what's novel, what's redundant with likely existing knowledge]
```

**Quality standard:** Extracted claims must pass the compression standard (§4). Each claim is a candidate thesis — it must be declarative, specific, and falsifiable. The calibration file shapes emphasis: high-priority domains get thorough extraction, low-priority domains get only exceptional claims.

### 7.4 Writer Agent

Updates or creates individual wiki pages.

**Context (isolated, per page):**
- Target page content (if updating an existing page; empty if creating)
- Relevant slice of the extraction (only the claims/info being routed to THIS page)
- 2-3 nearby pages for cross-reference consistency (pages that the target links to or should link to)
- Schema §3 (page specification), §4 (compression standard), §5 (linking rules)
- Calibration style preferences

**Does NOT see:** Full index, raw source, other pages being updated in this batch, log.

**Output:** Complete page content — frontmatter + body. Must comply fully with the frontmatter schema and compression standard.

**Critical constraints:**
- Every update must re-evaluate the thesis and summary fields. If new evidence shifts the claim, thesis must update. Summary must reflect the current page state, not original + addendum.
- New wikilinks must meet the warranting criteria (§5.3). No incidental linking.
- Frontmatter fields (importance, confidence, status, sources count) must be updated to reflect current state.
- If the page is being updated, the writer preserves existing structure and integrates new information — not appending a "New from Source X" section, but weaving it into the existing argument.

**Parallel dispatch:** When ingest touches N pages and M of them are independent (don't cross-reference each other), those M can be dispatched to separate writer agents in parallel. The orchestrator identifies dependencies and sequences dependent updates.

### 7.5 Searcher Agent

Finds relevant pages for a query.

**Context (isolated):**
- The query
- Master index
- Relevant domain index(es) — orchestrator determines which domains based on query

**Output:** Ranked list of page names with relevance rationale. The orchestrator then reads frontmatter/body of top candidates.

### 7.6 Synthesizer Agent

Produces answers from wiki content.

**Context (isolated):**
- The query
- Full content of retrieved pages (selected by orchestrator based on searcher output + frontmatter review)
- Schema style guide

**Output:** Markdown answer with wikilink citations to source pages. Optionally flagged: "This answer is worth filing as a new wiki page" with a suggested title, type, and thesis.

---

## 8. Workflows

### 8.1 Ingest

Triggered when the human adds a source to `_raw/` and instructs the system to process it.

```
Step 1: ORCHESTRATOR reads schema.md + calibration.md + index.md + log.md (tail)
Step 2: ORCHESTRATOR dispatches EXTRACTOR
        → Extractor context: raw source + schema extraction rules + calibration
Step 3: EXTRACTOR returns structured extraction
Step 4: ORCHESTRATOR reads relevant domain index(es) based on extraction domains
Step 5: ORCHESTRATOR produces routing plan:
        - Which existing pages to update (matched by domain index scan + thesis comparison)
        - Which new pages to create (novel claims not covered by existing pages)
        - Source page to create
Step 6: [OPTIONAL] If routing is ambiguous, ORCHESTRATOR presents plan to human
Step 7: ORCHESTRATOR dispatches WRITER agents
        - One writer per page (update or create)
        - Independent pages dispatched in parallel
        - Dependent pages (cross-referencing each other) dispatched sequentially
        → Each writer context: target page + extraction slice + nearby pages + schema + calibration style
Step 8: WRITERS return completed pages
Step 9: ORCHESTRATOR writes pages to disk
Step 10: ORCHESTRATOR updates indexes
         - Affected domain sub-indexes (add/update entries, refresh domain thesis if warranted)
         - Master index (update counts, refresh domain thesis if warranted)
Step 11: ORCHESTRATOR appends to log
Step 12: ORCHESTRATOR commits via git
         Commit message: "[ingest] Source title — N pages created, M updated"
```

**Routing decision (Step 5) in detail:**

The orchestrator compares each extracted claim against the relevant domain index. For each claim:
1. Scan domain index thesis fields for semantic overlap
2. If a match is found: route as an update to the existing page (writer gets the existing page + new evidence)
3. If no match: route as a new page creation (writer gets the extraction slice + page type template)
4. If uncertain: flag for human decision or use best judgment and note in log

This is the highest-judgment step in the system. The domain index thesis fields make it tractable — the orchestrator compares claim against claim, not claim against full page bodies.

### 8.2 Query

Triggered when the human asks a question.

```
Step 1: ORCHESTRATOR reads index.md, identifies relevant domain(s) from query
Step 2: ORCHESTRATOR reads relevant domain index(es)
Step 3: ORCHESTRATOR dispatches SEARCHER
        → Searcher context: query + master index + domain index(es)
Step 4: SEARCHER returns ranked page list
Step 5: ORCHESTRATOR reads frontmatter of top candidates (progressive disclosure)
Step 6: ORCHESTRATOR reads full body of most relevant pages
Step 7: ORCHESTRATOR dispatches SYNTHESIZER
        → Synthesizer context: query + full pages + schema style guide
Step 8: SYNTHESIZER returns answer
Step 9: ORCHESTRATOR presents answer to human
Step 10: [OPTIONAL] If answer is high-value, file as new wiki page
         - Create page in appropriate type directory
         - Update indexes
         - Append to log
         - Commit
```

**Filing answers back (Step 10):** This is how queries compound in the wiki. A comparison the human asked for, an analysis, a connection discovered during Q&A — these are valuable and should not disappear into chat history. The synthesizer flags when an answer is filing-worthy. The orchestrator can also decide independently or ask the human.

### 8.3 Lint

Triggered periodically by the human, or proactively suggested by the orchestrator after significant ingest activity.

```
Step 1: ORCHESTRATOR reads all indexes + calibration
Step 2: ORCHESTRATOR performs health checks:

  STRUCTURAL CHECKS:
  a. Orphans — pages with 0 inbound links (from any page)
  b. Link health — pages below/above linking thresholds (§5.5)
  c. Index consistency — indexes match actual page frontmatter
  d. Missing pages — concepts/entities mentioned in wikilinks but no page exists

  QUALITY CHECKS:
  e. Compression quality — thesis/summary fields that fail §4.3 criteria
  f. Stale seeds — pages in seed status for >3 ingests since creation
  g. Stale pages — pages not updated despite newer sources in their domain
  h. Contradictions — contested pages with no resolution attempt

  COVERAGE CHECKS:
  i. Domain gaps — areas flagged in calibration as high-priority but underrepresented
  j. Source suggestions — based on gaps, suggest what to read/find next

Step 3: ORCHESTRATOR produces lint report:
  - Issues ranked by severity
  - Specific pages named
  - Suggested fixes for auto-fixable issues (index inconsistencies, missing frontmatter)

Step 4: ORCHESTRATOR auto-fixes simple issues (index rebuilds, frontmatter completion)
Step 5: ORCHESTRATOR presents remaining issues to human for prioritization
Step 6: ORCHESTRATOR commits fixes
         Commit message: "[lint] Health check — N issues found, M auto-fixed"
```

**Lint as wiki growth driver:** The lint agent doesn't just find problems — it finds opportunities. Gap detection (step 2i) and source suggestions (step 2j) turn maintenance into a growth loop. The wiki tells you what it's missing.

---

## 9. Calibration

### 9.1 Calibration File

`_system/calibration.md` — the human's steering mechanism. Updated infrequently (every few weeks, or when interests shift).

**Template:**

```markdown
# Calibration

## Current Focus (high priority — emphasize during extraction, develop theses fully)

- [Domain/topic]: [what specifically about it matters]
- [Domain/topic]: [what specifically]

## Active Interest (standard processing — extract claims, create pages normally)

- [Domain/topic]
- [Domain/topic]

## Low Priority (extract only if exceptional — a genuinely novel argument or evidence)

- [Domain/topic]
- [Domain/topic]

## Quality Criteria

- [What constitutes signal vs. noise for this wiki]
- [Preferred type of claim: mechanisms over narratives, contrarian over consensus, etc.]
- [Depth preference: when to go deep vs. skim]

## Style

- [Prose style for wiki pages: dense, compressed, etc.]
- [Any specific conventions]
```

### 9.2 How Agents Consume Calibration

- **Extractor**: Reads calibration to determine extraction depth per domain. High-priority domains get thorough extraction (every substantive claim). Low-priority domains get only exceptional claims. Quality criteria shape what counts as a "claim worth extracting."
- **Writer**: Reads calibration style section to match prose voice and depth.
- **Orchestrator**: Reads calibration during routing to weight page-creation decisions. A novel claim in a high-priority domain is more likely to warrant a new page than a novel claim in a low-priority domain.
- **Lint**: Reads calibration for gap detection — if high-priority domains have few pages, that's a coverage issue to flag.

### 9.3 Calibration Drift

The calibration file is the human's responsibility to maintain. The system can SUGGEST updates: if many recent ingests cluster in a domain not marked as current focus, the lint agent flags this. "Your recent ingests suggest [domain X] is a current focus, but calibration.md lists it as low priority. Update?"

---

## 10. Bootstrap Templates

### 10.1 CLAUDE.md

Place at vault root. This is what the coding agent reads first.

```markdown
# Knowledge Wiki

LLM-maintained knowledge wiki. Full specification: `_system/schema.md`.

## Operations

- **Ingest**: `_system/schema.md` §8.1 — Add a source to `_raw/`, then follow ingest workflow
- **Query**: `_system/schema.md` §8.2 — Ask a question, get answer synthesized from wiki
- **Lint**: `_system/schema.md` §8.3 — Health check the wiki

## Key Files

| File | Purpose |
|------|---------|
| `_system/schema.md` | Full system specification — READ FIRST |
| `_system/calibration.md` | Current user priorities and quality criteria |
| `_system/index.md` | Master wiki index — entry point for all navigation |
| `_system/indexes/` | Domain sub-indexes — compressed domain knowledge maps |
| `_system/log.md` | Chronological activity record |

## Hard Rules

1. **Never modify** files in `_raw/` — sources are immutable
2. **Every wiki page** requires complete frontmatter per schema §3.3
3. **Title, thesis, summary** must meet compression quality standard (schema §4) — this is non-negotiable
4. **Wikilinks** must meet warranting criteria (schema §5.3) — no incidental linking
5. **Update indexes** after every page creation or modification
6. **Append to log** after every operation
7. **Commit via git** after every completed operation

## Context Engineering

Use subagents with isolated context for extraction, writing, searching, and synthesis.
Each subagent gets only what it needs — see schema §7 for context specifications.
Dispatch independent writes in parallel.

## Obsidian Integration

This vault is an Obsidian vault. Use wikilinks (`[[page-name]]`) without folder prefixes.
Obsidian CLI skills are available for vault operations.
Frontmatter uses YAML between `---` markers.
```

### 10.2 schema.md

`_system/schema.md` contains the full operative specification. It is a self-contained document — an agent reading CLAUDE.md + schema.md can operate the entire system.

**The schema.md should contain:**
- §1-§9 of this design document, adapted from design language to operative language ("the system does X" → "you must do X")
- All templates, formats, and examples inline
- All thresholds and criteria explicit
- No ambiguity — every decision the agent might face should be covered or have an explicit "use judgment and note in log" escape hatch

The schema.md is a living document. As the wiki evolves and edge cases surface, the human and LLM co-evolve the schema. Changes to the schema should be committed with a descriptive message explaining the rationale.

### 10.3 Initial System Files

On first setup, create:

**`_system/index.md`:**
```markdown
# Wiki Index

## State

- 0 pages
- Last ingest: —

## Domains

(No domains yet. Domains will emerge from ingested sources.)
```

**`_system/log.md`:**
```markdown
# Log

## [YYYY-MM-DD] init | Wiki initialized

- System files created
- Ready to accept sources
```

**`_system/calibration.md`:**
```markdown
# Calibration

## Current Focus

(To be filled by user)

## Active Interest

(To be filled by user)

## Low Priority

(To be filled by user)

## Quality Criteria

- Sharp claims over balanced summaries
- Mechanisms over narratives

## Style

- Dense, compressed prose. No filler.
- Claim-first paragraphs.
```

---

## 11. Implementation Notes

### 11.1 Obsidian Integration

- **Wikilinks**: Use `[[page-name]]` everywhere. Obsidian resolves across folders. Do NOT use folder prefixes in wikilinks.
- **Frontmatter**: Standard YAML between `---` markers. Obsidian parses this natively.
- **Graph view**: Works across folders, respects wikilinks. The wiki's link structure is directly visible.
- **Dataview**: The rich frontmatter schema enables Dataview queries. Examples: "all theses with importance > 7 in agentic-engineering domain," "all seeds older than 30 days."
- **Obsidian CLI**: Claude Code has Obsidian CLI skills available for vault operations. Use these when available.
- **Web Clipper**: Users can clip web articles to `_raw/articles/` using Obsidian Web Clipper browser extension.
- **Attachments**: Configure Obsidian to save attachments to `_raw/assets/`. Images referenced as `![[filename.png]]`.

### 11.2 Git Integration

- The vault is a git repository
- Every completed operation (ingest, query-with-filing, lint-with-fixes) gets a commit
- Commit message format: `[operation] Brief description — N pages created, M updated`
- Commit messages provide a parseable history: `git log --oneline --grep="\[ingest\]"` shows all ingests
- Version history provides full audit trail and rollback capability
- If an ingest fails halfway, `git stash` or `git checkout .` restores clean state

### 11.3 Scale Path

| Scale | Navigation Strategy | Notes |
|-------|-------------------|-------|
| <50 pages | Master index sufficient for most queries | Domain indexes exist but may not be necessary to consult |
| 50-200 pages | Domain indexes become primary navigation | Master index for domain selection, domain indexes for page selection |
| 200-500 pages | Domain indexes essential, some may need sub-domain splits | Consider splitting domains with >80 pages |
| 500+ pages | Add search tool (qmd or similar MCP server) | Index navigation still primary, search as fallback for cross-domain queries |
| 1000+ pages | Search becomes primary, indexes serve as curated overviews | Consider sub-domain indexes, automated synthesis passes |

The architecture supports scale by design: the progressive disclosure funnel means the agent never needs to read the full wiki. At any scale, the path is: index → domain → frontmatter → body, with each level filtering and compressing.

### 11.4 Atomicity and Error Recovery

Ingest is a multi-file transaction. If it fails partway:

1. **Git is the safety net.** All changes since last commit can be reverted.
2. **The orchestrator tracks progress.** It knows which writer agents completed and which didn't.
3. **Idempotent design.** Re-running ingest on the same source should produce the same result. Existing pages get updated (not duplicated), new pages get created only if they don't exist.
4. **Log as audit trail.** If an operation fails, the log records what was attempted. The next session can check the log to understand partial state.

### 11.5 The Extractor Prompt

The extractor agent prompt is the single highest-leverage component of the system. If the extractor produces sharp, well-structured output, the writer's job is straightforward. If the extractor is vague, the writer inherits the vagueness and the entire pipeline degrades.

The extractor prompt should:
- Include the full extraction output format (§7.3)
- Include 2-3 worked examples showing high-quality extraction from different source types
- Include the compression standard (§4) as a hard constraint
- Include the calibration file to shape emphasis
- NOT include any wiki content (to prevent bias)

When implementing, invest disproportionate effort in the extractor prompt. Test it against varied sources. Iterate until extraction quality is consistently high.

---

## 12. Summary of File Responsibilities

| File | Created by | Maintained by | Read by |
|------|-----------|---------------|---------|
| `CLAUDE.md` | Implementation | Human + LLM co-evolve | Orchestrator (boot) |
| `_system/schema.md` | Implementation | Human + LLM co-evolve | Orchestrator (every session) |
| `_system/calibration.md` | Human | Human (infrequent updates) | Extractor, Writer, Orchestrator, Lint |
| `_system/index.md` | Implementation | Orchestrator | Orchestrator, Searcher |
| `_system/indexes/*.md` | Orchestrator | Orchestrator | Orchestrator, Searcher |
| `_system/log.md` | Implementation | Orchestrator (append-only) | Orchestrator |
| `_raw/**` | Human | Immutable | Extractor |
| `theses/*.md` | Writer agents | Writer agents | All agents as needed |
| `concepts/*.md` | Writer agents | Writer agents | All agents as needed |
| `entities/*.md` | Writer agents | Writer agents | All agents as needed |
| `sources/*.md` | Writer agents | Writer agents | All agents as needed |
| `synthesis/*.md` | Writer agents | Writer agents | All agents as needed |

---

## 13. Log Format

`_system/log.md` — append-only chronological record.

Each entry starts with a consistent prefix for parseability:

```markdown
## [YYYY-MM-DD] ingest | Source Title

- Source: _raw/articles/source-file.md
- Extracted: N claims, M entities
- Created: theses/new-page.md, concepts/new-concept.md
- Updated: entities/existing-entity.md (+evidence), theses/existing-thesis.md (+evidence)
- Indexes: domain-a (updated), domain-b (created)
- Notes: [any routing decisions, ambiguities, human overrides]

## [YYYY-MM-DD] query | Question summary

- Query: "Full question text"
- Pages consulted: [[page-1]], [[page-2]], [[page-3]]
- Filed as: theses/new-page-from-query.md (or "not filed")

## [YYYY-MM-DD] lint | Health check

- Issues found: N (M auto-fixed)
- Auto-fixed: rebuilt agentic-engineering index, added missing frontmatter to 2 pages
- Flagged: 3 stale seeds, 2 orphan pages, 1 compression quality issue
```

Parseable with standard tools: `grep "^## \[" _system/log.md | tail -10` returns last 10 operations.
