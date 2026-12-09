# Design for the Agent Era — 26-Week Outline (v2 draft)

> Plan of record, 2026-12-08. The v1 site is archived at `/archive/v1` (git tag `v1-site`); the v2 site implements this plan.

## 1. Why this course exists

Agents now write most of the code. The engineer's job is to **design systems that serve the business, steer agents toward them, and reject what doesn't belong**. That takes three things this course trains:

1. **Shared vocabulary**: name a structure, a smell, or a trade-off in one word, so a back-and-forth with an agent is precise instead of vague.
2. **Taste in both directions**: catch structure that is **premature** (YAGNI, speculative generality, option sprawl) *and* structure that is **overdue** (a growing product still living in one module).
3. **Evolutionary judgment**: your products grow from usage, not from a spec. The core question isn't "what do I design up front?" but **"this feature just arrived — is now the moment to redraw a boundary?"**

A fourth goal matters as much: **confidence**. Your repos already contain functional core/imperative shell, parallel-run migrations, branch by abstraction, characterization tests, schema-versioned contracts, admission control and head-of-line-blocking fixes. Much of this course gives names to what you already do, so you can defend it, spot it in other people's code and agents' proposals, and know where it fails.

## 2. Inputs this plan is built on

**You.** Bootcamp-trained, frontend first, science-trained problem solver. You have shipped real backends (queues, streams, async, structured logging, telemetry-driven performance work). You finished *99 Bottles of OOP*, coding along through every refactor. You've only skimmed POODR. You also did Head First Java and a Coursera OOP specialization.

**Your projects, and the role each plays here:**

| Project | Role in the course | Why |
|---|---|---|
| **MediaClaw** | **Primary brownfield lab.** Labs are real roadmap work where possible | Gets the most future development. Grown by usage from RSS + dedupe + regex into TV, movies, music, podcasts, Discovery, licensing. Has every kind of abstraction, earned and overdue |
| **Thai app (new)** | **Greenfield track**: design it right from day one, as a product | Your next product: a fairly priced Duolingo-style Thai app with natural TTS. Every phase's ideas get applied before code exists, not after |
| **Codogotchi** | Case-study archive (21 phase retros) | The cost of an option surface; the derive/diff/apply rewrite; `state.d/` contracts and schema versioning |
| **Son of Anton** | Case-study archive *and* your lab harness | Its three gates (plan → decompose → closeout) are where you apply each week's checklists to agent work |

**Time.** 4.5–5 hours/day, **6 days/week (one day off) ≈ 25–30 h/week**; Thai study fills the rest of the day.

## 3. The weekly loop

Every week runs the same loop, so the habit forms and not just the knowledge:

| Block | ≈ Time/week | What you do |
|---|---|---|
| **Name it** | 10 h | Book chapters + 2–4 essays or talks. Write a 5-line summary of each in your glossary, in your own words |
| **Find it** | 2 h | A **field note**: find the week's concept in MediaClaw (or a Codogotchi/SoA retro). Give its canonical name, the trade-off the literature predicts, and say whether you'd decide the same way again |
| **Build it** | 14 h | Labs on MediaClaw and the Thai app. You write the design note; an agent implements through Son of Anton's gates; you review against the week's checklist |
| **Cut it** | 2 h | Update the **abstraction ledger** (§4) and log every agent proposal you rejected, with the reason |

Suggested days: **Mon/Thu** MediaClaw · **Tue/Fri** Thai app · **Wed** deep reading, hand-built ✋ mechanisms, archive cases · **Sat** field note, ledger, journal, catch-up. Every day opens with ~1.5 h of reading.

**Hand-coding rule:** agents implement, *except* for a small set of mechanisms built by hand to give intuition (marked ✋). Those are the ones where having built one is what lets you smell a wrong proposal.

## 4. Standing tools (built in week 1, used every week)

### 4a. The abstraction ledger
Tag every abstraction you meet (yours or an agent's) as one of:

| Tag | Test | Example from your code |
|---|---|---|
| **Earned** | ≥ 2 real implementations today | MediaClaw torrent sources (EZTV, ThePirateBay, YTS, Knaben); user-added RSS feeds |
| **Option** | Cheap, lives in data or contracts, and the roadmap backs it | "A Jellyfin server is a row" (`providers`, `provider_links`, ranked `LINK_SOURCE`) |
| **Speculative** | Lives in code, has one implementation, no date | (Find these. Agents produce them constantly) |
| **Overdue** | Multiplicity is real but there's no boundary | `createApiFetch`: one ~14,500-line closure serving ~105 routes across TV, movies, music, podcasts, downloads, Plex, setup, license |

Every entry gets one line of evidence. The ledger is re-run in week 26 against the week 3 baseline.

### 4b. Pay now vs. defer
The rule underneath YAGNI: **pay now when deferring is expensive; defer when it isn't.**

| Pay now (late change is expensive) | Defer (late change is cheap) |
|---|---|
| Your own ids, with vendor ids kept as links | Interfaces and adapters in code |
| Data shapes, provenance, migrations | Config options and toggles |
| Wire formats and contracts | Plugin systems, registries, dynamic loading |
| Telemetry that tells you when the future arrived | The mechanism that responds to that future |

### 4c. Volatility check (every external dependency)
Can its price, license or terms change under you? Do you use its ids or its data shapes as your own? If it disappeared, how much code and data would you touch? *Origin:* MediaClaw's TMDB → TheTVDB move, forced by a commercial license fee, not a technical problem.

### 4d. Agent-proposal review checklist
Grows each phase. Initial questions:
- What is the second concrete use, today?
- Interface with one implementation and no test-double need?
- Who asked for this option, and how much does it multiply the state space?
- Pass-through layer (shallow module)?
- Does it own its ids?
- What does it cost to carry vs. to add later?
- Can it be deleted?
- Is a boundary *overdue* here?

### 4e. Decision journal
ADRs (Nygard format), including retroactive ones for decisions already made.

---

## 5. The 26 weeks

### Phase 1: Complexity, taste and evolutionary design (Weeks 1–3)
*Goal: a theory of what makes code expensive to change, and of how real systems grow.*

| Wk | Name it | MediaClaw | Thai app | Deliverable |
|---|---|---|---|---|
| **1** | Ousterhout *A Philosophy of Software Design* ch. 1–9 · Parnas, *On the Criteria for Decomposing Systems into Modules* (1972) · Fowler, *Yagni* · Metz, *The Wrong Abstraction* | **Change-amplification count**: last 20 feature commits, files touched per change, where the changes cluster | **Ling week** (see §6.1): use the trial for study *and* fill in the product teardown template | Ledger v0 + checklist v0 · teardown notes |
| **2** | Ousterhout ch. 10–end · Moseley & Marks, *Out of the Tar Pit* · Hickey, *Simple Made Easy* (talk) · Abramov, *Goodbye, Clean Code* · Ousterhout vs. Martin, *aposd-vs-clean-code* (GitHub) · *The Grug Brained Developer* | Deep vs. shallow module survey of `src/` (`api.ts`, `repository.ts`, `transmission.ts`, `pipeline.ts`) | **Product brief**: who it's for, non-goals, fair-pricing hypothesis, what Ling does badly | Complexity memo · product brief |
| **3** | Cunningham, *Debt Metaphor* (2009 video) · Foote & Yoder, *Big Ball of Mud* · Fowler, *Is Design Dead?* · Beck, 3X (Explore/Expand/Extract) · Gall's Law · Lehman's laws · *(optional)* Brand, *How Buildings Learn* | **Git archaeology**: find the commits where music, podcasts, Discovery and licensing arrived. For each, write the design note you'd have written *then*, knowing only what you knew then | **Explore-stage spikes**: one SwiftUI lesson screen; **TTS bake-off** on 30 test phrases (§6.3). Archive case: Codogotchi option-surface audit (modes × session pets × cap × TTL × grandfather × last-active) | Archaeology report · ledger baseline · TTS bake-off results |

### Phase 2: Objects, patterns, refactoring, tests (Weeks 4–8)
*Goal: OOP judgment in the small. POODR is required; it builds on your* 99 Bottles *vocabulary (Shameless Green, flocking rules, "is the code open to this change?"). GoF is learned for recognition, not implementation.*

| Wk | Name it | MediaClaw | Thai app | Deliverable |
|---|---|---|---|---|
| **4** | **POODR ch. 1–2** (managing change; single responsibility) · *Refactoring* 2e ch. 1–3 (smells) · Metz, *All the Little Things* (talk) | Responsibility map of `createApiFetch` and its ~40-field dependencies object | **Domain model on paper**: Lexeme, Syllable, Tone, Script, Card, Review, Lesson. CRC cards before any types | Smell glossary v1 |
| **5** | **POODR ch. 3–4** (dependencies; message-based interfaces) · Dependency inversion · Metz, *Polly Want a Message* (talk) | Dependency direction analysis: for 5 routes, which of the ~40 dependencies are actually used? Where does the vendor or domain point the wrong way? | Sequence diagrams for "a review session" and "learn a new word" (messages first, objects second) | Dependency memo |
| **6** | **POODR ch. 5 & 7** (duck typing; shared roles) · *Dive Into Design Patterns*: Strategy, Adapter, Template Method, Observer, Command, *recognition only* · Yegge, *Execution in the Kingdom of Nouns* | **Earned-abstraction review** of the 4 torrent sources: is the shared role right, or is it shaped like the first one? | ✋ **Tone-rule engine** as a pure Swift function: consonant class × tone mark × live/dead syllable × vowel length → tone. Make illegal states unrepresentable; property-based tests | Tone engine with tests |
| **7** | **POODR ch. 6 & 8** (inheritance vs. composition) · *Dive Into DP*: Composite, Decorator, State, Proxy, Facade, Factory, Builder (recognition) · Metz, *Nothing is Something* (talk) | Classify MediaClaw's ~100 classes (Store / Client / Service / Cache / Error): name each one's role and pattern, or note "none, and that's fine" | Lesson flow as a state machine: discriminated union vs. State pattern, keep one on evidence. Archive case: **Codogotchi phase 18** derive/diff/apply (functional core, reconciliation) | Pattern-recognition sheet |
| **8** | **POODR ch. 9** (cost-effective tests) · Metz, *The Magic Tricks of Testing* (talk) · Fowler, *Mocks Aren't Stubs* · *The Practical Test Pyramid* · Google, *Just Say No to More End-to-End Tests* · Ian Cooper, *TDD, Where Did It All Go Wrong* (talk) | Review `docs/engineering/tdd-workflow.md` against the readings; sample 10 MediaClaw tests: contract or implementation? | Test strategy for the app: pure core (tone engine, scheduler) heavily tested; UI lightly. Write it as an ADR | Phase 2 retro · checklist v2 |

### Phase 3: Application architecture, domains, boundaries (Weeks 9–12)
*Goal: where boundaries go, and when. The flagship case study is MediaClaw's TMDB → TheTVDB move.*

| Wk | Name it | MediaClaw | Thai app | Deliverable |
|---|---|---|---|---|
| **9** | *Architecture Patterns with Python* (free, cosmicpython.com) ch. 1–7: domain model, repository, coupling, service layer, unit of work, aggregates · Cockburn, *Hexagonal Architecture* · Bernhardt, *Boundaries* (talk) | Map current layering: where does domain logic live, and where does HTTP or SQLite leak into it? | **Architecture skeleton ADR**: SwiftUI views → app services → pure domain package → persistence. The domain package imports no UI framework (enforced by a test, like `PoolDerivePurityGateTests`) | Skeleton + purity test |
| **10** | Khononov, *Learning Domain-Driven Design* ch. 1–4 (subdomains, bounded contexts, integration) · King, *Parse, Don't Validate* · Minsky, "Make illegal states unrepresentable" · *(optional)* Wlaschin, *Domain Modeling Made Functional* | **Context map**: TV, movies, music, podcasts, downloads, library (Plex), metadata, feeds, setup/license, Discovery. Which are core, supporting, generic? | Context map: curriculum/content, practice/SRS, audio, progress, billing. Which ones does v1 *not* need? | Two context maps |
| **11** | **Case study: TMDB → TheTVDB.** Evans, anti-corruption layer (*DDD* ch. 14) or Khononov ch. 4 · Fowler, *BranchByAbstraction* · Parnas revisited · Hyrum's Law · Conway's Law · *(optional)* Löwy, *Righting Software* ch. 2–3 (volatility) | Volatility check on every external dependency (Plex, Transmission, TheTVDB, TMDB, EZTV, YTS, Knaben, MusicBrainz, trackers). **Plex-shaped assumptions list** (GUIDs, watch state, ratings, "Plex-as-truth" semantics): the cheap prep for Jellyfin/Emby | Volatility check: TTS vendor, dictionary/frequency data licenses (watch share-alike terms), StoreKit. Decide **"own your ids"** for content now | Volatility ranking · Plex-assumptions doc |
| **12** | *Fundamentals of Software Architecture* 2e: architecture characteristics (incl. cost and licensing as qualities), modularity, styles (layered, **modular monolith**, event-driven, microservices), ADRs, fitness functions · Nygard, *Documenting Architecture Decisions* · Fowler, *MonolithFirst* and *Microservice Premium* · Khononov ch. 11 (evolving design decisions) | **Design doc: carve `api.ts` into a modular monolith** by context, migrated in branch-by-abstraction steps, with an import-boundary fitness function. Retroactive ADRs: SQLite, Unix-socket transport, Plex-as-truth, the stall rule, single process | **Content pipeline design doc**: authoring → segmentation → build-time TTS → content-addressed audio manifest (§6.3) | `api.ts` design doc · ≥ 5 MediaClaw ADRs |

### Phase 4: Data-intensive design, all of DDIA 2e (Weeks 13–19)
*Goal: the whole book this time, including consistency, batch and streams. MediaClaw is an ingestion pipeline, so it's the right lab.*

| Wk | Name it | MediaClaw | Thai app | Deliverable |
|---|---|---|---|---|
| **13** | DDIA ch. 1–2 (trade-offs; nonfunctional requirements, percentiles) | Define 3 SLOs from existing telemetry (`http-log`, `event-loop-lag`, cycle timings); note what's missing | Nonfunctional requirements: offline-first, audio start latency, app size budget, battery | SLO sheet · NFR sheet |
| **14** | DDIA ch. 3 (data models) · Kreps, *The Log* | Schema review of 56 tables: provenance (`LINK_SOURCE` ranking), normalization, where vendor shapes leaked in | **Review log as an append-only event log**; card state is derived from it. That lets you re-schedule everything when the algorithm or its parameters change (FSRS optimizes from history) | Data-model ADR |
| **15** | DDIA ch. 4 (storage and retrieval) | ✋ **Toy log-structured KV store** (1 day). Then MediaClaw: synchronous SQLite on a single JS thread, WAL mode, indexes, `db:bench`. Connect it to the `event-loop-lag` incident | Persistence choice on evidence: SQLite (GRDB) vs. SwiftData, benchmarked on 10k cards | Persistence ADR |
| **16** | DDIA ch. 5 (encoding and evolution) · Fowler, *TolerantReader* | Migration history + `db:replay` + self-extinguishing repairs. Archive case: Codogotchi `schema_version` lockstep pain (phase 12, 20) | **Content manifest versioning**: an old app meets new content, a new app meets old cached content. Decide the compatibility policy | Compatibility policy |
| **17** | DDIA ch. 6–7 (replication, sharding) · Vogels, *Eventually Consistent* | ✋ **Leader/follower log demo**: two processes, show a stale read, then fix it with read-your-writes | **Sync decision (YAGNI test)**: does v1 need a server at all? Compare none, iCloud/CloudKit, and Convex (you know it from Codogotchi). Default: no server until a real need is demonstrated | Sync ADR |
| **18** | DDIA ch. 8–9 (transactions; trouble with distributed systems) · Helland, *Life Beyond Distributed Transactions* · fallacies of distributed computing | **`grab-submission-lock.ts` lab**: the in-process mutex works because there's one process. What would two processes need: `UNIQUE` + `ON CONFLICT`, a fencing token? Hunt for other check-then-act races and write skew | StoreKit 2 entitlements: idempotent purchase handling, restore, refunds; where's the source of truth? | Race-condition audit |
| **19** | DDIA ch. 10–14 (consensus, skim; batch; stream; *A Philosophy of Streaming Systems*; *Doing the Right Thing*) · Helland, *Immutability Changes Everything* | Model feeds → candidates → matches → grabs as a stream: where are the idempotent consumers? `funnel.ts` as an outbox | Content build as a deterministic, cached batch job (hash of text + voice + model version). Ethics chapter → privacy stance: local-first, minimal telemetry | DDIA field-note compendium |

### Phase 5: Reliability, operations, safe change (Weeks 20–23)
*Goal: systems that fail well, and changing them while they're live.*

| Wk | Name it | MediaClaw | Thai app | Deliverable |
|---|---|---|---|---|
| **20** | Nygard, *Release It!* 2e Part I (stability antipatterns and patterns: timeouts, circuit breakers, bulkheads, steady state, fail fast) · AWS Builders' Library: *Timeouts, Retries, and Backoff with Jitter*, *Avoiding Insurmountable Queue Backlogs*, *Making Retries Safe with Idempotent APIs* | Audit every outbound call (Plex, TheTVDB, TMDB, Transmission, trackers) for timeout, retry, backoff, breaker. Archive case: SoA "retry storms" fixes | Audio download resilience: offline queue, partial downloads, retry policy | Outbound-call audit |
| **21** | Google SRE book ch. 4 (SLOs), 6 (monitoring), 22 (cascading failures) · Bronson et al., *Metastable Failures in Distributed Systems* (HotOS 2021) · Little's Law (Marc Brooker's blog) | **Build the sensor, not the mechanism**: feed liveness (last good fetch, item rate, alert on silence). Re-read `request-priority.ts` and `stall-aware-queue.ts` as queueing theory | Decide the 3–5 metrics that matter (lesson completion, retention, review debt), with a privacy-respecting implementation | Feed-liveness sensor shipped |
| **22** | GitHub, *Move Fast and Fix Things* (Scientist) · Hodgson, *Feature Toggles* (martinfowler.com) · Beck, *Tidy First?* · *Software Engineering at Google* ch. 9 (code review), 11 (testing), 22 (large-scale changes) | **Execute** one `api.ts` context extraction from week 12, using parallel run where behavior must be preserved. Archive case: Codogotchi phase 18 shadow-compare | TestFlight beta pipeline + release checklist | First context extracted · beta live |
| **23** | Threat modeling (Shostack's four questions) · OWASP Top 10 skim · trust boundaries | Re-run MediaClaw's `security-review-2026-11-20` through a STRIDE lens: what did it catch, what's missing? | Privacy labels, receipt validation, abuse cases | Threat model ×2 |

### Phase 6: Capstone and consolidation (Weeks 24–26)
*Goal: two designs defended in writing, one product shipped, and evidence that your judgment changed.*

| Wk | MediaClaw | Thai app | Deliverable |
|---|---|---|---|
| **24** | **Next-domain design doc**, written *before* the feature: pick Jellyfin/Emby support *or* the remote feed registry. Argue the boundary decision explicitly using the ledger, pay-now/defer table and volatility check | **v1 design review**: a full design doc of what you built, defended against every phase's readings, including what you chose *not* to build | 2 design docs |
| **25** | Land one roadmap milestone with the week 24 doc as the spec | **Ship**: App Store (or public TestFlight); pricing decision recorded as an ADR | Shipped |
| **26** | **Re-run the abstraction ledger** and compare with the week 3 baseline | Product retro (Ling teardown vs. what you built) | Essay: *"What I'd tell a bootcamp developer about design in the agent era"* (~1,500 words, publish it) · next-six-months plan |

---

## 6. Thai app track: details

### 6.1 Ling week (Week 1, or whichever week you start the trial)
Ling ("ลิง", monkey) advertises 200+ lessons in 50 units with native-speaker audio and offline downloads. The trial is reportedly 7 days on annual and lifetime plans, but at least one App Store reviewer reported being charged immediately, so **check the trial terms on the paywall before confirming**. Use the week for study *and* a teardown:
- lesson and unit structure; exercise types; how Thai script and tones are taught;
- review/SRS behaviour (is there real spaced repetition, or "fancy flashcards"?);
- audio quality; where the paywall sits and what it costs;
- the 3 things that annoy you most. Those are your product's opening.

Ling's lessons and audio are copyrighted. Use them to learn and to inform the product brief, but don't copy content or audio into your app.

### 6.2 Product stance
- **Fair pricing**: one-time purchase or a low lifetime price vs. a subscription; decided in week 25 with evidence.
- **Local-first**: works offline, no account needed for v1.
- **Real spaced repetition**: FSRS (open source). MIT-licensed Swift ports exist (`open-spaced-repetition/swift-fsrs`, `4rays/swift-fsrs`, `bitbemol/swift-fsrs`); check each LICENSE and how recently it was maintained. Whether to depend on one or implement from the spec is itself a week 11 volatility decision.
- **Thai-specific domain**:
  - tone rules (week 6 lab);
  - word segmentation, since Thai has no spaces: ICU-based word breaking on iOS, PyThaiNLP in the content pipeline;
  - a romanization choice (e.g. Paiboon vs. RTGS) recorded as an ADR.

### 6.3 Text-to-speech: architecture first, vendor second
**Main design decision: generate audio at build time, not at runtime.** Course content is finite and authored, so synthesize it once in the content pipeline and ship or cache static files keyed by a hash of (text, voice, model version). Then "free" mostly comes down to arithmetic. For example, 2,000 words plus 4,000 example sentences is roughly 150k characters, which can fit inside a free monthly tier, once. Runtime TTS is only needed for text the user types: use on-device `AVSpeechSynthesizer` (th-TH) there, offline and free.

| Option | Thai quality | Cost | Commercial use | Role |
|---|---|---|---|---|
| Apple `AVSpeechSynthesizer` (th-TH) | Usable, not natural | Free, on-device | Yes | Runtime fallback |
| Azure Neural TTS (e.g. `th-TH-PremwadeeNeural`) | Natural neural | Free tier listed as 0.5M neural characters/month (verify) | Yes, under Azure terms | Build-time candidate |
| Google Cloud Chirp 3: HD (th-TH supported) | High | Free-tier figure for Chirp 3 HD unconfirmed (verify) | Yes, under GCP terms | Build-time candidate |
| ElevenLabs (Multilingual v2 / v3) | Very natural | Free plan ≈ 10k characters/month; paid above that | **Check the free plan's commercial terms** | Premium hero audio, if justified |
| Open models (MMS-TTS Thai, F5-TTS Thai forks, OpenJaiTTS) | Varies | Free | **No**: CC-BY-NC weights | Learning/experiments only |
| A native-speaker recording session | Best | One-off fee | Yes, with a contract | Core vocabulary, if TTS mis-tones |

**Thai-specific risk:** TTS can produce the wrong tone, which teaches the wrong word. The week 3 bake-off scores tone accuracy on purpose-built minimal pairs (e.g. ไม้ / ไหม / ใหม่ / ไม่), and a native-speaker QA pass on core vocabulary is in scope before shipping.

---

## 7. MediaClaw track summary (labs that are real roadmap work)

1. Change-amplification baseline and git archaeology (weeks 1, 3)
2. Context map → **`api.ts` modular-monolith design** (weeks 10, 12) → first extraction executed with parallel run (week 22)
3. Retroactive ADRs: only `adr-001-use-bun.md` exists today (week 12)
4. Volatility ranking + **Plex-shaped assumptions doc**, the prep for Jellyfin/Emby (week 11)
5. Race-condition audit starting from `grab-submission-lock.ts` (week 18)
6. Outbound-call reliability audit (week 20) and **feed-liveness sensor** (week 21)
7. Next-domain design doc and milestone (weeks 24–25)

---

## 8. Reading list

**Required books** (chapters per the weeks above):

| Book | Phase |
|---|---|
| Ousterhout, *A Philosophy of Software Design* (2e) | 1 |
| Metz, *Practical Object-Oriented Design* (POODR, 2e) | 2 |
| Fowler, *Refactoring* (2e): ch. 1–3, catalog as reference | 2 |
| Shvets, *Dive Into Design Patterns*: recognition, then reference | 2 |
| Percival & Gregory, *Architecture Patterns with Python* (free online) | 3 |
| Khononov, *Learning Domain-Driven Design* | 3 |
| Richards & Ford, *Fundamentals of Software Architecture* (2e, 2025): selected | 3 |
| Kleppmann & Riccomini, *Designing Data-Intensive Applications* (2e, 2026): all of it | 4 |
| Nygard, *Release It!* (2e): Part I, selected Part II | 5 |

**Already done:** Metz, Owen & Rupert, *99 Bottles of OOP*. Its vocabulary is assumed, not re-taught.

**Optional / reference:**
- Wlaschin, *Domain Modeling Made Functional*
- Beck, *Tidy First?*
- Ford, Parsons & Kua, *Building Evolutionary Architectures*
- Feathers, *Working Effectively with Legacy Code*
- Freeman & Pryce, *Growing Object-Oriented Software, Guided by Tests*
- Löwy, *Righting Software*
- *Software Engineering at Google* (free)
- Google *SRE* book (free)
- Ford et al., *Software Architecture: The Hard Parts* (good next-six-months book)
- GoF book (reference only)

**Essays and talks:** listed in each week. Collected, they form the "every 10-year engineer knows these" shelf on the reference page.

---

## 9. The site (as built, v2)

The v1 site is preserved, browsable, at `/archive/v1/` (git tag `v1-site`). v2 pages:

| Path | Page | Contents |
|---|---|---|
| `/` | Home | Premise, what you already know (mapped to chapters), weekly loop, hand-coding rule, books, what "done" looks like |
| `/schedule` | Schedule | Weekly rhythm + 26 week cards (Mon–Sat, deliverables), anchors `#w1`–`#w26`, `#phase-1`–`#phase-6` |
| `/toolkit` | Toolkit | Ledger, pay-now vs. defer, volatility check, smells, agent checklist + review depth by risk + Son of Anton gates, design note / ADR / field note templates, rejections log |
| `/complexity` | Phase 1 | Ousterhout, simplicity, YAGNI, evolutionary design, debt, git archaeology |
| `/objects` | Phase 2 | POODR, dependencies, duck types, composition, functional core, smells, testing, patterns as vocabulary, ✋ tone engine |
| `/architecture` | Phase 3 | Ports and adapters, Cosmic Python patterns, DDD, context maps, TMDB → TheTVDB case, branch by abstraction, characteristics, styles, fitness functions, `api.ts` lab |
| `/data` | Phase 4 | DDIA 2e ch. 1–14, ✋ KV store, ✋ leader/follower, outbox, patterns at scale |
| `/reliability` | Phase 5 | Stability patterns, retries, queues and Little's Law, sensors, parallel run, toggles, Tidy First?, review, threat modelling |
| `/tracks` | Phase 6 | MediaClaw milestones, Thai app (Ling teardown, product stance, TTS, domain, milestones, one core / two products), archive cases, capstone, side projects as design katas |
| `/patterns` | Catalog | 23 GoF recognition cards + architecture and data patterns, confusable pairs, recognition drill |
| `/reference` | Reference | Glossary, named laws, books, essays shelf, talks |

## 10. Open questions
1. ~~Days per week~~: settled at 6 days, 25–30 h/week.
2. Thai app ship target: App Store by week 25, or public TestFlight with App Store after the course? And which Thai product ships at week 25: the lesson app or a KhunSpeak MVP (phonetic subtitles from a local video file)? Both reuse the same domain core; decide at week 24 on evidence (`/tracks#one-core`).
3. Which MediaClaw roadmap items are next, so labs line up with real work rather than invented exercises?
4. Budget for a native-speaker recording session if the TTS bake-off fails on tones?

## 11. Change log

- **2026-12-08**: v2 built; v1 archived under `/archive/v1` (tag `v1-site`).
- **2026-12-09**: renamed to *Design for the Agent Era* (new domain; old one 308-redirects).
- **2026-12-09**: after planning next year's side projects: added *review depth by risk* to the agent checklist (`/toolkit#review-depth`); added *one Thai core, two products* (`/tracks#one-core`), which makes KhunSpeak an option for the week 25 ship; added *side projects as design katas* (`/tracks#katas`).
