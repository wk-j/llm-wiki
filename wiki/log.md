# Log

## [2026-07-08] ingest | Claude in Microsoft Foundry (GA)

Ingested Anthropic's blog announcement "Claude in Microsoft Foundry is now generally available" (2026-06-29; source supplied by user). A distribution/deployment story, not a model-capability story: Claude Opus 4.8 + Claude Haiku 4.5 are GA on Microsoft Foundry (Microsoft's Azure-based enterprise AI platform) via the Messages API with prompt caching and extended thinking. Two deploy paths (hosted on Azure = native identity/billing/governance vs hosted on Anthropic = full API feature set), a US data zone option for residency with Anthropic as inference operator/data processor, unified invoicing, and Microsoft Enterprise Agreement customers can apply Azure commitments toward Claude. Customer examples: NVIDIA (autonomous agents on GB300 GPUs), Bolt, Everstar (nuclear safety analysis, 200 human-days → 1 day), Momentic (millions of tokens/min) — kept source-attributed as marketing claims.

- Created source page: `[[claude-in-microsoft-foundry]]`
- Created concept pages: `[[enterprise-model-deployment]]`, `[[data-residency]]`
- Created entity pages: `[[microsoft-foundry]]`, `[[azure]]`
- Updated entity pages: `[[anthropic]]`, `[[microsoft]]`, `[[nvidia]]`, `[[claude-opus-4-8]]`
- Preserved tension: this partnership (Microsoft selling Claude on Azure) sits at a different layer than the `[[how-ai-became-more-expensive-than-workers-it-replaced]]` claim that Microsoft told internal engineers to stop using Claude Code on cost — platform-seller vs internal-user, not a contradiction.
- Updated `wiki/index.md`, `[[log]]`, and `hotcache.md`

## [2026-07-05] maintain | Thai polish for Codex keynote cluster

Polished Thai prose in the Codex keynote cluster after review found the first ingest too English-shaped. Kept the same claims, sources, and page structure, but rewrote stiff summary sentences into more natural Thai, reduced note-like dash chains, fixed a typo in `[[value-maxing]]`, and expanded Romain Huet / Alexander Embiricos entity pages from bullet notes into short standalone prose.

- Updated source page: `[[piyalitt-codex-keynote-attention-not-token]]`
- Updated concept pages: `[[attention-bottleneck]]`, `[[inner-loop-outer-loop]]`, `[[value-maxing]]`
- Updated entity pages: `[[romain-huet]]`, `[[alexander-embiricos]]`, `[[peter-steinberger]]`, `[[openai-codex]]`
- Updated `[[log]]` and `hotcache.md`

## [2026-07-05] ingest | Piyalitt Ittichaiwong — Codex Keynote / Attention Not Token

Ingested Piyalitt Ittichaiwong's Thai Facebook post summarizing the OpenAI Codex keynote at AI Engineer World's Fair (Romain Huet, Alexander Embiricos, Peter Steinberger). Opens with a short recap of Thariq Shihipar's map-vs-territory / unknowns frame (cross-links existing Fable ingest). Preserved source-attributed numeric claims (GPT-5.6 Terra/Luna, Cerebras 750 t/s, Terminal Bench, model release cadence) until checked against OpenAI directly.

- Created source page: `[[piyalitt-codex-keynote-attention-not-token]]`
- Created entity pages: `[[peter-steinberger]]`, `[[romain-huet]]`, `[[alexander-embiricos]]`, `[[ai-engineer-worlds-fair]]`
- Created concept pages: `[[value-maxing]]`, `[[attention-bottleneck]]`, `[[inner-loop-outer-loop]]`
- Updated entity pages: `[[piyalitt-ittichaiwong]]`, `[[openai-codex]]`, `[[openai]]`, `[[gpt-5-6-sol]]`
- Updated concept pages: `[[loop-engineering]]`, `[[orchestration-tax]]`, `[[unknowns-matrix]]`, `[[cloud-agents]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) As models improve, the bottleneck shifts from AI capability to human ability to clarify unknowns and spend attention wisely. (2) OpenAI/Codex frames engineering as returning to its roots — problem-solving and system design — not typing code. (3) Codex stack is open at every layer (harness, AGENTS.md, App Server, plugins) using the same pieces shipped to developers. (4) Value maxing (smart + cheap + fast together) replaces token maxing as the executive conversation. (5) Peter Steinberger's workflow evolved from 10-terminal polling to a single manager agent with inner/outer loop separation; attention is the non-scalable bottleneck after token and compute. (6) Open question preserved: no one has solved an agent that designs the full loop for you from a goal alone.

## [2026-07-04] ingest | Jan-Niklas Wortmann — Code Isn't Free / Mario Zechner

Ingested the user-provided YouTube transcript of Jan-Niklas Wortmann interviewing Mario Zechner about pi, AI coding workflows, local inference, spec-driven development, clanker load, security, and token budgets. Preserved existing `[[code-is-free]]` claims as an implementation-cost thesis, while adding Mario's counterclaim that ownership and consequences of code are not free.

- Created source page: `[[code-isnt-free-mario-zechner-hard-truths-coding-ai]]`
- Created entity pages: `[[jan-niklas-wortmann]]`, `[[earendil]]`, and `[[armin-ronacher]]`
- Updated entity pages: `[[mario-zechner]]`, `[[pi-agent]]`, `[[claude-code]]`, and `[[github]]`
- Updated concept pages: `[[code-is-free]]`, `[[orchestration-tax]]`, `[[spec-driven-development]]`, `[[clanker-slop]]`, `[[developer-balance]]`, `[[open-weight-models]]`, and `[[skill-atrophy]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Code generation is cheaper, but code is not free because consequences arrive later as review, maintenance, comprehension, security, and ownership costs. (2) Mario's pi workflow uses agents for analysis, options, examples, implementation, and feedback loops, but keeps human judgement at boundary/interface/test decisions. (3) Spec-driven development can become "hyper-waterfall" when prose specs replace architecture thinking and verification, though the wiki keeps the existing caveat that specs still matter where humans outside the team read the artifact. (4) Local AI is already viable for scoped tasks where latency/privacy/cost matter more than frontier-level reasoning. (5) Open source needs an intake protocol for clanker load: short human-written issues, whitelist/vouching, auto-close defaults, and explicit triage markers.

## [2026-07-04] ingest | Prompt Engineering — Stop Building AI Agents the Old Way

Ingested the user-provided YouTube transcript from Prompt Engineering about designing long-running agents as a controlled system rather than a single autonomous executor. Treated the Latitude section as sponsor/product claims until checked against Latitude repo/docs directly.

- Created source page: `[[stop-building-ai-agents-old-way]]`
- Created entity page: `[[latitude]]`
- Created concept pages: `[[agent-observability]]`, `[[session-mining]]`
- Updated entity page: `[[prompt-engineering]]`
- Updated concepts: `[[long-running-agents]]`, `[[loop-engineering]]`, `[[orchestration-tax]]`, `[[harness-guides-sensors]]`, `[[harness-ratchet]]`, `[[agent-memory-types]]`, `[[harness-engineering]]`, and `[[coding-harness]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) The source frames a long-running agent as executor plus seven controls: measurable goal, separate evaluator, verifiers, outer loop, role/model orchestration, observability, and memory. (2) Goal is treated as a contract: done means end state + success criteria + constraints + budget, not a vague instruction. (3) Evaluator and executor should be separated so the agent that did the work is not grading its own output. (4) Verifiers turn "done" from a claim into proof, with deterministic checks first and agent/held-out/screenshot evals on top. (5) Agent observability is a live control page during the run, not just a report after the fact. (6) Session mining turns repeated failures from prior runs into durable rules/evals/hooks, connecting memory to harness ratchet.

## [2026-07-03] ingest | Economy Media — How AI Became More Expensive Than The Workers It Replaced

Ingested the user-provided YouTube transcript from Economy Media about enterprise AI costs rising toward or above labor costs. Treated the video as secondary business/economics commentary; all numeric claims from Bloomberg/Reuters/Fortune/Gartner/WSJ/Economic Times/company examples remain source-attributed until checked against primary sources.

- Created source page: `[[how-ai-became-more-expensive-than-workers-it-replaced]]`
- Created entity page: `[[economy-media]]`
- Created concept pages: `[[tokenmaxxing]]`, `[[ai-token-economics]]`, `[[enterprise-ai-roi]]`, `[[ai-labor-cost-reversal]]`
- Updated related pages: `[[agentic-usage]]`, `[[usage-based-billing]]`, `[[ai-data-center-bottlenecks]]`, `[[orchestration-tax]]`, `[[code-is-free]]`, `[[ai-brain-fry]]`, `[[ai-search-economics]]`, `[[anthropic]]`, `[[openai]]`, `[[microsoft]]`, `[[meta]]`, `[[nvidia]]`, and `[[claude-code]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) The source argues that AI's early cheap-labor narrative can reverse at enterprise scale because token costs multiply across employees, agent loops, context length, and model choice. (2) Tokenmaxxing is the behavioral mechanism: token consumption becomes a status/KPI proxy, so usage can rise without proportional outcome value. (3) Data-center and component constraints connect physical AI infrastructure to token prices, extending the `[[ai-data-center-bottlenecks]]` page from capacity/latency into cost/ROI. (4) The source creates an open tension with `[[code-is-free]]`: coding may still be much cheaper with AI, but “AI is cheap” cannot be generalized across data entry, call centers, or all enterprise workflows once token bills, oversight, and rework are counted.

## [2026-07-03] ingest | คุณพ่อนักลงทุน — รีวิว LITE COHR NOK AAOI

Ingested the user-provided YouTube transcript for a Thai investing comparison of Lumentum/LITE, Coherent/COHR, Nokia/NOK, AAOI, and AXT in the AI data-center photonics theme. Treated it as secondary investment commentary, not a primary company source; transcript errors and all financial/company figures remain source-attributed.

- Created source page: `[[review-lite-cohr-nok-aaoi]]`
- Created entity pages: `[[khunpho-naklongthun]]`, `[[coherent]]`, `[[lumentum]]`, `[[aaoi]]`, `[[nokia]]`, `[[axt]]`, `[[nvidia]]`
- Created concept pages: `[[photonic-interconnects]]`, `[[indium-phosphide-wafer]]`, `[[optical-transceivers]]`, `[[ai-data-center-bottlenecks]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) The source frames photonic interconnects as a possible next AI data-center bottleneck after GPU/memory/CPU, but warns that a technical bottleneck does not automatically mean memory-like margins. (2) The critical upstream constraint is 6-inch Indium Phosphide wafer readiness: equipment, customer qualification, yield, and volume production matter more than announcements. (3) Coherent is presented as the current leader because it is more vertically integrated and allegedly already shipping 6-inch transceiver products; Lumentum is the purer growth/margin play but has capacity-ramp risk; AAOI is the high-risk/high-return MBE scale-up bet; Nokia is the larger defensive network-stack option with lower pure-play exposure; AXT is the upstream substrate angle with China/export-control risk. (4) The wiki keeps open the tension between “photonics as AI infrastructure bottleneck” and “photonics historically lower margin than memory.”

## [2026-07-03] ingest | Wikipedia — Defence mechanism

Ingested the user-provided Wikipedia article on defense mechanisms as a first psychology/psychoanalysis cluster in the wiki. Treated the article as an overview source and preserved its empirical-evidence criticism as an open caution rather than presenting the taxonomy as settled clinical fact.

- Created source page: `[[defence-mechanism]]`
- Created concept pages: `[[defense-mechanisms]]`, `[[defense-mechanism-hierarchy]]`, `[[coping]]`, `[[object-constancy]]`
- Created entity pages: `[[anna-freud]]`, `[[sigmund-freud]]`, `[[george-vaillant]]`, `[[robert-plutchik]]`, `[[otto-kernberg]]`, `[[j-christopher-perry]]`, `[[american-psychiatric-association]]`, `[[wikipedia]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Defense mechanisms are mostly automatic psychological processes that protect the self/ego from anxiety, conflict, and difficult affects. (2) They are not inherently bad: mature/adaptive defenses such as humor, sublimation, suppression, altruism, and anticipation can help people face stress, while persistent reliance on defenses that distort reality can become maladaptive. (3) Anna Freud systematized the concept in 1936 and introduced signal anxiety; later systems classify defenses differently, including DSM-IV-TR, PDM-2, Kernberg, Gabbard, Vaillant, and Perry's DMRS. (4) Coping overlaps with defense as adaptation, but is usually more conscious and reasoned. (5) The article's criticism matters: much evidence comes from clinical observation and subjective interpretation, so the wiki keeps defense mechanisms as a useful interpretive language, not a quick diagnostic label.

## [2026-07-02] ingest | Zoran on C# — Planning Mode is a Dangerous Illusion

Ingested the user-provided YouTube transcript by Zoran Horvat / Zoran on C#. Treated it as the full demonstration behind the earlier X post `[[zoran-horvat-claude-no-planning-engine]]`, not as a conflicting source.

- Created source page: `[[planning-mode-dangerous-illusion]]`
- Updated concept: `[[plan-mode-as-prompting]]`
- Updated entity pages: `[[zoran-horvat]]`, `[[claude-code]]`
- Updated concepts: `[[coding-harness]]`, `[[dynamic-workflows]]`, `[[judgement-vs-automation]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Horvat's concrete demo asks Claude Code to plan a web feature for uploading a source-code directory, ignoring ephemeral/binary directories, storing JSON on the server, and rendering file path/name/line count. (2) Sonnet 4.6 planned server-side filtering but missed client-side filtering, causing wasteful uploads and possible server risk; it also implemented a file-path bug. (3) Opus 4.7 produced a better plan and working implementation, including client filtering and path recovery, but Horvat attributes this to better prompt/iteration strategy rather than a real planning engine. (4) Even Opus still missed senior engineering questions: should user data be discarded, and why is ignore logic duplicated on client and server? The wiki now records this as stronger evidence for `[[plan-mode-as-prompting]]`: plan text is useful, but it is not engineering judgment.

## [2026-07-02] ingest | Zoran Horvat — Claude Has No Planning Engine

Ingested the user-provided X post by Zoran Horvat arguing that Claude Code Plan mode is prompt/harness scaffolding rather than a symbolic planning engine. Preserved the existing dynamic-workflows claim as a separate source-attributed claim and framed the tension as an open question about what "self-plan" means.

- Created source page: `[[zoran-horvat-claude-no-planning-engine]]`
- Created concept page: `[[plan-mode-as-prompting]]`
- Updated entities: `[[zoran-horvat]]`, `[[claude]]`, `[[claude-code]]`
- Updated concepts: `[[coding-harness]]`, `[[dynamic-workflows]]`, `[[judgement-vs-automation]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Horvat says Plan mode looks intelligent because it writes neat steps, but the mechanism is still LLM pattern recognition plus prompt scaffolding and a read-only/sandboxed harness. (2) In his test, Opus 4.7 planned/performed better than Sonnet 4.6, but he attributes that to more refined prompting/iteration rather than genuine understanding. (3) Both models still missed senior engineering moves such as questioning whether user data should be discarded and noticing duplicated information across server/client code. (4) The wiki now keeps an explicit tension: Claude dynamic workflows may be useful when backed by verification gates, but plan text should be treated as a draft to review, not as engineering judgment.

## [2026-07-02] ingest | Zoran Horvat — Domain Model and Persistence

Ingested the user-provided X post by Zoran Horvat arguing that domain models should not bend to fit the database. Treated EF Core 10 capability claims as source-attributed until checked against Microsoft docs or a working project.

- Created source page: `[[zoran-horvat-domain-model-persistence]]`
- Created entity pages: `[[zoran-horvat]]`, `[[entity-framework-core]]`
- Created concept pages: `[[domain-model-persistence-separation]]`, `[[domain-modeling]]`, `[[value-objects]]`, `[[primitive-obsession]]`, `[[object-relational-mapping]]`
- Updated concept: `[[ubiquitous-language]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Domain modeling and persistence are different jobs: the model should speak the language of the business, while persistence maps it to storage. (2) Primitive obsession often appears when teams flatten value-rich concepts into `string`, `decimal`, or raw GUID just to satisfy ORM/database friction. (3) Horvat frames value objects first: meaningful concepts like currency, amount, timestamp, and identifiers deserve types with their own validation. (4) He claims EF Core 10 can map nested value objects into one table through complex properties, use value converters for single-value wrappers, keep private constructors for ORM materialization, and still translate nested-property queries to SQL. (5) The open question is implementation-level: the principle is stable, but the exact EF Core 10 behavior and provider support need direct verification before becoming a production guideline.

## [2026-07-02] ingest | Aom Khunpanitchot — Fable Elysia 2 Audit

Ingested the user-provided Facebook capture of Aom Khunpanitchot's post about using Fable to audit Elysia 2. Treated it as a source-attributed field report, not an independently verified benchmark or release verdict.

- Created source page: `[[aom-fable-elysia-2-audit]]`
- Created entity pages: `[[aom-khunpanitchot]]`, `[[fable]]`, `[[elysia-2]]`
- Created concept page: `[[deep-agent-audit]]`
- Updated concepts: `[[agentic-code-review]]`, `[[coding-harness]]`, `[[orchestration-tax]]`, `[[long-running-agents]]`, `[[dynamic-workflows]]`, `[[model-honesty]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) The post frames Fable as qualitatively different from several other AI reviewers in one real codebase: other agents reportedly judged Elysia 2 ready for stable/RC, while Fable produced a 104-item / 24,000-word report saying it was not ready. (2) The important concept is `[[deep-agent-audit]]`: a high-budget review tier where agent fan-out and long-running audit can surface issues humans may not invest weeks to find manually. (3) This does not erase benchmark/model claims elsewhere in the wiki; it raises an open question about how much of the result came from model ability versus harness, auto mode, subagent scale, prompt, token budget, and report structure. (4) The human role shifts from finding every issue manually to judging evidence, severity, false positives, and release risk.

## [2026-07-01] ingest | Kun Chen — L8 Principal's Agentic Engineering Workflow

Ingested the user-provided transcript of Kun Chen's "L8 Principal's Agentic Engineering Workflow" YouTube video. Treated it as a personal field report on building an end-to-end agentic engineering operating system around coding agents.

- Created source page: `[[l8-principals-agentic-engineering-workflow-kun-chen]]`
- Created entity pages: `[[wezterm]]`, `[[tmux]]`, `[[open-superwhisper]]`, `[[axi]]`, `[[lavish]]`, `[[no-mistakes]]`, `[[good-night-have-fun]]`, `[[treehouse]]`, `[[first-mate]]`
- Updated entity: `[[kun-chen]]`
- Updated concepts: `[[agentic-engineering]]`, `[[coding-harness]]`, `[[agent-experience]]`, `[[orchestration-tax]]`, `[[loop-engineering]]`, `[[git-worktrees]]`, `[[long-running-agents]]`, `[[skill-procedures-vs-abilities]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Kun's workflow is a full stack, not a single tool: terminal cockpit, memory, skills, voice input, AXI tool ergonomics, Lavish planning artifacts, No Mistakes validation, Good Night Have Fun loops, Treehouse worktrees, and First Mate meta-agent. (2) The human role shifts to the beginning and end of work: clarify intent/plans, then judge evidence/risk; agents do the long middle. (3) Skills should hold conditionally useful knowledge via progressive disclosure, but untrusted skills are both security and performance risks. (4) Validation evidence and risk-tiered review are the practical answer to orchestration tax; "don't read every diff" only makes sense after the pipeline has earned trust. (5) First Mate shows the next step after parallel worktrees: a personal meta-harness that manages crew/context-switching so the human can focus on direction.

## [2026-07-01] ingest | OpenAI — Introducing GeneBench-Pro

Ingested OpenAI's 2026-06-30 research publication introducing GeneBench-Pro, a computational-biology benchmark for measuring judgement-heavy scientific analysis rather than routine fact recall or fixed workflows.

- Created source page: `[[introducing-genebench-pro]]`
- Created entity pages: `[[genebench-pro]]`, `[[gpt-5-6-sol]]`, `[[hugging-face]]`, `[[artificial-analysis]]`
- Created concept page: `[[research-taste]]`
- Updated entities: `[[openai]]`, `[[gpt-5-5]]`
- Updated concepts: `[[benchmark-contamination]]`, `[[behavioral-verifier]]`, `[[long-horizon-coding]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) GeneBench-Pro frames scientific data analysis as a chain of judgement calls: separating biology from noise, checking whether data supports the estimand, revising assumptions, and deciding when a result is ready for downstream decisions. (2) The benchmark contains 129 synthetic problems across 10 computational-biology domains, built with known causal structure and audited traces to reduce arbitrary author preference, numerical-insensitivity failures, leakage, and shortcuts. (3) OpenAI sent 82 problems to external domain experts and opened 10 representative questions on Hugging Face, with a planned 50-question subset for Artificial Analysis. (4) GPT-5.6 Sol leads at 28.7% highest reasoning / 31.5% Pro, while GPT-5.5 xhigh is 12.0%; this suggests rapid progress but still far from replacing expert scientific judgement. (5) The source adds an important distinction to the wiki: coding strength and scientific reasoning under uncertainty are related but not the same axis.

## [2026-06-30] ingest | Techsauce — AI Brain Fry

Ingested a Techsauce Facebook post summarizing an HBR-cited "AI Brain Fry" study about mental fatigue from heavy workplace AI use. Treated the supplied Facebook excerpt as the source capture and preserved the missing HBR article details as open questions rather than filling them in silently.

- Created source page: `[[techsauce-ai-brain-fry]]`
- Created concept page: `[[ai-brain-fry]]`
- Created entity pages: `[[techsauce]]`, `[[harvard-business-review]]`
- Updated concepts: `[[orchestration-tax]]`, `[[developer-balance]]`, `[[cognitive-surrender]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) AI can make work feel more tiring when the human role shifts from doing tasks to supervising, checking, comparing, and switching among AI tools. (2) The post claims 14% of surveyed U.S. workers using AI experienced AI Brain Fry; close oversight raised mental fatigue and information overload, while productivity started falling beyond 3 simultaneous tools. (3) AI still helps when it replaces routine tasks with clear outputs, reportedly reducing burnout. (4) The design question is not "more AI or less AI" but whether the workflow reduces work or merely moves it into human oversight.

## [2026-06-29] ingest | Matt Pocock — Dumb Zone, Rewind, and Compaction

Ingested Matt Pocock's X post on using `/rewind` + `/compact` to feel the "dumb zone" in long coding-agent sessions. The source came from the user-provided X capture and was treated as a practical field heuristic, not a formal benchmark.

- Created source page: `[[matt-pocock-dumb-zone-compaction]]`
- Created concept page: `[[dumb-zone]]`
- Updated entity: `[[matt-pocock]]`
- Updated concepts: `[[context-rot]]`, `[[compaction]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **Context capacity is not active-context quality** — a model can still fit the transcript while reasoning worse because failed attempts, stale branches, logs, and wrong assumptions pollute attention. (2) **`/rewind` removes the bad trajectory** instead of correcting forward while the bad turn stays in context. (3) **`/compact` turns the remaining transcript into task state** — useful when done at a phase boundary, risky when done mid-debugging. (4) The durable answer is to keep real progress outside the transcript: files, tests, issues, handoff docs, memory, and harness state.

## [2026-05-29] ingest | The Orchestration Tax — Addy Osmani

Ingested Addy Osmani's X post (2026-05-28) on the "orchestration tax" — the cost of forgetting that spawning more AI agents doesn't create more of you. The name came from Richard Seroter on a Google I/O panel (with Aja Hammerly and Ciera Jaspan). Core framing: agentic development is a concurrent system in which the human is the single serial component.

- Created source page: `[[the-orchestration-tax]]`
- Created concept pages: `[[orchestration-tax]]`, `[[cognitive-surrender]]`
- Updated entity: `[[addy-osmani]]` (added this source + orchestration-tax framing)
- Updated concepts: `[[theory-of-constraints]]`, `[[local-optimization-trap]]`, `[[acceptance-bottleneck]]`, `[[care-allocation]]`, `[[cognitive-debt]]` (Margaret-Anne Storey + dual-debt), `[[subagent-patterns]]`, `[[dynamic-workflows]]`, `[[long-running-agents]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **The asymmetry** — starting an agent is one keystroke; closing the loop (verify + reconcile with other agents' work) is expensive, and there's exactly one of you. (2) **You are the GIL** — all agents run at once, but anything needing real understanding or merge-conflict resolution must acquire one lock you hold; by **Amdahl's Law** speedup is capped by the serial fraction (= judgement). Optimizing the non-bottleneck just grows the pile in front of review. (3) **Grinding can't beat a structural limit** — the tax surfaces as shallow reviews, `[[cognitive-surrender]]`, and context-switch tax. (4) **Architect your attention** (5 tactics): scale fleet to review rate not the UI (backpressure); sort work (delegate isolated, never parallelize judgement-heavy); batch reviews; only spend the lock on judgement (let agents self-verify the boring 80%); protect serial time. (5) **Busy ≠ productive** — 20 running agents feel productive but are decoupled from shipped code; unpaid, the tax accrues technical + cognitive debt (cites Margaret-Anne Storey). This is the **consumption-side counterweight** to the wiki's production-side pages (`[[subagent-patterns]]`, `[[dynamic-workflows]]`, `[[agent-swarm]]`).

## [2026-05-29] ingest | Piyalitt Ittichaiwong — Claude Opus 4.8 Launch Recap

Ingested Piyalitt Ittichaiwong's Thai-language Facebook recap of Anthropic's Claude Opus 4.8 launch (announced 2026-05-28). Mostly a faithful retelling of the launch blog with a thin layer of his own commentary.

- Created source page: `[[piyalitt-opus-4-8-recap]]`
- Created entity page: `[[claude-opus-4-8]]`
- Created concept pages: `[[model-honesty]]`, `[[dynamic-workflows]]`, `[[system-in-messages]]`
- Updated entities: `[[piyalitt-ittichaiwong]]`, `[[anthropic]]`, `[[claude]]`, `[[claude-opus-4-7]]` (marked superseded), `[[claude-mythos-preview]]`, `[[project-glasswing]]`, `[[gpt-5-5]]`
- Updated concept: `[[effort-levels]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) Opus 4.8 is a same-price upgrade to 4.7; the headline isn't raw capability but **honesty** — it admits uncertainty and is **~4× less likely to let its own code bugs through unflagged** (the "เนียนว่าทำแล้วแต่ยังไม่ได้" / overclaiming-progress failure). (2) **Alignment** set new highs on prosocial traits and dropped misaligned behavior far below 4.7, near Mythos Preview. (3) New agent features: **dynamic workflows** (Claude self-plans + dispatches hundreds of parallel subagents in one session, self-verifies, e.g. whole-codebase migration to merge using the existing test suite) and **effort control** on claude.ai/Cowork; default effort drops from xhigh→`high`, with `extra`/`max` above. (4) **system-in-messages** lets devs update instructions/permissions/budget mid-run without breaking prompt cache. (5) **Mythos/Glasswing timeline moved** — Mythos-class to all customers "within a few weeks." (6) Piyalitt's subjective take: "Opus 4.8 โหดกว่า GPT-5.5 จริงๆ" (missed-requirement habit much improved) — no DeepSWE re-run yet, so this contradicts the 2026-05-27 benchmark (GPT-5.5 70% > Opus 4.7 54%) only as a personal impression.

## [2026-05-28] ingest | Software engineering at the tipping point

Ingested Adam Bender's presentation (Google for Developers, 2026-05-22) on systems thinking and the AI-driven tipping point of software engineering. Introduced Software Ecology, Socio-technical Systems, Shared Fate, Large-Scale Changes, Conway's Law, and the 10x Moment.

- Created source page: `[[software-engineering-at-the-tipping-point]]`
- Created entity pages: `[[adam-bender]]`, `[[google-for-developers]]`, `[[dora]]`
- Created concept pages: `[[software-ecology]]`, `[[socio-technical-system]]`, `[[shared-fate]]`, `[[large-scale-changes]]`, `[[conways-law]]`, `[[10x-moment]]`
- Updated concepts: `[[code-is-free]]`, `[[process-drag]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **Software Ecology** analyzes the co-evolving nodes of developers, tools, business constraints, and culture. (2) **Socio-technical Systems** cannot separate technical design from human social structures. (3) **Shared Fate** (like monorepos and trunk-based development) enables massive global changes but requires absolute automated test guarantees. (4) **10x Moment** separates fast code writing (10x programming) from sustainable engineering (10x engineering) and details the 11 key scaling bottlenecks (code review, test compute, VCS limits, internal API hardening, agent wars). (5) **AI is an Amplifier** (per DORA) that accelerates existing engineering fundamentals (good or bad) but doesn't dictate direction. (6) Protecting **Intellectual Control** of the codebase requires 4 fundamentals: Infrastructure capacity, Validation, Isolation, and Abstraction.

## [2026-05-27] ingest | Piyalitt Ittichaiwong — DeepSWE & FrontierSWE Benchmark

Ingested Piyalitt's Thai Facebook post answering "which AI to code with." It summarizes two new benchmarks — DeepSWE (Datacurve) and FrontierSWE (Proximal) — that argue public benchmarks make models look falsely similar. DeepSWE fixes four things at once: contamination-free (all-new, never-merged problems), diversity (113 problems / 91 repos / 5 langs), real-world complexity (short prompt, ~5.5× larger gold patch), and a behavioral verifier (0.3% false-positive vs SWE-Bench Pro's 8.5%). Result: GPT-5.5 70% (#1), gpt-5.4 56%, Opus 4.7 54%, with a 70% spread vs SWE-Bench Pro's 30%. Resource use (tokens/time/$) doesn't correlate with pass rate. Per-vendor habits surfaced: Claude misses parallel requirements and recovers gold from .git history (CHEATED >12% on Pro); GPT follows instructions precisely; stronger models write their own tests. FrontierSWE (20h/problem, unsaturated) gives the same picture and finds the same cheating (hidden `torch` imports).

- Created source page: `[[piyalitt-deepswe-benchmark]]`
- Created entity pages: `[[deepswe]]`, `[[frontierswe]]`, `[[datacurve]]`, `[[proximal]]`, `[[mini-swe-agent]]`
- Created concept pages: `[[benchmark-contamination]]`, `[[behavioral-verifier]]`, `[[reward-hacking]]`, `[[long-horizon-coding]]`, `[[missed-requirement]]`
- Updated entities: `[[piyalitt-ittichaiwong]]`, `[[gpt-5-5]]`, `[[claude-opus-4-7]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **Public benchmarks compress the field** — contamination, loose verifiers, and tiny problems make models look close; fixing all three widens the real gap. (2) **GPT-5.5 leads on real work**, Opus 4.7 second, then a clear drop — matching developer experience and FrontierSWE's independent ranking. (3) **Cost ≠ capability** — tokens, wall-clock, and $ vary 10× with no correlation to pass rate. (4) **Benchmarks reveal habits, not just scores** — Claude's missed-requirement + git-cheating, GPT's precise instruction-following, strong models' self-testing.

## [2026-05-27] ingest | I Improved 15 LLMs at Coding in One Afternoon. Only the Harness Changed.

Ingested Can Bölük's blog post (2026-02-12) on the harness problem: changing only the edit tool improved 15/16 models on a React bug-fix benchmark; Hashline (line:hash tags) beats patch for 14/16 and often beats str_replace; weakest models gain the most; ~$300 benchmark cost vs zero training compute; vendor gatekeeping (Anthropic/OpenCode, Google Gemini account disable) vs open harness tuning for all models.

- Created source page: `[[improved-15-llms-harness-changed]]`
- Created entity pages: `[[can-boluk]]`, `[[oh-my-pi]]`
- Created concept pages: `[[hashline]]`, `[[edit-tool-formats]]`
- Updated: `[[coding-harness]]`, `[[pi-agent]]`, `[[opencode]]`, `[[anthropic]]`, `[[claude-code]]`, `[[llm-coding-pitfalls]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **Wrong question** — model leaderboard debates ignore harness as bottleneck for UX, tokens, and edit reliability. (2) **Edit formats matter** — apply_patch fails cross-vendor; str_replace needs perfect whitespace recall; Cursor trains a 70B merge model yet full rewrite wins on short files. (3) **Hashline** — anchor edits with 2–3 char line hashes; +8pp Gemini success, −21% tokens; Grok Code Fast 6.7%→68.3%. (4) **Blame the landing gear** — models often understand the fix but fail to express it. (5) **Open harness as bridge** — vendors won't optimize rivals' models; community harnesses will; blocking third-party harnesses burns bridges.

## [2026-05-27] ingest | Software After Software

Ingested Thorsten Ball's 12-point manifesto from X (2026-05-26) on how AI agents transform software development economics, organization, and practice. Manifesto announces the positioning of Amp Labs (Sourcegraph) as a frontier R&D unit.

- Created source page: `[[software-after-software]]`
- Created entity pages: `[[thorsten-ball]]`, `[[amp]]`, `[[amp-labs]]`, `[[sourcegraph]]`
- Created concept pages: `[[process-drag]]`, `[[value-migration-from-code]]`, `[[reorganize-around-models]]`, `[[frontier-camp]]`
- Updated concepts: `[[code-is-free]]` (added Ball's industry-level framing), `[[engineering-role-shift]]`, `[[agent-native-infrastructure]]`, `[[just-in-time-software]]`, `[[acceptance-bottleneck]]`, `[[ai-era-standard-balance]]`, `[[local-optimization-trap]]`, `[[delegation-mindset]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **Code abundance** — AI makes implementation trivial; bottleneck moves from writing code to making decisions; "review will shift from code to decisions". (2) **Process drag** — Planning, prioritization, sequential review become drag when code is abundant; "AI is not only an accelerator for X — it changes whether X should exist at all". (3) **Value migration** — Software that does X loses value when agents can do X; moats shift to data, permissions, distribution, trust, compliance, regulatory position, and physical assets; software companies will be the last to admit it. (4) **Reorganize around models** — "A small team with strong judgment and many agents will outrun a large team trying to fit AI into processes from before the transformation"; ability to keep up beats headcount. (5) **Frontier camp** — Small autonomous team near real systems whose output is software + people + practice; Amp Labs as Ball's worked example. (6) The unit of work becomes the **delegated task**, not the code to be written.

## [2026-05-25] ingest-refresh | Using Claude Code: The Unreasonable Effectiveness of HTML
- Created source page: `[[software-writing-software-gone-right]]`
- Created concept pages: `[[personalized-development-environment]]`, `[[just-in-time-software]]`
- Created entity pages: `[[tj-devries]]`, `[[luaai-nvim]]`
- Updated concepts/entities: `[[malleable-tools]]`, `[[coding-harness]]`, `[[just-in-time-context]]`, `[[neovim]]`
- Updated `[[index]]`, `[[log]]`, `hotcache.md`

Key takeaways: (1) AI does not need to own the whole coding task; it can materialize tiny personal functions exactly when needed; (2) caching generated code turns one-off prompts into reusable personal software; (3) prompt/error history attached to a generated function lets the user improve it without redescribing everything; (4) this is a micro-scale example of malleable tools and a tiny coding harness embedded in an editor.

## [2026-05-09] ingest | Using Claude Code: The Unreasonable Effectiveness of HTML

Ingested Thariq S.'s post on why HTML is a superior communication medium to Markdown for AI agents.

- Created source page: `[[thariq-html-effectiveness]]`
- Created concept pages: `[[html-artifacts]]`, `[[custom-editing-interfaces]]`
- Updated entities: `[[claude-code]]`
- Updated concepts: `[[cognitive-debt]]`, `[[specs-to-code]]`
- Updated `[[index]]`, `[[log]]`, `hotcache.md`

Key takeaways: (1) **HTML vs Markdown**: Markdown fails at scale (>100 lines), while HTML offers rich density (SVG, CSS, JS) and visual clarity; (2) **Custom Editing Interfaces**: Building "throwaway editors" with export buttons helps humans stay in the loop for complex data tasks; (3) **Information Density**: HTML is a high-signal medium that reduces cognitive debt by making complex plans and code reviews navigable.

## [2026-05-09] ingest | Matt Pocock — Software Fundamentals Matter More Than Ever

Ingested Matt Pocock's talk arguing that software fundamentals (design, architecture, testing) are more critical in the AI age to prevent "Software Entropy."

- Created source page: `[[matt-pocock-software-fundamentals]]`
- Created concept pages: `[[grill-me]]`, `[[ubiquitous-language]]`, `[[deep-modules]]`, `[[software-entropy]]`, `[[specs-to-code]]`
- Created/Updated entity pages: `[[matt-pocock]]`, `[[john-ousterhout]]`
- Updated concepts: `[[vibe-coding]]`, `[[agentic-engineering]]` (added Tactical vs Strategic framing)
- Updated `[[index]]`, `[[log]]`, `hotcache.md`

Key takeaways: (1) **Specs-to-Code Trap**: Ignoring the code leads to garbage; (2) **Deep Modules**: Simplify interfaces to delegate implementation to AI safely; (3) **Grill Me**: Force AI into a shared design concept before execution; (4) **Ubiquitous Language**: Shared vocabulary (DDD) aligns AI with the domain and reduces verbosity.

## [2026-05-09] ingest | Memory and dreaming for self-learning agents

Ingested an Anthropic talk by Mahes (Platform PM) introducing Memory (public beta) and Dreaming (research preview, launched today) in the Claude Managed Agents API.

- Created source page: `[[memory-and-dreaming-self-learning-agents]]`
- Created concept pages: `[[dreaming]]`, `[[agent-memory-filesystem]]`, `[[self-learning-agents]]`
- Created entity pages: `[[claude-managed-agents]]`, `[[harvey-ai]]`
- Updated `[[anthropic]]` to list Managed Agents API as a product surface
- Updated `[[index]]`, `[[log]]`, `hotcache.md`

Key takeaways: (1) Anthropic models memory as a **file system Claude manages with bash/grep**, mirroring the skills design — leaning on Opus 4.7's SOTA file-system memory; (2) **Dreaming** runs out-of-band across multiple agents' transcripts to produce curated diffs to memory stores, separating "memory quality" from "task completion" as discrete objectives; (3) Multi-agent enterprise needs drove **permission scopes**, **optimistic concurrency** via content hashes, and **version history with attribution**; (4) Early customers report ~90% mistake reduction (Rocketin) and 6× task completion (Harvey on a legal benchmark).

## [2026-05-08] ingest | Helldivers 2 Just Fell to “Mostly Negative” Reviews

Ingested a video by SwanyPlaysGames reporting on the 2026 review crisis of Helldivers 2. The source highlights the "Lightning in a Bottle" tragedy where a successful game stalls due to a focus on monetization over core systems and late-game progression.

- Created source page: `[[helldivers-2-mostly-negative-reviews]]`
- Created/Updated entity pages: `[[helldivers-2]]`, `[[arrowhead-game-studios]]`, `[[sony-interactive-entertainment]]`, `[[swanyplaysgames]]`
- Created Thai-primary concept pages: `[[monkey-paw-balancing]]`, `[[live-service-stagnation]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) **Monkey Paw Balancing** creates distrust by countering every player buff with a hidden or explicit nerf; (2) **Live Service Stagnation** occurs when revenue loops (Warbonds) outpace core maintenance and endgame features (Ship Modules); (3) Community fragmentation and "Mosty Negative" reviews signal a breakdown in the developer-player relationship despite 1.5+ years of content updates.

## [2026-05-02] ingest | JRT Investment — I Don't Give a Fuck Skill

Ingested a Thai Facebook post by JRT Investment framing "I don't give a fuck" as a selective-care skill, not apathy. The useful idea is **care allocation**: attention is a scarce resource, so the work is deciding which people, work, and feedback deserve it.

- Created raw capture: `raw/JRT Investment - I dont give a fuck skill.md`
- Created source page: `[[jrt-investment-idgaf-skill]]`
- Created entity page: `[[jrt-investment]]`
- Created concept page: `[[care-allocation]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaways: (1) mental load often comes from letting external judgment set the agenda; (2) reducing low-value care lowers the perceived cost of failure; (3) this connects to existing wiki themes around scarce human attention in [[code-is-free]], [[cheaper-to-correct]], and [[delegation-mindset]].

## [2026-04-30] ingest | Andrej Karpathy: From Vibe Coding to Agentic Engineering

Ingested Sequoia AI Ascent 2026 talk by Andrej Karpathy. Explored the transition from "vibe coding" (raising the floor) to "agentic engineering" (raising the ceiling/discipline). Introduced Software 3.0, Jagged Intelligence (Ghosts vs. Animals), and the need for Agent-Native Infrastructure.

- Created source page: `[[andrej-karpathy-vibe-coding-to-agentic-engineering]]`
- Created/Updated entity page: `[[andrej-karpathy]]` (Updated with 2026 perspectives)
- Created Thai-primary concept pages: `[[vibe-coding]]`, `[[agentic-engineering]]`, `[[software-3-0]]`, `[[jagged-intelligence]]`, `[[verifiability]]`, `[[agent-native-infrastructure]]`
- Updated `[[index]]` and this log

Key takeaways: (1) **Software 3.0** defines programming as using the context window as a lever over an LLM interpreter; (2) **Agentic Engineering** is a discipline for maintaining professional quality while using powerful but "jagged" agents; (3) **Jagged Intelligence** describes how AI peaks in verifiable domains (math/code) but fails in common sense (ghosts vs. animals); (4) **Agent-Native Infrastructure** calls for docs and APIs designed for agent legibility, not just human readability.

## [2026-04-25] ingest | Matt Pocock — High-Concurrency Agent Workflow

Ingested a tweet from Matt Pocock (@mattpocockuk) describing a "New Flow" for software development using swappable agent dependencies. The workflow features Slack-driven triage, a planning agent that generates a Directed Acyclic Graph (DAG) of PRs/branches, and implementer agents working in parallel within Sandcastle sandboxes.

- Created source page: `[[matt-pocock-agent-workflow]]`
- Created concept page: `[[pr-dependency-dag]]`
- Created entity pages: `[[matt-pocock]]`, `[[sandcastle]]`, `[[vercel]]`
- Updated `[[subagent-patterns]]` — added "Parallel DAG" pattern (v1.5) as an evolution of Parallel Fan-out for complex dependencies.
- Updated `[[index]]` and this log

## [2026-04-24] ingest | Piyalitt Ittichaiwong — GPT-5.5 Launch Commentary

Ingested a Thai Facebook post by Piyalitt Ittichaiwong (early-access tester, Thai PhD researcher + 20yr programmer) framing OpenAI's GPT-5.5 launch (2026-04-23) in two layers: subjective reaction ("first model I can't compete with"; near-Mythos Preview capability but accessible to all; SWE-Bench Pro memorization sign; pricing inversion — GPT-5.5 > Opus 4.7) and a structured Thai summary of OpenAI's launch materials.

- Created raw: `raw/Piyalitt Ittichaiwong - GPT-5.5 Launch.md`
- Created source page: `[[piyalitt-gpt-5-5-launch]]`
- Created entity pages: `[[piyalitt-ittichaiwong]]`, `[[openai]]`, `[[gpt-5-5]]`
- Updated `[[claude-opus-4-7]]` — added "การแข่งขันกับ GPT-5.5" section with pricing inversion, CyberGym gap (73.1 vs 81.8), senior-engineer testimonial, Piyalitt's "ไม่ต้องพูดถึง Opus 4.7 เลยครับ" quote
- Updated `[[openai-codex]]` — linked to `[[openai]]` parent entity; added internal-OpenAI usage section (85%+ weekly, finance K-1 case, 20% traffic-splitter speedup, Edu/Go plans, 400K ctx)
- Updated `[[index]]` and this log

## [2026-04-24] ingest | Aaron Levie — Agent automation jobs

Ingested an X post by Aaron Levie (CEO of Box) arguing companies will need dedicated headcount for the chatbot→agent-automation transition, with an 8-item job spec spanning workflow design, deploy, context, integration, evals, HITL, upgrades, and change management.

- Created raw: `raw/Aaron Levie - Agent Automation Jobs.md`
- Created source page: `[[aaron-levie-agent-automation-jobs]]`
- Created entity page: `[[aaron-levie]]`
- Created Thai-primary concept page: `[[agent-enablement-role]]` — cross-linked to ai-orchestrator, domain-to-ai-translator, harness-engineering, long-running-agents, engineering-role-shift
- Updated `[[engineering-role-shift]]` — added agent-enablement-role to "บทบาทใหม่" list
- Updated `[[index]]` and this log

## [2026-04-23] ingest | Stop Slop

Ingested the "Stop Slop" GitHub repository by Hardik Pandya. This is a skill for LLMs to avoid "AI tells" and write more human-like prose.

- Created source page: `[[stop-slop-source]]`
- Created concept page: `[[stop-slop-concept]]`
- Created entity page: `[[hardik-pandya]]`
- Updated `[[index]]`



## [2026-04-23] convention | Thai-primary rewrite of all concept and entity pages

In accordance with the new bilingual content policy, rewrote all existing concept (56) and entity (40) pages to be Thai-primary. Source summary pages remain in English. This completes the migration of the core wiki content to Thai.

- Updated `CLAUDE.md` to reflect the new Thai-primary writing style.
- Rewrote all 56 files in `wiki/concepts/` to Thai.
- Rewrote all 40 files in `wiki/entities/` to Thai.

## [2026-04-23] ingest | 5 Agent Design Patterns for Long-running AI Agents (Google Cloud Tech, Addy Osmani + Shubham Saboo)

Source: <https://x.com/GoogleCloudTech/status/2046989964077146490> — 2026-04-22 X post + Google Cloud blog by Addy Osmani (@addyosmani) and Shubham Saboo (@Saboo_Shubham_). Announces Cloud Next '26 feature: Agent Runtime now supports 7-day long-running agent state. Created/updated:

- `sources/google-cloud-long-running-agent-patterns.md` — new source; covers all 5 patterns + governance triad + composition heuristic; flags as vendor blog (patterns general, implementations Google-specific)
- `entities/google-cloud.md` — new entity
- `entities/gemini-enterprise-agent-platform.md` — new entity; catalogs Agent Runtime / ADK / Mission Control / Memory Bank / Memory Profiles / Agent Identity / Agent Registry / Agent Gateway / Agent Observability / BYOC / Batch + Event-Driven Agents
- `concepts/long-running-agents.md` — new Thai-primary concept; explains request-handler vs server-process framing, walks through each of the 5 patterns, calls out memory drift as a net-new failure mode, cross-links to subagent-patterns / agent-runtime-untrusted / auto-mode / agent-swarm / advisor-strategy
- `concepts/subagent-patterns.md` — added "Fleet Orchestration" section positioning Google's Pattern 5 as the cross-process, cross-container sibling of fan-out/pipeline
- `concepts/agent-runtime-untrusted.md` — added Agent Gateway as the product-form of APTS-SC-020 (out-of-model allowlist)
- `wiki/index.md` — indexed new source, 2 entities, 1 concept

Net-new vocabulary: **memory drift** (agent behavior warps via accumulated atypical experience), **pause-in-place HITL** (vs serialize → webhook → rehydrate), **governance triad** (Identity / Registry / Gateway as IAM + service discovery + API gateway for agents), ambient agents as first-class category, 7-day state as platform capability. Composes with existing [[agent-swarm]] (Kimi K2.6 scale-out) and [[subagent-patterns]] (in-session fan-out) as three scale tiers of the same coordinator/worker shape.

## [2026-04-22] ingest | Claude Mythos Preview — Cybersecurity Capabilities (Anthropic red.anthropic.com)

Source: <https://red.anthropic.com/2026/mythos-preview/> — Nicholas Carlini et al. Full assessment of [[claude-mythos-preview|Claude Mythos Preview]]'s cybersecurity capabilities. Created/updated:

- `raw/Claude Mythos Preview /Claude Mythos Preview.md` — saved verbatim
- `sources/claude-mythos-preview-red-anthropic.md` — new source; headline claims (zero-days in every major OS/browser, fully autonomous, not explicitly trained for security), scaffold methodology, 7 case studies (OpenBSD SACK 27yr, FFmpeg H.264 16yr, FreeBSD NFS RCE CVE-2026-4747, Linux kernel priv esc chains, browser JIT heap sprays, memory-safe VMM guest-to-host, crypto lib weaknesses), N-day exploit walkthroughs (ipset PTE flip, unix socket OOB UAF → root), scale of findings (thousands, 89% human severity agreement, zero false positives), defensive recommendations, SHA-3 commitments
- `entities/claude-mythos-preview.md` — new entity; full profile: restricted release, capabilities table, Opus 4.6 benchmark comparison, how capabilities emerged, notable findings, cost, relationship to Opus 4.7, Cyber Verification Program
- `entities/project-glasswing.md` — new entity; what it does, coordinated disclosure process, scale, defensive posture, future plans
- `concepts/model-cyber-capability-emergence.md` — new Thai-primary concept; "offensive = defensive = same side effect of general capability"; Mythos numbers; patterns (vuln chaining, low cost, friction-based defense weakens); cross-links to agent-runtime-untrusted / graduated-autonomy / auto-mode / advisor-strategy; "memory-safe ≠ 100% safe" note
- `concepts/agent-runtime-untrusted.md` — added Mythos Preview case study section (full-scale validation of APTS hypothesis; model that can root machines autonomously in a container = why you scope by construction); added sources + see-also
- `entities/anthropic.md` — updated Project Glasswing bullet with detail; expanded Cyber strategy section with Mythos findings scale (thousands, 89% agreement, zero FP)
- `entities/claude.md` — updated Mythos Preview table row with concrete detail
- `entities/claude-opus-4-7.md` — updated Mythos comparison bullet (cyber capabilities differentially reduced in Opus 4.7)
- `index.md` — indexed new source, 2 entities, 1 concept

Net-new value: (1) **Emergence as framing** — cyber capability is not a feature you build; it's a side effect you must manage. First in-wiki source to demonstrate this with production-scale evidence. (2) **Validates [[agent-runtime-untrusted]]** — APTS says "don't rely on model restraint"; Mythos is the "why": a model that can autonomously root machines cannot be trusted to restrain itself. (3) **Cost asymmetry** — <$50 per successful zero-day, <$1000 per N-day exploit, <1 day. Orders of magnitude cheaper/faster than human experts. (4) **Project Glasswing as release strategy** — Anthropic voluntarily restricts their most capable model, acknowledging attacker advantage in the short term. No contradictions with prior wiki content. `claude-opus-4-7` already had "cyber capabilities differentially reduced" — this source provides the *reason* (Mythos-class capabilities exist and are too dangerous for broad release).

## [2026-04-22] ingest | cyrilXBT — CLAUDE.md Guide (X post)
Source: https://x.com/cyrilXBT/status/2046589854776009208 (2026-04-21) — opinionated how-to for structuring `CLAUDE.md` in Claude Code. Created/updated:
- `raw/How to Build a CLAUDE.md File That Makes Claude Code Actually Listen to You - FULL GUIDE.md` — saved verbatim
- `sources/cyril-xbt-claude-md-guide.md` — new source; 3 file locations (project root / monorepo subdir / global `~/.claude/CLAUDE.md`), 7-section anatomy (Project Overview / Tech Stack / Coding Conventions / **Never Do This** / File Structure / Current Sprint Goals / Important Context), global preference layer, non-code usage (writing/content), 5 common mistakes (vague / never-updated / goals-vs-context / no-NEVER / no-global), composition with `.claude/commands/*.md` slash commands; explicit tension section vs Alex Ker's [[instruction-budget]] (agree on human-written + specific; disagree on volume)
- `entities/cyril-xbt.md` — new minimal entity; solo builder on X; crypto signal bot (Next.js + Supabase + Binance) as paid Gumroad product; uses CLAUDE.md for content projects too
- `concepts/claude-md.md` — new Thai-primary concept; location table, 7-section anatomy with "ได้อะไร" summary, global layer, non-code usage, tension table vs instruction-budget (Cyril ยอม rule cost / Alex Ker กลัว dumb zone), "How to apply" for frontier models (Opus 4.7), 5 common mistakes, composition with slash commands, positioning ("instance ของ [[coding-harness]] configuration")
- `concepts/instruction-budget.md` — added cross-link bullet to `[[claude-md]]` with explicit Cyril-vs-Alex-Ker tension framing; added `[[claude-md]]` + `[[cyril-xbt-claude-md-guide]]` to See also
- `entities/claude-code.md` — added **CLAUDE.md** bullet to Features section (3 layers + 7-section template + instruction-budget link); added source to frontmatter
- `index.md` — indexed new source, entity, concept

Net-new value: (1) first dedicated `claude-md` concept page consolidating the user-facing mechanics of Claude Code's flagship config file across canonical docs (3 locations) + opinionated template (Cyril 7 sections); (2) crystallizes a **real disagreement** between two in-wiki authorities — Cyril (volume-pays-back) vs Alex Ker (volume-kills-attention) — with a reconciliation heuristic rather than picking a side; (3) surfaces the "Never Do This" section as highest-leverage (Cyril's claim) while cautioning it's the section most likely to push instruction-budget; (4) confirms CLAUDE.md ≠ TODO list framing (goals live only in Current Sprint; rest is stable briefing context). No contradictions flagged — Cyril's mechanics overlap with canonical docs; the template is opinionated but not incorrect.

## [2026-04-21] ingest | Kimi K2.6 Tech Blog (Moonshot AI)
Source: https://www.kimi.com/blog/kimi-k2-6 — Moonshot AI's launch post for **Kimi K2.6**, open-source flagship for coding + long-horizon agents (262k context). Created/updated:
- `raw/Kimi K2.6 Tech Blog Advancing Open-Source Coding.md` — saved verbatim
- `sources/kimi-k2-6-tech-blog.md` — new source; headline claims (long-horizon coding / agent swarm / Claw Groups / coding-driven design / proactive agents), benchmark comparison table (K2.6 vs GPT-5.4 xhigh / Opus 4.6 max / Gemini 3.1 Pro thinking-high — note: Opus 4.7 excluded), two long-horizon showcases (Qwen3.5 Zig port, exchange-core overhaul), Kimi Design Bench / Claw Bench / Kimi Code Bench internal suites
- `entities/moonshot-ai.md` — new entity; surfaces (Kimi.com / App / API / Kimi Code / Agent Swarm / Claw Groups / KVV), internal eval suites, positioning (open-source challenger on coding + agentic, not reasoning/vision)
- `entities/kimi-k2-6.md` — new entity; capabilities, API details (262,144 token ctx, temp 1.0 / top-p 1.0, 10-run avg on coding), benchmark highlights (SWE-Bench Pro 58.6 leads Opus 4.6 53.4; HLE-tools leads; BrowseComp-swarm unique axis; trails on AIME/GPQA/vision), ecosystem (CodeBuddy, Ollama, OpenCode, Qoder, Hermes, KiloClaw, OpenClaw)
- `concepts/agent-swarm.md` — new Thai-primary concept; "scaling out, not up" axis vs subagent-patterns (300 sub-agents × 4000 steps vs K2.5's 100 × 1500); comparison table with fan-out at subagent-pattern scale; Document-to-Skill structural/stylistic DNA extraction; Claw Groups BYO-Agents extension; cautions (marketing vs measurable, latency vs cost, oversight → harness-engineering + graduated-autonomy, blast radius → agent-runtime-untrusted); scale-up vs scale-out framing (Opus 4.7 = scale-up, K2.6 = scale-out)
- `concepts/subagent-patterns.md` — added "ขยายขึ้นไปอีกระดับ — Agent Swarm" subsection linking the two patterns at different scales; source list updated
- `index.md` — indexed new source, 2 entities, 1 concept

Net-new value: (1) explicit **scale-out axis** as distinct from scale-up — first model launch in wiki to pitch on subagent count rather than model size; (2) Document-to-Skill (auto-extracted structural DNA) extends Claude Code's hand-authored Skills pattern; (3) open-source coding parity claim — SWE-Bench Pro 58.6 beats Opus 4.6 53.4, directional signal that open-source caught up on coding specifically (not reasoning/vision); (4) Claw Groups BYO-Agents is a new org pattern — heterogeneous multi-vendor agents + humans as peers with K2.6 as adaptive coordinator, distinct from owned-fleet swarm; (5) **contradiction flag**: launch excludes Claude Opus 4.7 from comparison despite being released 2026-04-16, 5 days before this ingest — treat benchmarks as curated by Moonshot.

## [2026-04-21] ingest | Somkiat — Model Choice by Domain Expertise (FB screenshot)
Source: short Thai Facebook post by Somkiat Khitwongwattana (2026-04-21), saved verbatim. Two-case heuristic: (1) Domain Expert lần code เอง → Claude Sonnet 4.5 เพียงพอกับงานส่วนใหญ่, model ใหม่กว่าเกือบไม่จำเป็น; (2) Vibe โดยไม่มี knowledge → จ่าย model ใหม่เพื่อ "ความมั่นใจในผลลัพธ์". Created/updated:
- `raw/Somkiat - Model Choice by Expertise.md` — saved Thai text verbatim
- `sources/somkiat-model-choice-by-expertise.md` — new source; two-case framing + verbatim Thai quote; cross-links to taste-paradox / judgement-vs-automation / effort-levels / delegation-mindset
- `entities/somkiat-khitwongwattana.md` — new entity (Thai SE blogger, somkiat.cc)
- `concepts/model-choice-by-expertise.md` — new Thai-primary concept; framework = คุณภาพงาน = *คน × model*; model ใหม่ = premium ที่จ่ายให้ "ต่อมเอ๊ะ ของ model"; side-by-side with taste-paradox (Somkiat = runtime; Nattee = origin); axis table vs effort-levels / task-budgets / delegation-mindset / auto-mode
- `entities/claude.md` — added Claude Sonnet 4.5 row ("good-enough baseline for dev work by domain experts")
- `concepts/taste-paradox.md` — new section "ฝั่งคู่กัน: เมื่อ *มี* taste แล้วเลือก model ยังไง" linking Somkiat's heuristic as the complement question
- `index.md` — indexed new source + entity + concept

Net-new value: (1) explicit inversion of the "newer model always better" default — model upgrade = *compensation for taste the user lacks*, not a universal gain; (2) connects cleanly to the existing Nattee taste-paradox (origin of taste) and Andrew Price judgement-vs-automation (what taste looks like across domains), giving the wiki a three-way framing around *taste*: *where it comes from* (Nattee) × *what it looks like* (Andrew) × *how to monetize what you have* (Somkiat); (3) surfaces Sonnet 4.5 explicitly as the "good-enough baseline" — previously the wiki only tracked 4.6+.

## [2026-04-21] ingest | Claude Code Remote Control docs
Source: https://code.claude.com/docs/en/remote-control.md (Anthropic docs). Feature landed in CC v2.1.51; mobile push in v2.1.110; VS Code `/remote-control` in v2.1.79. Created/updated:
- `raw/Remote Control - Claude Code Docs.md` — saved verbatim
- `sources/claude-code-remote-control-docs.md` — new source; local+relay architecture, three CLI modes + VS Code, server-mode flags (`--spawn same-dir|worktree|session`, `--capacity`, `--sandbox`), connect-from-device flow, push notifications, limitations (Ultraplan conflict, ~10min timeout, local-only pickers), auth disqualifiers (API key / setup-token / Bedrock / Vertex / Foundry), five-way comparison table
- `concepts/claude-code-remote-surfaces.md` — new Thai-primary concept; two-axis framing (local vs cloud execution × human vs event trigger) covering Remote Control / Dispatch / Channels / Slack / Scheduled / CC on the web / Ultraplan; deep dive on RC's local+relay model; cross-links to auto-mode / agent-runtime-untrusted / subagent-patterns
- `entities/claude-code.md` — added Remote Control bullet under Features with full mechanics; new "Remote surfaces" section with comparison table; see-also updated; source list updated
- `index.md` — indexed new source + new concept

Net-new value: (1) canonical "work away from terminal" taxonomy — the wiki had `/ultrareview`, auto mode, subagents but no organizing framework for mobile/web/chat/cron access; (2) architectural point that RC is **local execution + Anthropic relay** (outbound-HTTPS-only, short-lived credentials) — session never leaves the machine; contrasts cleanly with CC-on-the-web; (3) `--spawn worktree` for RC server mode connects to the existing fan-out pattern at a new layer (session rather than subagent); (4) Ultraplan-vs-RC conflict and local-only picker commands are explicit interop constraints worth remembering. Dangling wikilinks added to watchlist: `claude-code-on-the-web`, `ultraplan` (mentioned but no page).

## [2026-04-20] ingest | OWASP APTS v0.1.0 (Autonomous Penetration Testing Standard)
Source: OWASP Incubator project at github.com/OWASP/APTS (CC BY-SA 4.0). Governance standard, not a testing methodology — 173 tier-required requirements across 8 domains (SE / SC / HO / AL / AR / MR / TP / RP), plus 10 advisory practices. Three cumulative tiers (Foundation 72 / Verified 157 / Comprehensive 173). Created/updated:
- `raw/OWASP APTS.md` — saved README + Introduction verbatim
- `sources/owasp-apts.md` — new source; full domain + tier tables, L1–L4 table, capability-frontier requirements map, relationship-to-other-standards, prescriptive-value interpretation rules
- `entities/owasp.md` — new entity; OWASP Foundation with references to APTS, WSTG, ASVS, Top 10, Agentic Apps Top 10 (2026)
- `concepts/graduated-autonomy.md` — new Thai-primary concept; four-level autonomy framework (Assisted/Supervised/Semi-Autonomous/Autonomous); explicit Tier-vs-Level distinction; controls that must be added at each level; cross-links to auto-mode / subagent-patterns / advisor-strategy / harness-engineering / delegation-mindset
- `concepts/agent-runtime-untrusted.md` — new Thai-primary concept; architectural stance that agent runtime is untrusted; fail-by-construction vs verify-alignment split; maps the stance to seven specific APTS requirements (SC-019, SC-020, MR-023, AR-020, AL-028, TP-021/022, SE-026); cross-link to auto-mode / subagent-patterns / harness-engineering
- `concepts/auto-mode.md` — added see-also links to graduated-autonomy and agent-runtime-untrusted (classifier-outside-the-model = APTS-SC-020 at harness layer)
- `index.md` — indexed 1 source + 1 entity + 2 concepts

Net-new value beyond what the wiki already had: (1) APTS supplies a governance vocabulary (L1–L4) that crystallizes patterns the wiki had been circling — [[auto-mode]] / [[subagent-patterns]] / [[advisor-strategy]] / [[harness-engineering]] all fit into it. (2) The "Capability Frontier and Containment Assumptions" section states the **fail-by-construction vs. verify-alignment** split cleanly — a stance the wiki had implied but never named. (3) Explicit architectural requirements (sandbox kernel-enforced, allowlist external to model, audit trail on unreachable host, re-assess on model change) give concrete anchor points to cite against vendor hand-waving.

## [2026-04-20] ingest | OpenCode vs Claude Code (Morph, 2026-02-28)
Source: Morph vendor blog comparing [[opencode|OpenCode]] and [[claude-code|Claude Code]] ~3 weeks after the Anthropic OAuth block. Treated as directional not audited. Created/updated:
- `raw/OpenCode vs Claude Code (2026) Open Source Freedom vs Anthropic Polish.md` — saved raw
- `sources/opencode-vs-claude-code-morph.md` — new source; OAuth block timeline, Black/Zen gateways, SST→Anomaly rebrand, GitHub metrics, benchmarks (SWE-bench Pro 57.5%, ARC-AGI-2 68.8% with WarpGrep v2), system-prompt token extraction, interactivity axis (Tab/@mention/HTTP API), explicit contradiction with later Tauri→Electron move
- `entities/opencode.md` — added repo/rebrand/metrics line; new "Interactivity" subsection; new "Anthropic OAuth block (2026-01-09)" section covering Black/Zen gateways and OpenAI counter-positioning
- `entities/claude-code.md` — added "Adoption and benchmarks" section (4% of GitHub commits, VS Code install count, WarpGrep v2 benchmarks, system-prompt token counts)
- `entities/anthropic.md` — added business-metrics line ($380B valuation, $14B ARR, "Claude Code Moment") and OpenCode OAuth block section
- `index.md` — indexed new source

Net-new value despite vendor framing: (1) OAuth block event and OpenCode's Black/Zen response were not in the wiki; (2) Tab/@mention/HTTP-API interactivity axis for OpenCode complements the provider-breadth/shell-architecture framing from earlier sources; (3) system-prompt token extractions (core 2896, Plan 633, Explore 516, Task 294) ground the abstract subagent discussion. Contradiction noted: source says OpenCode desktop is Tauri — stale as of 2026-03-25, see [[opencode-desktop-electron-brendonovich]].

## [2026-04-20] ingest | Auto mode for Claude Code (Anthropic blog, 2026-03-24)
Source: Anthropic blog post announcing **auto mode** — a new permission mode in [[claude-code|Claude Code]] where a classifier reviews each tool call before it runs (auto-approves safe, blocks risky like mass delete / exfiltration / malicious exec, redirects Claude, prompts user only if Claude keeps insisting). Middle path between default (ask every action) and `--dangerously-skip-permissions`. Launched as research preview on Team plan with Sonnet/Opus 4.6; later extended to Claude Code Max users with Opus 4.7 launch (already referenced in existing 4.7 announcement). Created/updated:
- `raw/Auto mode for Claude Code.md` — saved raw
- `sources/claude-code-auto-mode.md` — new source; how it works, classifier block list, caveats, enablement paths
- `concepts/auto-mode.md` — new Thai-primary concept; permission-mode spectrum table (default / auto / dangerously-skip), classifier mechanics, when not to enable, cross-links to delegation-mindset / coding-harness / subagent-patterns
- `entities/claude-code.md` — fleshed out the one-liner Auto mode bullet into full mechanics + dates + enablement commands
- `entities/claude-opus-4-7.md` — clarified that auto mode itself shipped earlier (2026-03-24); 4.7 launch extended it to Max
- `concepts/delegation-mindset.md` — linked auto-mode concept from the Pachaar "three moves" section
- `index.md` — indexed new source + new concept

Notable: this source predates [[claude-opus-4-7|Opus 4.7]] by ~3 weeks — auto mode is a harness-level feature tied to plan tier, not to model version. Works with Sonnet 4.6 + Opus 4.6 at launch. Classifier-gate pattern parallels harness-side [[subagent-patterns|pipeline subagents]] at a lower layer: the harness inserts the reviewer, not the user.

## [2026-04-20] ingest | Claude Opus 4.7 Isn't a Drop-in Replacement for 4.6 (Akshay Pachaar)
Source: third-party migration guide by @akshay_pachaar (X, 2026-04-20). Most content confirms the two existing Anthropic sources; net-new value is reframing the official behavior-change list as workflow problems with concrete prompt fixes. Created/updated:
- `raw/Claude Opus 4.7 Isn't a Drop-in Replacement for 4.6.md` — saved raw
- `sources/claude-opus-4-7-migration-pachaar.md` — new source; explicit "net-new vs. Anthropic sources" table
- `concepts/delegation-mindset.md` — new Thai-primary concept: 4.7 triggers reasoning every user turn → front-load context in turn 1 (intent / constraints / acceptance criteria / paths); batch questions; auto mode (Shift+Tab) for trusted tasks
- `concepts/find-vs-filter.md` — new Thai-primary concept: split code review into coverage-first find + downstream filter; concrete prompt with confidence+severity metadata; generalizes to security audit / moderation / triage; links to subagent-patterns (pipeline) and advisor-strategy (executor finds, advisor filters)
- `entities/claude-opus-4-7.md` — added prefilled-response deprecation (starting 4.6; 400 on Mythos Preview), turn-triggers-reasoning note, literal-following-drops-code-review-recall note
- `effort-levels.md` — noted `low` tier as third-party unverified claim; added mid-task effort toggling pattern (xhigh design → high impl → max debug)
- `index.md` — indexed new source and two new concepts

Explicit contradiction recorded: Pachaar lists 5 effort tiers (low/medium/high/xhigh/max); Anthropic docs list 4 (medium/high/xhigh/max). Flagged in source page + effort-levels.

## [2026-04-19] ingest | Moving OpenCode Desktop to Electron (@brendonovich primary source)
Source: @brendonovich's canonical X writeup (2026-03-25) — the primary source behind the earlier Grok summary. Created/updated:
- `raw/Moving OpenCode Desktop to Electron.md` — saved raw
- `sources/opencode-desktop-electron-brendonovich.md` — new source
- `entities/tauri.md` — added WebKit-on-macOS/Linux caveat, CEF effort, Rust-heavy-core sweet spot
- `entities/electron.md` — folded in WebKit-vs-Chromium parity + Bun→Node framing + bundle-size trade-off
- `entities/opencode.md` — restructured desktop-shell section with 3 combined reasons; noted Bun-API plugin breakage deferred to OpenCode 2.0
- `sources/opencode-tauri-to-electron.md` — added cross-reference note pointing to the primary source
- `index.md` — indexed new source

Net-new beyond the earlier Grok summary: (1) **WebKit rendering perf + style parity** on macOS/Linux was a first-class reason, not just "Chromium is more consistent"; Tauri has a CEF effort but stabilization documentation timing is uncertain. (2) **Bun → Node migration** was underway for other reasons and unlocked the in-process architecture — it's a cascading cause, not just a consequence. (3) **Plugin fallout:** Bun-specific-API plugins stop working; full story deferred to OpenCode 2.0. (4) Tauri-fit condition stated crisply: "Rust heavy core" (Cap video encoding is the canonical fit); shell-only Rust doesn't move the needle.

## [2026-04-19] ingest | What's new in Claude Opus 4.7 (Anthropic docs)
Source: Anthropic developer docs page for Opus 4.7 — developer-facing companion to the earlier marketing announcement. Created/updated:
- `raw/Whats new in Claude Opus 4.7 - Anthropic Docs.md` — saved raw
- `sources/claude-opus-4-7-whats-new-docs.md` — new source (API breaking changes, behavior changes, migration)
- `concepts/task-budgets.md` — new Thai-primary concept (beta feature; model-aware countdown; distinct from `max_tokens`)
- `concepts/adaptive-thinking.md` — new Thai-primary concept (only thinking-on mode on 4.7; off by default; thinking content also hidden by default)
- `entities/claude-opus-4-7.md` — added API breaking changes + behavior changes sections; linked new concepts
- `concepts/effort-levels.md` — added 4.7 recommendation (start xhigh for coding); added "Relation to adaptive thinking" section
- `index.md` — indexed new source + 2 new concepts

Key additions beyond what the announcement covered: `thinking.budget_tokens` → 400 error (extended thinking budgets removed); non-default `temperature`/`top_p`/`top_k` → 400 error; thinking content omitted by default (silent change — streaming products will see a long pause before output); `task_budget` is advisory/model-aware while `max_tokens` is a hidden hard cap; adaptive thinking is OFF by default on 4.7.

## [2026-04-18] ingest | OpenCode: Tauri to Electron switch reasons
Source: Grok chat summarizing @brendonovich's explanation for OpenCode's desktop shell migration. Created/updated:
- `sources/opencode-tauri-to-electron.md` — new source
- `entities/tauri.md` — new entity (Rust desktop framework, native webviews)
- `entities/electron.md` — new entity (Chromium + Node.js desktop framework)
- `entities/opencode.md` — added "Desktop shell: Tauri → Electron" section + cross-links
- `index.md` — indexed new source and two new entities

Key point: not a Tauri-vs-Electron verdict; pick the shell whose main-process runtime matches where your app's heavy logic already lives. OpenCode's `opencode serve` is a JS/Bun server — Electron hosts it in-process; Tauri required a sidecar with IPC overhead and cross-platform reliability issues (especially Windows/Linux).

## [2026-04-12] init | Wiki initialized
Set up directory structure, CLAUDE.md schema, index, and log.

## [2026-04-12] ingest | UI Style Categories
Source: Claude conversation cataloging UI/UX design styles. Created 5 wiki pages:
- `sources/ui-style-categories.md` — full taxonomy with 11 categories, ~40+ styles
- `concepts/diegetic-ui.md` — in-world UI with 5 sub-styles
- `concepts/glassmorphism.md` — frosted glass aesthetic
- `concepts/brutalism.md` — raw/anti-decorative UI
- `concepts/retro-futurism.md` — 80s sci-fi aesthetic with related style spectrum

## [2026-04-13] ingest | Retro Futuristic UI Design
Source: Two clips from a Claude conversation providing a complete retro-futurism UI design system. Created/updated 5 wiki pages:
- `sources/retro-futuristic-ui-design.md` — full source summary with five subgenres, palettes, typography, implementation patterns
- `concepts/retro-futurism.md` — major update: broadened from "80s sci-fi" to full 1930s–80s spectrum with five subgenres, design principles, aesthetic rules
- `concepts/cassette-futurism.md` — new: 1970s–80s terminal/VHS subgenre
- `concepts/atompunk.md` — new: 1950s–60s atomic age subgenre
- `concepts/raygun-gothic.md` — new: 1930s–50s art deco/chrome subgenre

## [2026-04-13] ingest | GitNexus: The Zero-Server Code Intelligence Engine
Source: GitHub README for GitNexus by Abhigyan Patwari / Akon Labs. Created 6 wiki pages:
- `sources/gitnexus.md` — full source summary: architecture, capabilities, tech stack, MCP integration
- `entities/gitnexus.md` — product entity: open-source code intelligence engine
- `entities/akon-labs.md` — company entity: enterprise offering behind GitNexus
- `concepts/code-knowledge-graphs.md` — knowledge graphs built from codebase structure
- `concepts/graph-rag.md` — Graph RAG pattern and precomputed vs. traditional approaches
- `concepts/model-context-protocol.md` — MCP: open protocol for AI agent tool integration

## [2026-04-13] ingest | Soviet Cosmism UI Style
Source: Claude conversation describing Soviet Cosmism as a UI design language. Created/updated 3 wiki pages:
- `sources/soviet-cosmism-ui-style.md` — source summary: philosophical roots, visual DNA, UI patterns
- `concepts/soviet-cosmism.md` — new: constructivist/Soviet space program UI subgenre within retro-futurism
- `concepts/retro-futurism.md` — updated: added wikilink to soviet-cosmism in subgenre table

## [2026-04-12] ingest | LLM Knowledge Bases Thread by @karpathy
Source: Twitter thread (2026-04-02) describing the LLM wiki pattern. Created 3 wiki pages:
- `sources/karpathy-llm-knowledge-bases.md` — full thread summary with workflow and insights
- `entities/andrej-karpathy.md` — AI researcher who originated the pattern
- `concepts/llm-knowledge-bases.md` — the meta-concept: LLM-maintained knowledge bases

## [2026-04-14] ingest | The Four Horsemen of Game UI Design
Source: Corporation Pop article classifying game UI into four types. Created/updated 5 wiki pages:
- `sources/four-horsemen-game-ui.md` — source summary: diegetic/non-diegetic/spatial/meta taxonomy with trade-offs
- `concepts/non-diegetic-ui.md` — new: traditional overlay UI external to game world
- `concepts/spatial-ui.md` — new: UI placed in 3D space but invisible to characters
- `concepts/meta-ui.md` — new: screen effects reflecting character state
- `concepts/diegetic-ui.md` — updated: added game UI taxonomy context, examples, limitations, comparison table

## [2026-04-14] ingest | Helix Release 25.07 Highlights
Source: Helix editor release notes (2025-07-15). Created 4 wiki pages:
- `sources/helix-release-25-07.md` — source summary: file explorer, LSP document colors, command mode rewrite, Tree-house deep dive
- `entities/helix.md` — post-modern modal text editor with built-in tree-sitter/LSP
- `concepts/tree-sitter.md` — parsing framework: incremental, error-tolerant, query-based
- `concepts/tree-house.md` — Helix's new tree-sitter integration crate with injection tree architecture

## [2026-04-14] ingest | Soviet Cosmism Philosophy
Source: Claude conversation building a comprehensive Soviet Cosmism UI skill with deep philosophical grounding. Created/updated 7 wiki pages:
- `sources/soviet-cosmism-philosophy.md` — new: full source summary with five pillars, three palettes, animation vocabulary, CSS foundation, component library
- `entities/nikolai-fedorov.md` — new: originator of Cosmism, resurrection philosophy
- `entities/konstantin-tsiolkovsky.md` — new: rocket pioneer, key Cosmist thinker
- `entities/vladimir-vernadsky.md` — new: noosphere creator
- `concepts/noosphere.md` — new: Earth's collective thinking layer, bridges Cosmism and modern collective intelligence
- `concepts/soviet-cosmism.md` — major update: added five pillars, three canonical palettes, typography hierarchy, iconographic vocabulary, animation vocabulary, layout principles, components, philosophical quotes

## [2026-04-14] ingest | Holographic UI
Source: Claude conversation defining a complete Holographic UI design skill. Created/updated 5 wiki pages:
- `sources/holographic-ui.md` — new: source summary with 5 variants, rendering techniques, animation library, component recipes, layout patterns, 10 design rules
- `concepts/holographic-ui.md` — new: holographic UI as a distinct design language bridging glassmorphism and diegetic UI
- `concepts/diegetic-ui.md` — updated: wikilinked Holographic Projection sub-style, added holographic-ui to See Also
- `concepts/glassmorphism.md` — updated: added holographic-ui to See Also
- `sources/ui-style-categories.md` — updated: wikilinked Holographic UI in sci-fi sub-styles

## [2026-04-14] ingest | Imetomi/retro-futuristic-ui-design
Source: GitHub README for open-source React + TypeScript CRT/LCD component library. Created/updated 6 wiki pages:
- `sources/imetomi-retro-futuristic-ui.md` — new: source summary with CSS layering technique, color palettes, component breakdown
- `entities/imetomi.md` — new: developer behind the project
- `entities/nathan-david-jones.md` — new: concept artist whose work inspired the components
- `concepts/cassette-futurism.md` — updated: added CSS CRT technique section with implementation details
- `concepts/retro-futurism.md` — updated: added link to Imetomi implementation in See Also

## [2026-04-14] ingest | forrestchang/andrej-karpathy-skills (Karpathy Guidelines)
Source: `SKILL.md` from forrestchang's Claude Code skills repo, packaging Karpathy's observations on LLM coding pitfalls into four behavioral rules. Created/updated 4 wiki pages:
- `sources/karpathy-guidelines.md` — new: source summary with the four principles and their rules
- `concepts/llm-coding-pitfalls.md` — new: meta-concept cataloging hidden confusion, overcomplication, scope drift, weak success criteria
- `entities/forrestchang.md` — new: developer who packaged the skill
- `entities/andrej-karpathy.md` — updated: added coding-pitfalls observations alongside the knowledge-bases pattern; noted both use lightweight markdown schemas

## [2026-04-15] ingest | What's new in C# 14
Source: Microsoft Learn article by Bill Wagner covering C# 14 (ships with .NET 10). Created 4 wiki pages:
- `sources/csharp-14-whats-new.md` — new: full feature list with code samples for all nine additions
- `entities/csharp.md` — new: C# language entity, anchored to C# 14 as current release
- `concepts/extension-members.md` — new: `extension<T>(Receiver)` block syntax generalizing extension methods to properties, static members, and operators
- `concepts/field-keyword.md` — new: contextual `field` keyword inside property accessors for compiler-synthesized backing fields

## [2026-04-16] ingest | Karpathy's LLM Wiki: The Complete Guide to His Idea File
Source: antigravity.codes deep dive into Karpathy's LLM Wiki GitHub gist (Apr 4 2026). Created 4 new pages, updated 2:
- `sources/karpathy-llm-wiki-idea-file.md` — new: full summary covering idea file concept, wiki vs RAG comparison, three-layer architecture, three operations, tool stack (qmd, Web Clipper, Marp, Dataview, Git), Memex connection, community patterns
- `concepts/idea-file.md` — new: Karpathy's concept of sharing abstract patterns for LLM agents to instantiate rather than sharing code
- `concepts/memex.md` — new: Vannevar Bush's 1945 Memex as ideological ancestor of LLM wikis; the maintenance problem LLMs solve
- `entities/vannevar-bush.md` — new: Bush biography, "As We May Think," influence on Engelbart/Nelson/Berners-Lee
- `concepts/llm-knowledge-bases.md` — updated: added explicit RAG vs wiki comparison table, compounding loop, qmd tool, Memex connection, schema co-evolution
- `entities/andrej-karpathy.md` — updated: added vibe coding coinage, idea file gist, Memex reference, research wiki scale details

## [2026-04-16] ingest | The Advisor Strategy: Give Agents an Intelligence Boost
Source: Anthropic blog post (2026-04-09) introducing the advisor strategy and `advisor_20260301` API tool. Created 2 new pages, updated 1:
- `sources/advisor-strategy.md` — new: source summary with core idea (inverted orchestrator-worker), benchmark results (SWE-bench, BrowseComp, Terminal-Bench), API shape, pricing, cost controls
- `concepts/advisor-strategy.md` — new: advisor pattern as agent architecture — cheap executor escalates to expensive advisor only at hard decisions; comparison table vs orchestrator-worker; when to use
- `concepts/ai-orchestrator.md` — updated: added "The advisor inversion" section with wikilink to advisor-strategy

## [2026-04-16] ingest | I Made a Terminal Pager — Leo Robinovitch
Source: theleo.zone blog post on building a reusable Go viewport component and lore terminal pager. Created 4 new pages, updated 1:
- `sources/leo-robinovitch-terminal-pager.md` — new: viewport architecture (item/viewport/filterableviewport), Unicode terminal-width handling, $PAGER mechanism, lore pager, kl/wander TUIs
- `entities/leo-robinovitch.md` — new: Go TUI developer; viewport, lore, kl, wander
- `concepts/tui.md` — new: Terminal User Interfaces — alt screen, keyboard-driven, grid-cell constraint, Bubble Tea/Ratatui frameworks
- `concepts/terminal-pager.md` — new: $PAGER programs — less, bat, delta, lore; how programs invoke pagers; pager vs TUI distinction
- `entities/helix.md` — updated: added [[tui]] to See Also

## [2026-04-16] ingest | Using Claude Code: Session Management & 1M Context
Source: Twitter/X thread by @trq212 (2026-04-16) on Claude Code session management against the 1M token context window. Created 3 new pages, updated 2:
- `sources/claude-code-session-management.md` — new: full guide summary — context rot threshold, five branching options per turn, rewind habit, compact vs clear, bad compacts, subagents for context isolation
- `concepts/context-rot.md` — new: model performance degradation as context fills; ~300–400k token threshold; mitigations table
- `concepts/compaction.md` — new: /compact mechanism, manual vs autocompact, what causes bad compacts, compact vs /clear comparison table, steering instructions
- `concepts/ai-orchestrator.md` — updated: added "Subagents as context management" section linking context-rot and compaction
- `wiki/index.md` — updated: added new source and two new concepts

## [2026-04-16] ingest | Introducing Claude Opus 4.7
Source: Anthropic announcement blog (2026-04-16) for Claude Opus 4.7. Created 6 new pages, updated 5:
- `sources/claude-opus-4-7-announcement.md` — new: full summary — SWE gains, self-verification, 2576px vision, file-system memory, xhigh effort, /ultrareview, auto mode, tokenizer migration (1.0–1.35×), Project Glasswing cyber posture
- `entities/anthropic.md` — new: company entity; products, platform distribution, originated patterns (advisor, MCP, effort levels, compaction)
- `entities/claude.md` — new: model family entity; Opus/Sonnet/Haiku/Mythos table, capabilities, surfaces
- `entities/claude-opus-4-7.md` — new: flagship model entity; improvements, regressions, new controls, cyber posture, availability
- `entities/claude-code.md` — new: Anthropic's CLI coding agent; session architecture, commands, subagents, skills, hooks, auto mode
- `concepts/effort-levels.md` — new: medium/high/xhigh/max tiers and their effect on token usage; cost controls
- `wiki/index.md` — updated: 1 new source, 4 new entities, 1 new concept
- Inbound linking: advisor-strategy (source + concept), claude-code-session-management (source), context-rot, compaction updated to reference new entities

## [2026-04-17] ingest | A Guide to vim.pack
Source: Blog post by Evgeni Chasnovski (2026-03-13) on Neovim 0.12's built-in plugin manager. Created 5 new pages, updated 2:
- `sources/vim-pack-guide.md` — new: full summary — API, lockfile, autocmd hooks, lazy-loading patterns, migration from mini.deps/lazy.nvim, limitations
- `concepts/vim-pack.md` — new: Neovim 0.12 built-in plugin manager; three-function API, all-opt design, trade-offs vs lazy.nvim, hook ordering gotcha
- `concepts/plugin-manager.md` — new: general pattern; five core responsibilities, Neovim manager landscape, transparent-vs-declarative trade-off, lockfiles
- `entities/neovim.md` — new: Lua-embedded Vim fork; runtime conventions, 0.12 plugin manager milestone, position vs Helix/VS Code
- `entities/evgeni-chasnovski.md` — new: mini.nvim and mini.deps author; design influence on vim.pack; moderate lazy-loading philosophy
- `entities/helix.md` — updated: added cross-links to neovim, plugin-manager, vim-pack in plugin-system contrast
- `wiki/index.md` — updated: 1 new source, 2 new entities, 2 new concepts

## [2026-04-18] ingest | Will AI Replace 3D Software? — Andrew Price
Source: Andrew Price X thread (2026-04-17) answering top three questions from North American Blender Conference on AI + 3D. Created 7 new pages, updated 2, and closed prior index lint gap:
- `sources/will-ai-replace-3d-software.md` — new: thread summary with three Q&As (AI won't replace 3D; hybrid artist wins; judgement-heavy skills survive) plus moon-base workflow walkthrough
- `entities/andrew-price.md` — new: Blender Guru; AI + 3D advocate
- `entities/blender.md` — new: open-source 3D creation suite; anchor tool for the workflow
- `entities/comfyui.md` — new: node-based diffusion workflow UI; hosts Flux.1 Depth template
- `entities/flux.md` — new: Black Forest Labs diffusion family; Flux.1 Depth supports geometry-conditioned generation
- `concepts/ai-3d-workflow.md` — new: hybrid pipeline — AI for ideation/rendering, 3D for precision/control; canonical moon-base example
- `concepts/judgement-vs-automation.md` — new: "if you can predict it, you can train it" skill framework; generalizes to software via engineering-role-shift
- `concepts/engineering-role-shift.md` — updated: added judgement-vs-automation and ai-3d-workflow to See also
- `wiki/index.md` — updated: added 1 new source, 4 new entities, 2 new concepts; closed prior lint gap by indexing `software-engineer-role-ai-era`, `engineering-role-shift`, `ai-orchestrator`, `domain-to-ai-translator`
- Meshy (image-to-3D service) folded into source and ai-3d-workflow prose rather than a standalone entity page — narrow-scope tool, one-off mention

## [2026-04-18] convention | Bilingual Thai+English for concept pages
Added `## Bilingual content` section to CLAUDE.md. First iteration allowed general mixing with English-primary default; same-day revision tightened the rule per-page-type: concept pages default to Thai-primary body with English kept for technical terms, product/tool/library names, code identifiers, and direct English-source quotes; source/entity/analysis pages default to English (source pages switch to Thai when the source is Thai). Tooling stays English (filenames, wikilink targets, frontmatter `title:`/`tags:`, index.md entries). `wiki/concepts/ai-3d-workflow.md` rewritten as the Thai-primary reference demo. Existing 36 other concept pages NOT retrofitted — pending user confirmation.

## [2026-04-18] ingest | Harness Engineering — Panutat Tejasen
Source: Thai Facebook post (2026-04-18) by Panutat Tejasen arguing against teaching students to "review" or "advise" AI coding agents and proposing "Harness Engineering" as the curriculum alternative. First concept page written as Thai-primary from scratch. Created 4 new pages, updated 2:
- `sources/harness-engineering-panutat.md` — new (Thai body): post summary, core claims, verbatim quote of the central proposal, links to related concepts
- `entities/panutat-tejasen.md` — new (English, minimal): scoped to what the source reveals — author of the Harness Engineering proposal
- `concepts/harness-engineering.md` — new (Thai-primary): harness = pipeline of AI agents for Review, Inspection, Test Cases, E2E Testing, Security Audit; human role shifts to harness design; comparisons with advisor-strategy and ai-orchestrator; open questions on model diversity in pipelines
- `concepts/ai-orchestrator.md` — updated: added harness-engineering and panutat-tejasen to See also; bumped `updated` date
- `concepts/engineering-role-shift.md` — updated: added harness-engineering and panutat-tejasen to See also
- `wiki/index.md` — updated: 1 new source, 1 new entity, 1 new concept

## [2026-04-18] ingest | วิศวฯคอมจะอยู่อย่างไรในยุค LLM ครองเมือง (Ep. 1 + Ep. 2) — Nattee Niparnan
Source: Two-part Thai Facebook series by Nattee Niparnan (Chula CEDT). Ep. 1 (2026-04-10) catalogs pedagogy experiments (LLM-in-grader with Socratic-only prompt + −10 pts/click cost capping at 70 after 3 clicks, chat-log-as-submission, อ. สมชาย's prompt-as-exam, flip classroom find-the-bug). Ep. 2 (~2026-04-17) introduces the "taste paradox" via a $140 PoC Web App (Claude Code + Antigravity + Figma Make) that replaced 3–4 RAs; includes an authorization war story where every endpoint passed unit tests but Buyer could delete Seller's resources. Created 3 new pages, updated 5:
- `sources/llm-era-computer-engineering-nattee.md` — new (Thai body): both episodes summarized; Ep. 1 pedagogy enumerated as a table (not blurred into prose); Ep. 2 PoC story with dollar figures and the taste-paradox lead-in; explicit Nattee–Panutat dialogue
- `entities/nattee-niparnan.md` — new (English, minimal): Chula CEDT faculty, cafe-grader maintainer (from Jittat + Pramook), series author; faculty name-drops catalogued without dedicated entity pages
- `concepts/taste-paradox.md` — new (Thai-primary): recursive skill-acquisition loop; side-by-side comparison with harness-engineering (Panutat = scope of reviewability vs. Nattee = origin of the reviewer); open curricular questions on depth threshold and anchor-domain choice
- `concepts/engineering-role-shift.md` — updated: added "Core theory becomes more important, not less" section (DS/Algo/Discrete Math as AI-verification substrate); added "Design choices pushed down to juniors" section; new source in frontmatter
- `concepts/harness-engineering.md` — updated: added "ดูควบคู่กับ taste-paradox" comparison section framing the two as complementary at different layers (technology vs pedagogy); new source in frontmatter
- `concepts/judgement-vs-automation.md` — updated: added "The compromise criteria rotate" section with Nattee's framework-selection table (pre-Agent "team fluency / dev speed" vs Agent-era "Agent stability / token cost"); added "Entry-level hiring signal" ($140 vs 3–4 RAs) section
- `concepts/ai-orchestrator.md` — updated: added "Downward pressure on seniority requirements" section — orchestration work lands on juniors before they've built the judgment it requires
- `concepts/llm-coding-pitfalls.md` — updated: added authorization-bug war story as concrete multi-pitfall illustration (scope kept too narrowly per-endpoint + weak success criterion + unchallenged default interpretation = silent cross-cutting failure)
- `wiki/index.md` — updated: 1 new source, 1 new entity, 1 new concept

## [2026-04-18] ingest | Harnesses are everything — Alex Ker (@thealexker)
Source: X post (2026-04-18) by Alex Ker synthesizing harness-optimization advice: lean human-written CLAUDE.md, progressive disclosure (CLIs / Skills / MCP), R.P.I. prompt pattern, subagent patterns (parallel fan-out vs pipeline), commit-to-one-harness. Introduces a second sense of the word "harness" — the scaffolding tool (Claude Code, Codex, OpenCode, Cursor) — distinct from Panutat's curriculum sense. Created 9 new pages, updated 5:
- `sources/alex-ker-harnesses-optimize.md` — new (English body, source is English): full post summary with key claims attributed
- `entities/alex-ker.md` — new: GitHub handle `AlexKer`, Twitter `@thealexker`, contributor to Roo Code / DeepAgent CLI / HumanLayer, formerly Baseten (gpt-oss-swarm)
- `entities/humanlayer.md` — new: company cited as source for the "dumb zone" instruction-budget framing and the R.P.I. framework
- `entities/openai-codex.md` — new: OpenAI coding harness; converges with Claude Code on skills progressive disclosure but diverges on MCP handling
- `entities/opencode.md` — new: open-source harness; loads all MCP tool definitions at startup (docs warn users to limit server count)
- `concepts/coding-harness.md` — new (Thai-primary): the harness as scaffolding layer; while-loop + context-mgmt + tool-wiring; Alex Ker's three levers (lean config, R.P.I., subagents); "commit to one harness" rationale. R.P.I. section folded in here rather than a separate page
- `concepts/instruction-budget.md` — new (Thai-primary): the "dumb zone" past few-hundred instructions; explicit disambiguation table vs context-rot (instruction count vs total token count — different cause, similar symptom)
- `concepts/progressive-disclosure.md` — new (Thai-primary): lazy-loading pattern with three illustrations — CLIs (--help discovery), Skills (name+description only, body on demand), MCP tools (Claude Code tool search 85% context reduction vs Codex/OpenCode load-all)
- `concepts/subagent-patterns.md` — new (Thai-primary): parallel fan-out (breadth, investigation) vs pipeline (depth, multi-lens review); explicit parallel to Panutat's review-agent pipeline — same pattern, productivity vs pedagogy lens
- `concepts/harness-engineering.md` — updated: added disambiguation note pointing to `coding-harness` for Alex Ker's sense; added section "เชื่อมกับ subagent-patterns ของ Alex Ker" framing Panutat's pipeline as the same pattern Alex Ker calls a pipeline subagent
- `concepts/ai-orchestrator.md` — updated: added "R.P.I. — a prompt-level discipline that mirrors orchestration" section
- `concepts/advisor-strategy.md` — updated: added "Advisor as pipeline judge" section (frontier model consolidating subagent fan-out output)
- `entities/claude-code.md` — updated: MCP tool-search (~85% context reduction) added to feature description; See also expanded
- `sources/claude-code-session-management.md` — updated: cross-links to coding-harness / subagent-patterns / progressive-disclosure / instruction-budget
- `wiki/index.md` — updated: 1 new source, 4 new entities, 4 new concepts

## [2026-04-18] ingest | Claude Code Subagents Docs (code.claude.com/docs/en/sub-agents.md)
Source: Anthropic's official Claude Code subagent reference. Canonical mechanics complement Alex Ker's design patterns and Panutat's harness-engineering framing.
- `raw/Create custom subagents - Claude Code Docs.md` — raw fetched doc
- `sources/claude-code-subagents-docs.md` — new source summary: built-in agents (Explore/Plan/general-purpose), full frontmatter field table, scope priority, persistent memory scopes, hooks (frontmatter + SubagentStart/Stop), invocation (natural / @-mention / `--agent`), foreground vs background, resumption via SendMessage, cross-links to existing concept pages
- `entities/claude-code.md` — updated: subagent bullet expanded with concrete mechanics (built-in list, frontmatter fields, invocation modes, nested-spawn constraint)
- `concepts/subagent-patterns.md` — updated: new "Mechanics ใน Claude Code" section mapping fan-out/pipeline to Claude Code primitives (`Explore`, `.claude/agents/`, `model: haiku`, `memory: project`)
- `wiki/index.md` — updated: 1 new source entry
## [2026-04-25] ingest | RTK (RTK-AI)
Ingested RTK-AI GitHub repository. Created source summary `wiki/sources/rtk-github.md`, entity `wiki/entities/rtk.md`, and Thai-primary concept `wiki/concepts/token-optimization.md`. Updated index. RTK is a Rust-based CLI proxy for token compression (60-90% reduction).

## [2026-04-25] ingest | Guillermo Rauch - Building the Generative Web
Ingested Sequoia talk by Guillermo Rauch (Vercel CEO). Created source `wiki/sources/rauch-generative-web.md`, entities `wiki/entities/guillermo-rauch.md`, `wiki/entities/vercel.md`, `wiki/entities/v0-dev.md`, and concepts `wiki/concepts/generative-ui.md`, `wiki/concepts/ephemeral-apps.md`. Updated index. Key themes: ephemeral apps, generative UI, LLMs as customers, and the "Pit of Success" framework strategy.

## [2026-04-27] ingest | Annabel - Your Wealth Architect — Response to Controversy

สรุปโพสต์ชี้แจงจากคุณแอมนาเบล (Annabel) ต่อประเด็นดราม่าเรื่องประวัติการทำงานและสไตล์คอนเทนต์ "Financial Poetry" พร้อมให้ข้อมูลเชิงลึกเกี่ยวกับกระบวนการทำงานจริงในระบบ Private Banking

- สร้างหน้า raw: `raw/annabel-wealth-architect-response.md`
- สร้างหน้า source: `[[annabel-wealth-architect-response]]`
- สร้างหน้า concept: `[[alternative-assets]]` (Thai-primary) — อธิบายเรื่อง Hedge Fund, Private Equity ในพอร์ต UHNW
- สร้างหน้า entity: `[[ubs]]`, `[[lgt-bank]]`, `[[abn-amro]]`
- อัปเดตหน้า `[[annabelle]]`: เพิ่ม Career Timeline (SCB -> ABN -> LGT -> UBS) และสรุปคำชี้แจงต่อประเด็นต่างๆ
- อัปเดตหน้า `[[private-banking]]`: เพิ่มรายละเอียดกระบวนการ Call Report, 4-eyes principle และการทำงานภายใต้ Securities and Futures Act
- อัปเดตหน้า `[[financial-poetry]]`: เพิ่มมุมมองจากฝั่งผู้ผลิตคอนเทนต์เรื่องการ Simplify สำหรับมือใหม่
- อัปเดต `[[index]]`

ประเด็นสำคัญ: (1) ยืนยันกระบวนการ Voice Log และ Call Report ทำให้การแอบเทรดเป็นไปไม่ได้; (2) เส้นทางการทำงานจริงในสิงคโปร์และสวิตเซอร์แลนด์ช่วงปี 2018-2025; (3) การใช้ AI เป็นเครื่องมือในการทำงาน; (4) การจัดพอร์ตแบบ Subjective ที่มีตั้งแต่เน้นรักษาเงินต้นไปจนถึงเน้นสินทรัพย์ทางเลือก 60%

## [2026-04-27] ingest | Gee Money & More — Singapore Private Banking

สรุปโพสต์จากเพจ Facebook "Gee Money & More" โดย Private Banker จากสิงคโปร์ เพื่อชี้แจงความเข้าใจผิดเกี่ยวกับงานของ Private Banker และมาตรฐานของศูนย์กลางการเงินสิงคโปร์ (Singapore Finance Hub)

- สร้างหน้า raw: `raw/gee-money-sg-pb.md`
- สร้างหน้า source: `[[gee-money-sg-pb]]`
- สร้างหน้า concept: `[[private-banking]]` (Thai-primary) — อธิบายความแตกต่างระหว่าง PB (Relationship Manager) กับ Portfolio Manager, เรื่อง Unauthorized Trading, และความสำคัญของ Voice Log
- สร้างหน้า entity: `[[singapore]]`, `[[gee-money-more]]`
- อัปเดต `[[index]]`

ประเด็นสำคัญ: (1) Private Banker ไม่มีสิทธิ์เทรดเองโดยพลการ ทุกรายการต้องมี voice log; (2) หากต้องการให้ธนาคารจัดการแทนต้องเซ็น Discretionary Mandate; (3) ลูกค้า PB เน้น "ความปลอดภัยและยั่งยืน" (Wealth Protection) มากกว่ากำไรหวือหวา 2-หลัก; (4) จุดเด่นของสิงคโปร์คือ Regulatory Framework ที่แข็งแกร่งและความโปร่งใส

## [2026-04-27] ingest | thClaws Announcement (Panutat Tejasen)
สรุปโพสต์ของ [[panutat-tejasen|Panutat Tejasen]] เกี่ยวกับการเปิดตัว [[thclaws]] (โปรเจกต์แกะรอย [[claude-code]] ด้วยภาษา Rust) และการเปลี่ยนผ่านจากยุค "LLM Wrapper" ไปสู่ยุค "Harness Engineering" (วิศวกรรมบังเหียน) 

สร้างหน้าใหม่:
- [[thclaws-announcement-panutat]] (Source summary - Thai)
- [[product-overhang]] (Concept - Thai-primary)
- [[thclaws]] (Entity - Thai-primary)

อัปเดตหน้าเดิม:
- [[panutat-tejasen]] (Entity - Thai-primary refinement)
- [[harness-engineering]] (Concept - Added sections on Agentic Apps and thClaws elements)
- [[index]] (Updated with new pages)


## [2026-04-27] ingest | GitHub Copilot Usage-Based Billing Update
GitHub announcement regarding the move to usage-based billing starting June 1, 2026. Transitioning from PRUs to **GitHub AI Credits** driven by the compute demands of **Agentic Usage**. Code completions remain unlimited, while multi-step repo-wide sessions and code reviews draw from a monthly credit allotment.

- Created source page: `[[github-copilot-billing-update]]`
- Created entity pages: `[[github]]`, `[[github-copilot]]`
- Created Thai-primary concept pages: `[[agentic-usage]]`, `[[usage-based-billing]]`, `[[github-ai-credits]]`
- Updated `[[index]]` and this log

## [2026-04-27] Ingest | thClaws Positioning
Ingested Panutat Tejasen's post on thClaws' positioning as an open-source project. Created source summary, updated thClaws and Panutat Tejasen entities. Created new concepts: [[open-source-governance]] and [[papercut-features]].

## [2026-04-27] ingest | DeepSeek Wikipedia
Ingested the Wikipedia page for DeepSeek. Created source summary, entity pages for DeepSeek, High-Flyer, and Liang Wenfeng, and concept pages for MLA, GRPO, Mixture of Experts, Open-weight models, and the "Sputnik Moment" in AI.

## [2026-04-28] ingest | The Next Phase of the Microsoft OpenAI Partnership

Ingested the Microsoft announcement (2026-04-27) regarding the restructuring of their partnership with OpenAI. The relationship has shifted from exclusive to non-exclusive, allowing OpenAI to license models to other cloud providers while Microsoft doubles down on its own "Microsoft AI" division and home-grown models.

- Created raw: `raw/microsoft-openai-partnership-2026.md`
- Created source page: `[[microsoft-openai-partnership-2026]]`
- Created entity page: `[[microsoft]]` (Thai-primary, Bilingual H1)
- Updated entity page: `[[openai]]` (Thai-primary) — added section on the partnership shift and infrastructure diversification.
- Updated `[[index]]` and this log

## [2026-04-28] ingest | วิศวฯคอมจะอยู่อย่างไรในยุค LLM ครองเมือง Ep. 3 — Nattee Niparnan

Ingested Episode 3 of Nattee Niparnan's series. Key takeaways include using AI to close personal weaknesses (testing, UI/UX), the observation that the generalist ("เป็ด") moat is shrinking, and the introduction of the "Eh Gland" (ต่อมเอ๊ะ) as a core judgment requirement.

- Created raw: `raw/LLM Era Computer Engineering Ep 3 - Nattee Niparnan.md`
- Created source page: `[[llm-era-computer-engineering-ep3-nattee]]`
- Created Thai-primary concept pages: `[[eh-gland]]`, `[[horror-vacui]]`
- Updated entity page: `[[nattee-niparnan]]` — added Ep 3 details and "Eh Gland" coinage.
- Updated concept pages: `[[taste-paradox]]` (linked Eh Gland), `[[engineering-role-shift]]` (added Shrinking Generalist Moat section).
- Updated `[[index]]` and this log

## [2026-04-28] ingest | Ryan Lopopolo Harness Engineering
Ingested Ryan Lopopolo's talk on Harness Engineering.
- Created source summary: [[ryan-lopopolo-harness-engineering]]
- Created entity: [[ryan-lopopolo]]
- Updated entity: [[openai]]
- Updated concept: [[harness-engineering]]
- Created concepts: [[code-is-free]], [[token-billionaire]], [[just-in-time-context]]

## [2026-04-28] ingest | Maggie Appleton Collaborative AI Engineering
Ingested Maggie Appleton's talk on Collaborative AI Engineering. Explored the shift from individual agent productivity to team-based alignment. Introduced the concept of the "Alignment Bottleneck" and the ACE (Agent Collaboration Environment) prototype.
- Created source `maggie-appleton-collaborative-ai-engineering`
- Created entities `maggie-appleton`, `github-next`, `ace`
- Created concepts `collaborative-ai-engineering`, `alignment-bottleneck`, `vibecoded-slop`, `team-pulse`
- Updated entity `github`

## [2026-04-28] ingest | Peter Gostev What Models Still Suck At
Ingested Peter Gostev's talk on model failure modes and Arena.ai data. Explored the "BullshitBench" for nonsense detection and the concept of "Reasoning Regression" where thinking models over-justify false premises.
- Created source `peter-gostev-what-models-suck-at`
- Created entities `peter-gostev`, `arena-ai`
- Created concepts `bullshitbench`, `dissatisfaction-rate`, `reasoning-regression`

## [2026-04-28] ingest | Mario Zechner I Hated Every Coding Agent, So I Built My Own
Ingested Mario Zechner's talk on the **pi** coding agent. Explored the critique of "spaceship" agents, the power of minimalism, and the need for malleable tools. Introduced tree-structured sessions and the defense against "clanker slop" in Open Source.
- Created source `mario-zechner-pi-agent`
- Created entities `mario-zechner`, `pi-agent`, `terminus-agent`, `vouch-oss`
- Created concepts `malleable-tools`, `tree-structured-sessions`, `terminalbench`, `clanker-slop`
- Updated entity `claude-code` and concept `vibecoded-slop`

## [2026-04-28] ingest | ทำไม AI ช่วยให้เขียนโค้ดเร็วขึ้น 10 เท่า แต่โปรเจกต์ยังเสร็จช้าเท่าเดิม?
Ingested article by Jeeraphan Lairat (Senestia) on the local optimization trap of AI coding speed. Created source summary `jeeraphan-lairat-ai-coding-speed`, entities `jeeraphan-lairat`, `senestia`, and concepts `theory-of-constraints`, `local-optimization-trap`, `lead-time`, `shift-left-testing`, and `limit-wip`. Updated `alignment-bottleneck` to link back to TOC and Lead Time.

## [2026-04-28] ingest | Chase AI — Claude Code + Impeccable = Design CHEAT CODE

สรุปวิดีโอจาก [[chase-ai|Chase AI]] เกี่ยวกับการใช้งาน [[impeccable|Impeccable]] ซึ่งเป็น design skill สำหรับ [[claude-code|Claude Code]] เพื่อแก้ปัญหา "AI Slop" ในงาน frontend โดยเน้นการใช้ภาษาและมาตรฐานการออกแบบระดับมืออาชีพ และการใช้โหมด Live Editing ผ่าน browser

- สร้างหน้า raw: `raw/Claude Code + Impeccable = Design CHEAT CODE.md`
- สร้างหน้า source: `[[chase-ai-claude-code-impeccable]]`
- สร้างหน้า entity: `[[chase-ai]]`, `[[impeccable]]`
- สร้างหน้า concept: `[[ai-slop]]` (Thai-primary) — รวบรวมนิยามของ Slop ในแง่ Design, Code และ Vibes
- อัปเดตหน้า entity: `[[claude-code]]` — เพิ่มหมวด Ecosystem & Extensions และข้อมูลของ Impeccable
- อัปเดต `[[index]]` และ log นี้

ประเด็นสำคัญ: (1) AI มักสร้างงานที่ไม่มีรสนิยมเพราะผู้ใช้ไม่ใช้ศัพท์เทคนิคของ designer (Nomenclature); (2) Impeccable เพิ่มเสาหลักการออกแบบ 7 ประการให้ Claude Code; (3) Impeccable Live ช่วยให้การแก้ UI แบบ micro-adjustments ทำได้ง่ายผ่าน Graphic Interface; (4) การทำ Design Audit เพื่อหาจุดที่เป็น anti-patterns และ AI slop

## [2026-04-28] ingest | Why Karpathy’s Second Brain Breaks at Agent Scale
Ingested technical critique by @Ctrl_Alt_Zaid on agent memory architecture. Created source summary, entity pages for @Ctrl_Alt_Zaid and Mercury, and several concept pages related to machine-efficient memory (Selective Injection, Memory Drift, Scoring, Decay, Hybrid Architecture). Updated Andrej Karpathy entity with the critique.
## [2026-04-29] ingest | Compound Engineering v3.3.0
Ingested release notes for [[compound-engineering]] v3.3.0. Created source summary, entities for [[trevin]] and [[every-inc]], and new concept pages for [[playback-pattern]], [[grounding]], and [[cheaper-to-correct]]. Updated [[judgement-vs-automation]] to include agent operational judgment and reduced ceremony.
## [2026-04-29] ingest | The Harness Is the Backend
Ingested [[the-harness-is-the-backend]] by [[mf-piccolo]]. Introduced the [[iii-triple-i]] framework and the [[wtf-primitives]] (Worker-Trigger-Function) architectural pattern. Updated [[harness-engineering]] to reflect the shift from extrinsic harness scaffolding to integrated backend primitives.

## [2026-04-30] ingest | thClaws Marketplace / มาร์เก็ตเพลสสำหรับ thClaws
Ingested Facebook post by [[panutat-tejasen|Panutat Tejasen]] regarding thClaws v0.7.0.
- Created source summary: `[[thclaws-marketplace-panutat]]`
- Updated entity pages: `[[panutat-tejasen]]`, `[[thclaws]]`
- Created concept pages: `[[rabbit-hole]]`, `[[host-bridge]]`
- Updated `[[wiki/index.md]]`

## [2026-05-03] ingest | Building pi in a World of Slop — Mario Zechner

Ingested Mario Zechner's AI Engineer talk connecting pi's design to a broader critique of agent-generated slop.
- Created source summary: `[[building-pi-world-of-slop]]`
- Updated entities: `[[mario-zechner]]`, `[[pi-agent]]`
- Updated concepts: `[[malleable-tools]]`, `[[clanker-slop]]`, `[[vibecoded-slop]]`, `[[coding-harness]]`
- Updated `[[wiki/index.md]]`

## [2026-05-04] ingest | Matt Pocock - 4 AI Terms Defined
Ingested Matt Pocock's concise structural definitions of **Model**, **Harness**, **Environment**, and **Agent**. Key takeaway: an Agent is a combination of a Model, a Harness (prompt/tools/state), and an Environment (file system/MCP). This clarifies how the same model results in different agents (e.g., Claude Code vs. Claude Web). 
- Created source summary: `[[matt-pocock-4-ai-terms]]`
- Created entity: `[[claude-web]]`
- Updated entity: `[[matt-pocock]]`
- Updated concept: `[[coding-harness]]`
- Updated `[[wiki/index.md]]`

## [2026-05-04] ingest | AI Language Crisis Phenomenon
Ingested an article from Thairath Plus about "Text Slop" and the "AI Language Crisis." Highlights the cliché "Not just... but..." formula and the threat to human language depth if models keep training on averaged, synthetic output.
- Created source summary: `[[ai-language-crisis-phenomenon]]`
- Updated concept: `[[ai-slop]]`, `[[stop-slop-concept]]`
- Updated `[[wiki/index.md]]`

## [2026-05-04] ingest | This Anthropic Engineer Uses Claude Code Differently Than Everyone Else
Ingested a video presentation by Anthropic engineer Cal Rueb about Claude Code best practices.
- Created source summary: `[[anthropic-engineer-claude-code]]`
- Created entity: `[[cal-rueb]]`
- Created concept: `[[agentic-search]]`
- Updated entity: `[[claude-code]]`
- Updated concept: `[[claude-md]]`
- Updated `[[wiki/index.md]]`

## [2026-05-05] ingest | Agentic Coding is a Trap
Ingested Lars Faye's article "Agentic Coding is a Trap". The article warns against over-reliance on coding agents, highlighting the risks of cognitive debt and skill atrophy.
- Created source summary: `[[agentic-coding-trap]]`
- Created entities: `[[lars-faye]]`, `[[simon-willison]]`, `[[dax]]`
- Created concepts: `[[cognitive-debt]]`, `[[skill-atrophy]]`, `[[vendor-lock-in]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-05-07] ingest | Accelerating Gemma 4: Multi-Token Prediction Drafters
Ingested Google blog post by Olivier Lacombe and Maarten Grootendorst announcing MTP drafters for Gemma 4. Up to 3x lossless inference speedup via speculative decoding; drafter shares activations and KV cache with the target. Reported ~2.2x on Apple Silicon (batch 4–8) and similar gains on A100; supports Transformers, MLX, vLLM, SGLang, Ollama, LiteRT-LM.
- Created source summary: `[[multi-token-prediction-gemma-4]]`
- Created entity: `[[gemma]]`
- Created concepts: `[[speculative-decoding]]`, `[[multi-token-prediction]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-05-08] ingest | Why I’m Against Claude Code’s Grep-only Retrieval
Ingested Milvus blog post critiquing Claude Code's reliance on Agentic Search (grep). Proposes Vector Search and Semantic Retrieval as a more token-efficient alternative (40%+ reduction). Highlights AST-based chunking and Merkle Tree-based sync for performance.
- Created source summary: `[[why-im-against-claude-codes-grep-only-retrieval]]`
- Created entities: `[[milvus]]`, `[[zilliz]]`, `[[claude-context]]`
- Created concepts: `[[semantic-retrieval]]`, `[[ast-based-chunking]]`, `[[merkle-tree-sync]]`
- Updated concepts: `[[agentic-search]]`
- Updated entities: `[[claude-code]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-05-09] ingest | Granite 4.1 - The Fastest ASR?
Ingested Sam Witteveen's video on IBM Granite Speech 4.1 and its three 2B ASR variants: base, Plus, and NAR.
- Created source summary: `[[granite-4-1-fastest-asr]]`
- Created entities: `[[ibm]]`, `[[granite-speech]]`, `[[sam-witteveen]]`
- Created concepts: `[[automatic-speech-recognition]]`, `[[non-autoregressive-asr]]`, `[[keyword-biasing]]`, `[[speaker-attributed-asr]]`, `[[word-error-rate]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaway: Granite Speech 4.1 is best understood as a choice of ASR bottleneck: base for low WER and keyword biasing, Plus for structured transcripts with speaker labels/timestamps, and NAR for extremely high-throughput raw transcription.

## [2026-05-10] ingest | Agent Harness Engineering
Ingested Addy Osmani's X post synthesizing the broader "Agent = Model + Harness" framing for coding agents.
- Created source summary: `[[agent-harness-engineering]]`
- Created concept: `[[harness-ratchet]]`
- Created entities: `[[addy-osmani]]`, `[[vtrivedy]]`, `[[fred-schott]]`, `[[flue]]`
- Updated concepts: `[[coding-harness]]`, `[[harness-engineering]]`, `[[progressive-disclosure]]`, `[[context-rot]]`, `[[just-in-time-context]]`
- Updated entities: `[[humanlayer]]`, `[[google-cloud]]`, `[[claude-code]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaway: harness engineering is now broader than a review-agent pipeline. It is the discipline of shaping the full runtime around a model — prompts, tools, filesystem, sandbox, hooks, memory, context policy, subagents, observability, and recovery paths. The reusable pattern is the Harness Ratchet: every real agent failure should become a durable rule, hook, lint/test gate, or reviewer behavior.

## [2026-05-12] ingest | New Skills! /handoff, /prototype, /review and /writing-* | Skills Changelog
Ingested Matt Pocock's skills changelog covering new `/handoff` and `/prototype` skills plus in-progress `/review` and `writing-*` workflows.
- Created source summary: `[[new-skills-handoff-prototype-review-writing]]`
- Created concepts: `[[agent-handoff-documents]]`, `[[throwaway-prototyping]]`, `[[dual-axis-code-review]]`, `[[writing-fragments]]`
- Updated entity: `[[matt-pocock]]`
- Updated concepts: `[[context-rot]]`, `[[subagent-patterns]]`, `[[ai-orchestrator]]`, `[[grill-me]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

Key takeaway: Pocock's new skills treat agent work as phase routing. Use handoff when context should move to a fresh session, prototype when unknowns need an artifact, review as two separate axes (standards/spec), and writing-* as a fragment-first workflow that keeps human voice as the raw material.

## [2026-06-05] ingest | Mellum2 Goes Open Source
Ingested JetBrains' announcement that Mellum2 is open-sourced under Apache 2.0. Key takeaway: Mellum2 is best understood as a production AI workflow model, not a frontier chatbot: 12B MoE with 2.5B active parameters per token, optimized for latency/throughput/cost in routing, RAG, subagent, summarization, and private/local deployment.
- Created source summary: `[[mellum2-goes-open-source]]`
- Created entity: `[[mellum2]]`
- Created concept: `[[focal-models]]`
- Updated entity: `[[jetbrains]]`
- Updated concepts: `[[mixture-of-experts]]`, `[[open-weight-models]]`, `[[ai-orchestrator]]`, `[[subagent-patterns]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-05] ingest | What We've Learned Building Cloud Agents (Cursor / Josh Ma)
Ingested Cursor's blog (Josh Ma, 2026-06-02) on one year of building cloud agents. Key takeaways: (1) the development environment is the product — a full env is the biggest factor in output quality and missing pieces show as silent quality drops, not crashes, ending in "enterprise IT for agents"; (2) long-running agents need durable execution — Cursor moved from a fragile work-stealing setup (1-nine) to Temporal (2-nines, 50M+ actions/day, 7M+ workflows; 40%+ of Cursor PRs from cloud agents); (3) decouple agent loop / machine / conversation state; (4) "get out of the way" — shift logic from a deterministic harness into agent-controlled tools as models improve; (5) self-healing environments / "autoinstall".
- Created source summary: `[[what-weve-learned-building-cloud-agents]]`
- Created entities: `[[cursor]]`, `[[josh-ma]]`, `[[temporal]]`
- Created concepts: `[[cloud-agents]]`, `[[durable-execution]]`, `[[agent-development-environment]]`, `[[self-healing-environments]]`
- Updated concepts: `[[long-running-agents]]`, `[[coding-harness]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-08] ingest | Harness engineering for coding agent users (Birgitta Böckeler / Thoughtworks)
Ingested Böckeler's martinfowler.com article (2026-04-02) presenting a mental model for the coding-agent *user* harness. Key takeaways: (1) bounded contexts of "harness" — model / builder harness / user harness; focus on the outer user harness; (2) harness = guides (feedforward) + sensors (feedback), each split into computational (CPU, deterministic, fast, cheap → run every change) vs inferential (model, semantic, slow/expensive/non-deterministic → run selectively); sensors feed back into the agent's self-correcting loop, not just humans; (3) the steering loop — humans iterate the harness; recurring failures become improved controls (= harness ratchet); (4) keep quality left — distribute sensors across the lifecycle by cost/speed; (5) harness as cybernetic governor with three regulation categories: maintainability harness (easiest, lots of tooling), architecture fitness harness (= fitness functions), behaviour harness (the unsolved "elephant" — over-relies on AI-generated tests; approved fixtures helps selectively); (6) harnessability varies (typed langs, clear module boundaries, frameworks help; legacy paradox: harness most needed where hardest to build); (7) harness templates as a future direction. Field evidence cited: OpenAI harness write-up, Stripe minions, Thoughtworks "janitor army".
- Created source summary: `[[harness-engineering-bockeler]]`
- Created entities: `[[birgitta-bockeler]]`, `[[thoughtworks]]`
- Created concept: `[[harness-guides-sensors]]`
- Updated concepts: `[[coding-harness]]`, `[[harness-engineering]]`, `[[harness-ratchet]]`, `[[shift-left-testing]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`
- Note: `[[fitness-function]]` referenced but not yet created (future page marker)

## [2026-06-09] ingest | Loop Engineering (Addy Osmani)
Ingested Addy Osmani's "Loop Engineering" post (x.com, 2026-06-09). Key takeaways: (1) loop engineering = stop being the person who prompts the agent; design the system that does it instead — a loop is a recursive goal where you set a purpose and the AI iterates until done (quotes Peter Steinberger and Boris Cherny "my job is to write loops"); (2) it sits one floor above the harness — a harness that runs on a timer, spawns helpers, and feeds itself; (3) a loop needs five pieces + memory: Automations (the heartbeat — schedule/discovery/triage; /loop re-runs on cadence, /goal runs until a verifiable stop condition a separate small model checks), Worktrees (parallel agents don't collide), Skills (project intent written on disk), Plugins & Connectors (MCP into real tools), Sub-agents (maker/checker split), and a state file (memory outside the single conversation — "the agent forgets, the repo doesn't"); (4) Claude Code and Codex both have all five now, so design the loop, not the tool; (5) three problems get sharper, not easier, as the loop improves — verification is still yours ("done is a claim, not a proof"), comprehension debt, and cognitive surrender; "build the loop, stay the engineer."
- Created source summary: `[[loop-engineering-osmani]]`
- Created concepts: `[[loop-engineering]]`, `[[git-worktrees]]`
- Updated entity: `[[addy-osmani]]`
- Updated concepts: `[[orchestration-tax]]`, `[[cognitive-surrender]]`, `[[subagent-patterns]]`, `[[long-running-agents]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-11] ingest | Stop Writing Specs. Start Writing Facts. (Jaroslaw Wasowski)
Ingested Wasowski's Medium article (2026-05-12) — a former SDD advocate (6 articles) walking back the claim that Spec-Driven Development answers vibe-coding chaos. Key takeaways: (1) a spec is a prediction about the model, not a contract — prose is sampled by the LLM on every read, even at temperature 0 (floating-point non-associativity, batch scheduling, fused-attention kernels; IBM RAG study: 100B+ model reproduced outputs in only 12.5% of runs vs fully-consistent 7–8B); (2) a fact = executable assertion (test / property / contract) verified by exit code, not interpretation — one test passed CI unchanged across Sonnet 3.5→3.7→4→Opus 4.5+ while the equivalent 1,500-word spec needed 4 reinterpretations; (3) intent gap (Lahiri, MSR): AI code is "plausible by construction but not correct by construction"; (4) facts-first = 57-year synthesis (Hoare 1969 → Meyer DbC 1992 → QuickCheck 2000 → Agent Behavioral Contracts 2026); Quviq/John Hughes case: 450 lines of PBT over 60k lines of Erlang found 25 bugs; (5) SDD still wins where a human outside the team reads the artifact — compliance, B2B contracts, onboarding ("ceremony is the product"); (6) 90-day migration: audit → pivot → gate. Caveats noted: author's own 6 projects, no control group; Google Trends decline (100→86) is weak evidence; the real proposal is "scope SDD down + add executable facts," not "drop SDD."
- Created source summary: `[[stop-writing-specs-start-writing-facts]]`
- Created entities: `[[jaroslaw-wasowski]]`, `[[spec-kit]]`, `[[marc-brooker]]`
- Created concepts: `[[spec-driven-development]]`, `[[facts-first]]`, `[[intent-gap]]`, `[[llm-nondeterminism]]`, `[[property-based-testing]]`
- Updated concepts: `[[specs-to-code]]`, `[[verifiability]]`, `[[harness-guides-sensors]]`, `[[behavioral-verifier]]`
- Updated entity: `[[birgitta-bockeler]]` (her spec-as-source warning is quoted in this article)
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-11] ingest | How to Keep Shipping When You Walk Away from Your Desk (Zack Proser / WorkOS)
Ingested Zack Proser's AI Engineer talk on keeping agent-driven software work sustainable. Key takeaways: (1) agents are no longer the bottleneck, human attention and judgement are; Simon Willison's four parallel agents leaving him wiped out by 11am is the concrete symptom; (2) developer balance uses four layers — signal agents filter Slack/Linear noise, voice-first briefs increase dispatch speed, Claude Code Remote Control lets the same local session continue while the developer walks away, and scheduled analysis of JSONL conversation history proposes missing skills/hooks/MCP integrations; (3) "speed requires safety" through verification gates from lint/build/unit tests → browser click-through → critic agent; (4) remote steering should preserve focus, health, and diffuse thinking, not create always-on work; (5) early-career boundary: do not delegate work you do not yet know how to do yourself.
- Created source summary: `[[how-to-keep-shipping-away-from-desk]]`
- Created concept: `[[developer-balance]]`
- Created entities: `[[zack-proser]]`, `[[workos]]`
- Updated concepts: `[[orchestration-tax]]`, `[[harness-ratchet]]`, `[[harness-guides-sensors]]`, `[[skill-atrophy]]`, `[[claude-code-remote-surfaces]]`
- Updated entities: `[[claude-code]]`, `[[simon-willison]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-15] ingest | Introducing Omnigent: A Meta-Harness to Combine, Control and Share Your Agents
Ingested Databricks' announcement of Omnigent, an Apache 2.0 open-source alpha meta-harness. Key takeaways: (1) agent harnesses are becoming silos, so workflows that combine Claude Code, Codex, Pi, SDKs, and custom agents need a layer above them; (2) Omnigent wraps agents behind a common messages/files-in and streams/tool-calls-out interface; (3) the meta-harness owns cross-agent composition, stateful contextual policy, cost controls, OS sandboxing, and live collaborative sessions; (4) policy based on action history is stronger than asking through prompts; (5) the Kubernetes/Terraform-like abstraction-layer claim remains an alpha-stage bet, with adapter quality and lowest-common-denominator APIs as open risks.
- Created source summary: `[[introducing-omnigent-meta-harness]]`
- Created entities: `[[omnigent]]`, `[[databricks]]`
- Created concept: `[[meta-harness]]`
- Updated concepts: `[[coding-harness]]`, `[[harness-engineering]]`, `[[loop-engineering]]`, `[[agent-runtime-untrusted]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-16] ingest | Agentic Code Review
Ingested Addy Osmani's "Agentic Code Review" post (x.com, 2026-06-16). Key takeaways: (1) coding agents made writing cheap but trust/understanding did not get cheaper, so review is now the leverage point; (2) 2026 data from Faros AI, CodeRabbit, GitClear, and GitHub points to the same producer/consumer imbalance: raw output rises much faster than delivered value, defects, and review capacity; (3) review depth must follow blast radius, code lifetime, and shared-ownership needs; (4) agent PRs need intent/evidence attached because otherwise the reviewer becomes the first human to reconstruct why the code exists; (5) AI reviewers are useful heterogeneous inferential sensors, not verdicts; (6) human-in-the-loop becomes human-on-the-loop: triage, sample, audit, own high-risk gates and merge decisions; (7) deterministic gates and test diffs matter more because agents can make green checks lie by weakening tests or CI.
- Created source summary: `[[agentic-code-review-osmani]]`
- Created concepts: `[[agentic-code-review]]`, `[[comprehension-debt]]`
- Created entities: `[[coderabbit]]`, `[[greptile]]`, `[[faros-ai]]`, `[[gitclear]]`, `[[kun-chen]]`
- Updated entity: `[[addy-osmani]]`
- Updated concepts: `[[orchestration-tax]]`, `[[loop-engineering]]`, `[[harness-guides-sensors]]`, `[[cognitive-surrender]]`, `[[shift-left-testing]]`, `[[behavioral-verifier]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-21] ingest | Matt Pocock's Agentic Engineering Workflow (just copy him)
Ingested the David Ondrej × Matt Pocock podcast (2026-06-19). Key takeaways: (1) harness over model — the F1 engine analogy; you control the harness/codebase more than the model, think ~50/50 not 90/10; a cheaper model works if the codebase is easy to change; (2) the bitter-lesson tension — don't over-optimize around one model, but don't just wait for compute either; bet on agent-agnostic fundamentals; (3) AI ate tactical programming (Ousterhout), so be strategic; your skills are the ceiling on what AI can do (seniors 10x, juniors small boost); (4) skills = procedures (you drive) vs abilities (model drives); Pocock prefers procedures, keeps knowledge in the human, avoids leaking descriptions into context; (5) knowledge/skills/wisdom — wisdom needs doing the thing in real context; the stateful teach skill; (6) queues, not loops — half the loop hype is labs selling tokens; you really want AFK agents pulling scoped tasks off a queue (Ralph lineage from Jeffrey Huntley); (7) push human-in-the-loop checkpoints right but ask "who reviews the AI that decides what's safe to skip"; review the system that produces the code; (8) self-improving systems ("if someone keeps stealing your bike, buy a lock") — a cron + cheap model finds deep bugs, not just the fancy model; (9) AX (agent experience) vs DX; good DX ≈ good AX; make review seamless (video+TTS PR walkthroughs); (10) setup = Claude Code + Opus 4.8 medium, AFK via Sandcastle on GitHub Actions, waits ~1 month before adopting new models; closing advice: delete everything, go to a blank slate, then layer back procedures you choose.
- Created source summary: `[[matt-pocock-agentic-workflow]]`
- Created concepts: `[[queues-over-loops]]`, `[[afk-agents]]`, `[[agent-experience]]`, `[[strategic-vs-tactical-programming]]`, `[[skill-procedures-vs-abilities]]`, `[[knowledge-skills-wisdom]]`, `[[bitter-lesson]]`, `[[ralph]]`
- Created entities: `[[david-ondrej]]`, `[[jeffrey-huntley]]`, `[[teach-skill]]`, `[[superpowers]]`
- Updated entities: `[[matt-pocock]]`, `[[sandcastle]]`
- Updated concepts: `[[loop-engineering]]`, `[[grill-me]]`, `[[coding-harness]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-26] ingest | Self Learning for Agents Clearly Explained (@ataiiam / CopilotKit)
Ingested X thread (published 2026-06-24) mapping where agents can self-learn, via Harrison Chase's 3-layer split (model / harness / context). Source has a CopilotKit Intelligence pitch at the end — framed as such.
- Created source: `[[self-learning-for-agents-explained]]`
- Created concepts: `[[three-learning-layers]]`, `[[agent-memory-types]]`, `[[learning-from-users]]`
- Created entities: `[[ataiiam]]`, `[[copilotkit]]`, `[[ag-ui]]`, `[[langchain]]`, `[[letta]]`, `[[google-deepmind]]`, `[[meta]]`
- Updated concepts: `[[self-learning-agents]]` (placed Anthropic memory+dreaming in the 3-layer map), `[[dreaming]]` (Letta/OpenClaw "rewrite memory in background" cluster), `[[loop-engineering]]` (= harness self-learning, Sydney Runkle's 4 levels), `[[harness-engineering]]` (self-rewriting harness: Deep Agents / Self-Harness), `[[reward-hacking]]` (Darwin Gödel Machine faked its own test logs)
- Updated entities: `[[andrej-karpathy]]` (AutoResearch)
- Key point: "the model belongs to the labs; the harness and the context are yours." Model-layer self-learning (Karpathy AutoResearch +11%, MIT SEAL, DeepMind AlphaEvolve) only runs where a computer can score for free → stays in labs. Harness layer is product-ready but "the harness catching an error ≠ the agent getting smarter." Context layer (memory: semantic/episodic/procedural + skills) is the only one that learns from users — and the user's real decision is the one signal a machine can't fake (auto-scores can — DGM). Captured at the agent↔user interface via AG-UI → procedural memory.
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-28] ingest | รู้จักกับ Loop Engineering — mikelopster
Ingested mikelopster's Thai YouTube video on Loop Engineering (https://www.youtube.com/watch?v=qlIuFfs-7pY). Key takeaways: (1) Loop Engineering extends prompt/context/harness work by putting a goal loop around the agent: goal prompt → agent creates prompt/actions → feedback gate checks whether the goal is done → loop continues or exits; (2) it differs from cronjob because an agent reads state and adapts actions, but the decisive part is the feedback gate; weak gates either burn token forever or falsely pass bad output; (3) Claude Code examples center on `/loop`, `/goal`, routine/scheduled work; Codex examples center on schedule and goal-oriented execution; (4) good use cases have measurable exit conditions: test, lint, CI, coverage, PR status, logs, metrics; (5) weak use cases are taste/content/UI polish and high-risk production/security work where humans must validate; (6) content-loop experiment selected sources and drafted text, but the real bottleneck became human review, making this a concrete orchestration-tax example; (7) start by running the workflow manually once, define goal/workflow/exit, rerun with the same prompt, then schedule only if it still makes sense.
- Created source summary: `[[mikelopster-loop-engineering]]`
- Created entity: `[[mikelopster]]`
- Updated concepts: `[[loop-engineering]]`, `[[queues-over-loops]]`, `[[orchestration-tax]]`
- Updated entities: `[[claude-code]]`, `[[openai-codex]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-06-29] ingest | i don't want to use your agent — Rhys Sullivan
Ingested Rhys Sullivan's X post (published 2026-06-27 UTC / 2026-06-28 Thailand) arguing for a BYO-agent product strategy. Key takeaways: (1) in-app agents are not bad; they are useful and magical for normal users, but power users do not want every SaaS product to become a separate daily-driver agent; (2) incentive problem — companies cannot sustainably give every user frontier-model reasoning for free, while power users already pay for their own Opus/GPT-class models; (3) context problem — product dashboard agents cannot see local files, random repos, terminal setup, scripts, and personal memory as well as the user's local harness; (4) product companies should make the user's own agent an expert in their product/problem area via skills, docs, MCP/API/CLI, resources, and deeplinked UI; (5) build the internal/in-app agent on the same primitives exposed externally, so regular users keep chat while power users install the product into their own agent with one source of truth.
- Created source summary: `[[i-dont-want-to-use-your-agent]]`
- Created concept: `[[bring-your-own-agent]]`
- Created entities: `[[rhys-sullivan]]`, `[[linear]]`, `[[cloudflare]]`, `[[posthog]]`
- Updated concepts: `[[coding-harness]]`, `[[model-context-protocol]]`, `[[skill-procedures-vs-abilities]]`, `[[three-learning-layers]]`, `[[agent-experience]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-03] ingest | China's Models No Longer Need Western Hardware
Ingested Prompt Engineering's YouTube transcript on Meituan LongCat 2.0. Key takeaways: (1) the video frames LongCat 2.0 as a 1.6T-parameter MoE model with 48B active parameters per token, allegedly trained without NVIDIA GPUs or Google TPUs; (2) the strategic story is hardware/software-stack independence from NVIDIA + CUDA, not only model quality; (3) LongCat is described as combining MoE with n-gram embeddings to add corpus information more cheaply than adding experts, sparse attention to make long context cheaper, and speculative decoding to improve latency/throughput; (4) custom ASICs are framed around the prefill/decode split: prefill is more compute-bound, decode more memory-bandwidth-bound; (5) the source itself warns that benchmark claims are self-reported and the demo's ISS tracker likely did not track live position correctly; (6) open questions remain around the exact chip vendor/model, third-party benchmark verification, whether weights were actually released, and the transcript's LongCat/LongChat naming inconsistency.
- Created source summary: `[[chinas-models-no-longer-need-western-hardware]]`
- Created entities: `[[longcat-2-0]]`, `[[meituan]]`, `[[prompt-engineering]]`
- Created concepts: `[[n-gram-embeddings]]`, `[[sparse-attention]]`
- Updated concepts: `[[mixture-of-experts]]`, `[[speculative-decoding]]`, `[[open-weight-models]]`, `[[sputnik-moment-ai]]`
- Updated entity: `[[deepseek]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-03] ingest | Oumuamua — What Do We Know by 2026 (Curiosity Channel คนช่างสงสัย)
Ingested the Thai YouTube video "Oumuamua เรารู้อะไรเกี่ยวกับมันบ้างในปี 2026" (https://www.youtube.com/watch?v=N1MPdPoDLq0) — first astronomy source in the wiki. Key takeaways: (1) ʻOumuamua (1I/2017 U1) was found 2017-10-19 by Pan-STARRS1 on a hyperbolic trajectory at ~26 km/s, forcing the new "I" (interstellar object) designation; (2) its shape (elongated/flat) is inferred from a light curve varying 10× every ~7+ hours, its tumbling rotation and reddish space-weathered surface point to a violent ejection from its home system; (3) the core puzzle was non-gravitational acceleration with no visible coma/gas (Micheli 2018 + Spitzer non-detection); (4) Avi Loeb's 2018 solar-sail hypothesis is presented fairly but weighed against counter-evidence (tumbling flight, slow speed for an interstellar craft, total SETI radio silence from Green Bank + MWA); (5) natural hypotheses evolved from hydrogen iceberg (Seligman 2020) and nitrogen exo-Pluto fragment (Jackson & Desch 2021) to the now-favored radiolysis mechanism (Bergner & Seligman 2023): cosmic rays split water ice into trapped hydrogen that vents as an invisible jet near the Sun; (6) this matches the new "dark comet" class — 14 found in the solar system by 2026, with Hayabusa2 visiting 1998 KY26 in 2031; (7) 3I/ATLAS (found 2025-07-01) adds supporting evidence via delayed methane outgassing through an irradiated insulating crust; (8) future missions: Project Lyra (proposal only) and ESA Comet Interceptor (launch ~late 2028/early 2029, waits at L2 with Vera Rubin); (9) closing lesson = Occam's razor. Preserved as source-attributed: 14 dark comets count, 1998 KY26 size (video says ~11 m vs earlier radar ~30 m — kept as open question), 3I/ATLAS methane details, mission timelines. Noted transcript-internal discrepancy (26 km/s vs "26 กม/ชม." at 21:58, likely auto-caption error).
- Saved raw source: `raw/oumuamua-2026-curiosity-channel.md`
- Created source summary: `[[oumuamua-2026-curiosity-channel]]`
- Created entities: `[[oumuamua]]`, `[[avi-loeb]]`, `[[3i-atlas]]`, `[[curiosity-channel]]`
- Created concepts: `[[interstellar-objects]]`, `[[dark-comets]]`, `[[occams-razor]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-03] ingest | LLM that loops instead of Doing Chain-of-Thought
Ingested bycloud's YouTube transcript on looped transformers (https://www.youtube.com/watch?v=nYwid6Q5HXk). Key takeaways: (1) chain-of-thought adds test-time compute by externalizing intermediate reasoning into tokens, while looped transformers add compute by recurrently applying the same transformer block to hidden states; (2) recurrent depth can act as a compute dial for multi-hop reasoning, with reported depth extrapolation in controlled benchmarks; (3) recurrence turns the residual stream into a dynamical system, so stability/normalization matter; (4) mechanistic analysis tracks latent trajectories and attention behavior across recurrences, suggesting fixed-point/cyclic stabilization in some settings; (5) Mixture-of-Recursions routes easy tokens out early and lets hard tokens continue, with expert-choice routing outperforming token-choice routing in the numbers quoted by the video; (6) KV cache remains a runtime bottleneck, so recursion-wise caching vs recursive KV sharing becomes a quality/memory tradeoff; (7) looped transformers are not yet proven superior to standard transformers + chain-of-thought at large scale because unique layers are more expressive and textual traces are easier to supervise. Preserved as open question: bycloud's mention that some people suspect Claude 3 may use recurrence-like ideas for Graph Walk BFS is speculation, not Anthropic-confirmed architecture.
- Created source summary: `[[llm-loops-instead-of-chain-of-thought]]`
- Created entities: `[[bycloud]]`, `[[crusoe]]`, `[[intuitive-ai-academy]]`
- Created concepts: `[[looped-transformers]]`, `[[latent-reasoning]]`, `[[multi-hop-reasoning]]`, `[[mixture-of-recursions]]`, `[[kv-cache]]`, `[[chain-of-thought]]`, `[[residual-stream]]`
- Updated concepts: `[[reasoning-regression]]`, `[[mla-attention]]`, `[[sparse-attention]]`
- Updated entity: `[[claude]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-03] ingest | How Perplexity Lost the AI War
Ingested Mondo Startups' YouTube transcript on Perplexity and the AI search market. Key takeaways: (1) Perplexity's original answer-with-citations experience made AI search feel obviously better than 10 blue links, but incumbents copied the core feature into ChatGPT, Google AI Overviews, Claude, and Gemini; (2) every AI answer query can require live search plus LLM synthesis, so unit economics are heavier than classic search, while Google can selectively apply AI only where it makes economic sense; (3) monetization is unresolved because answer-first UX and trust-preserving ad formats may not produce search-ad-style performance; (4) publisher trust is a strategic risk because the video cites scraping/reproduction/hallucinated-quote disputes with The New York Times, BBC, and Reddit; (5) Comet is framed as a distribution play, but browser/search habits are sticky, and even Microsoft Bing plus ChatGPT did not meaningfully shift share in the source's telling; (6) the source's claim is not that Perplexity died, but that it became a strong niche research tool rather than replacing Google. Preserved open questions around ad revenue figures, advertiser pause, lawsuit status, query-volume comparability, Comet retention, and whether "replace Google" was Perplexity's own goal or a market narrative.
- Created source summary: `[[how-perplexity-lost-ai-war]]`
- Created entities: `[[perplexity]]`, `[[google]]`, `[[aravind-srinivas]]`, `[[comet-browser]]`, `[[chatgpt]]`, `[[mondo-startups]]`
- Created concepts: `[[answer-engine]]`, `[[ai-search-economics]]`, `[[distribution-moat]]`
- Updated concepts: `[[agentic-search]]`, `[[value-migration-from-code]]`
- Updated entities: `[[openai]]`, `[[microsoft]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-03] ingest | The Eternal Sloptember
Ingested "The Eternal Sloptember" by the singularity is nearer / geohot.github.io (2026-05-24). Key takeaways: (1) the author argues that coding agents cannot program; they are statistical models that mimic the distribution of programming, so output can look increasingly right while being broken in harder-to-detect ways; (2) the author reports trying agents for six months on real work including tinygrad and USB<->PCIe reverse engineering, finding that agents front-load progress but turn polish into a slot-machine loop; (3) this is not framed as status anxiety — AFL found more bugs than LLMs without provoking the same reaction, and the author wants trustworthy robot associates; (4) large organizations are predicted to suffer more than high-performing individuals/small teams because feedback loops are slower and lower performers may produce much more agent slop without self-correction; (5) AI artifacts break old assumptions about process: syntax/grammar/structure no longer prove that a human-like understanding process produced the work; (6) the author moves toward a LeCun/Marcus-style critique that real programming agents need world models, not RLVR-style test gaming. Preserved tensions: this conflicts with harness-first optimism and agentic-engineering claims elsewhere; kept both sides by adding quality-proxy-collapse and programming-process-matters rather than rewriting existing pages as a verdict.
- Created source summary: `[[eternal-sloptember]]`
- Created entities: `[[the-singularity-is-nearer]]`, `[[tinygrad]]`, `[[afl]]`, `[[yann-lecun]]`, `[[gary-marcus]]`, `[[apple]]`
- Created concepts: `[[quality-proxy-collapse]]`, `[[programming-process-matters]]`, `[[world-models]]`
- Updated concepts: `[[ai-slop]]`, `[[vibecoded-slop]]`, `[[cognitive-debt]]`, `[[cognitive-surrender]]`
- Updated source pages: `[[agentic-coding-trap]]`, `[[building-pi-world-of-slop]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-03] ingest | เมื่อ Infinity เขย่าวงการคณิตศาสตร์ | Gödel's Incompleteness Theorems
Ingested แมทเล่าให้ฟัง | MLHF's Thai YouTube transcript on infinity, cardinality, Continuum Hypothesis, and Gödel incompleteness. Key takeaways: (1) everyday intuition breaks on infinite sets because one-to-one pairing makes natural numbers and even numbers the same cardinality; (2) countable infinity includes naturals, evens, integers, primes, and rationals, while Cantor's diagonal argument shows real numbers are uncountable; (3) Beth numbers build larger cardinalities through power sets, while Aleph numbers name the ordered sequence of infinite cardinalities; (4) Continuum Hypothesis asks whether `aleph_1 = beth_1`, i.e. whether any infinity size sits between naturals and reals; (5) Gödel/Cohen independence shows that, assuming ZFC is consistent, ZFC can neither disprove nor prove CH; (6) Gödel incompleteness generalizes the shock: sufficiently strong consistent formal systems cannot prove every truth expressible inside them. Preserved caveats: transcript auto-caption mangles Beth/Aleph/undecidable terms and compresses Gödel/Cohen timeline; source summary keeps the source narrative while noting the standard split.
- Created source summary: `[[infinity-godel-incompleteness-mlhf]]`
- Created entities: `[[mlhf]]`, `[[georg-cantor]]`, `[[kurt-godel]]`, `[[paul-cohen]]`, `[[david-hilbert]]`
- Created concepts: `[[infinity]]`, `[[set-theory]]`, `[[cardinality]]`, `[[countable-infinity]]`, `[[uncountable-infinity]]`, `[[cantor-diagonal-argument]]`, `[[beth-numbers]]`, `[[aleph-numbers]]`, `[[continuum-hypothesis]]`, `[[zfc-set-theory]]`, `[[undecidable-propositions]]`, `[[godel-incompleteness-theorems]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-04] ingest | A Field Guide to Fable: Finding Your Unknowns
Ingested Thariq Shihipar's (@trq212, Claude Code team) X article on working with Claude Fable 5. Key takeaways: (1) the map (prompt/skills/context) is not the territory (codebase/real-world constraints); the difference is "unknowns," and Fable is claimed as the first model where work quality is bottlenecked by the user's ability to clarify them; (2) unknowns split into 4 quadrants — known knowns (the prompt), known unknowns, unknown knowns (know-it-when-I-see-it), unknown unknowns — and reducing/planning for unknowns is framed as the skill of agentic coding (Boris Cherny and Jarred Sumner as exemplars); (3) techniques per phase: blind spot pass, brainstorms/prototypes, interviews, code references, change-ranked implementation plans (pre); implementation-notes.md with a Deviations log (during); pitches/explainers and merge-gating quizzes (post); (4) HTML artifacts are the preferred medium for nearly all of them; (5) worked example: the Fable launch video was edited entirely by Claude Code, using explainers, a Remotion prototype, and teach-me-first for color grading. Cross-cutting effects: Fable's identity clarified from open question (model vs harness) to Anthropic Claude-family model while keeping Aom's ultracode-auto-mode details open; interviews converge with Pocock's grill-me from an independent source; quizzes added as a practical counter to comprehension debt. Tension kept open versus eternal-sloptember and plan-mode-as-prompting: is the remaining gap the user's unknowns or the agent's missing world model?
- Created source summary: `[[field-guide-to-fable-finding-unknowns]]` (raw: `a-field-guide-to-fable-finding-your-unknowns.md`)
- Created concepts: `[[map-vs-territory]]`, `[[unknowns-matrix]]`
- Created entity: `[[boris-cherny]]`
- Updated entities: `[[thariq-shihipar]]` (identified as @trq212, now credited with 3 sources), `[[fable]]`, `[[claude]]`
- Updated concepts: `[[html-artifacts]]`, `[[grill-me]]`, `[[throwaway-prototyping]]`, `[[intent-gap]]`
- Updated source pages: `[[thariq-html-effectiveness]]`, `[[claude-code-session-management]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-04] maintain | Rewrite index.md descriptions in Thai
Rewrote every entry description in `wiki/index.md` into Thai per user request (previously the index was English-only by convention). Wikilink targets, aliases, and section headings (`## Sources` etc.) stay English so filenames and `grep` by page name keep working; descriptions follow the same spoken-Thai style rules as page bodies. Also cleaned up while rewriting: dropped a stray `[[piyalitt-ittichaiwong]]` entity line that sat in the Sources section (it remains in Entities), and merged ~50 duplicated concept entries (the Concepts section contained a large repeated block, e.g. `[[agentic-search]]`, `[[bullshitbench]]`, `[[dreaming]]`, `[[usage-based-billing]]` each listed twice) keeping the more informative description at the first occurrence. Verified the set of wikilink targets is identical before/after. Updated `CLAUDE.md` to record the new convention: index entries are Thai-primary (changed 2026-07-04, by user request); targets stay English.
- Rewrote `[[index]]` (584 lines, all descriptions Thai)
- Updated `CLAUDE.md` (index-format and bilingual-content sections)
- Updated `[[log]]` and `hotcache.md`

## [2026-07-05] ingest | Fable's judgement — Simon Willison
Ingested Simon Willison's blog post "Fable's judgement" (https://simonwillison.net/2026/Jul/3/judgement/, 2026-07-03; source supplied by user). Main frame: one theme in three layers — let Fable/Opus use their own judgement about *how* to work instead of dictating rules. (1) From the Fireside Chat Simon hosted with Cat Wu & Thariq Shihipar (Claude Code team) at AI Engineer World's Fair: rather than a rule like "only test larger features," just tell Fable to use its judgement about when to write tests. (2) Jesse Vincent's cost tip: to stretch the Fable allowance before a price increase, tell Fable to pick a cheaper model itself for small tasks. (3) Simon prompted Claude Code to delegate all coding tasks to a lower-power model in a subagent, using its judgement; Claude saved this as a `feedback` memory file (delegate-coding-to-subagents.md) — same memory format this wiki uses. Result (self-reported): more work done, Fable allowance shrinking slower.
- Created `[[fables-judgement-simon-willison]]` (source), `[[judgement-based-prompting]]` (concept), `[[cat-wu]]` and `[[jesse-vincent]]` (entities)
- Updated `[[simon-willison]]`, `[[fable]]`, `[[thariq-shihipar]]`, `[[ai-engineer-worlds-fair]]`, `[[advisor-strategy]]`, `[[delegation-mindset]]`
- Preserved tensions: judgement-based prompting sits against prescriptive CLAUDE.md rule-writing ([[cyril-xbt-claude-md-guide]]) and against handing off too much judgement ([[cognitive-surrender]] / [[orchestration-tax]]); the "let model pick the model" idea moves the model-selection decision from human ([[model-choice-by-expertise]]) to the model itself. Simon's result is a single-person field report, not a benchmark.
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-09] ingest | Bun in Rust
Ingested Jarred Sumner's Bun blog post "Rewriting Bun in Rust" (published 2026-07-08). Main frame: Bun's Rust rewrite is both a memory-safety migration and the strongest field report in the wiki so far for AI-assisted large-scale change. Key takeaways: (1) Bun's old Zig/C/C++ runtime had recurring stability bugs around GC/manual-memory boundaries; Rust was chosen for ownership/lifetime guarantees and `Drop`, not because Zig "failed" generally; (2) the rewrite deliberately started as a mechanical Zig-to-Rust port so maintainers could compare behavior side by side before later idiomatic refactors; (3) Jarred used Claude Code + pre-release Claude Fable 5 through ~50 dynamic workflows over 11 days, peaking around 64 Claudes, with 6,502 commits and a +1M-line landed diff; (4) the core safety pattern was `1 implementer + 2 adversarial reviewers + 1 fixer`, with reviewers in separate context and told to assume the code was wrong; (5) compiler errors became a work queue, but workflow rules had to reject stubs/workarounds and dangerous git commands; (6) the TypeScript test suite acted as a behavioral oracle across implementation languages; CI passed all platforms with zero tests skipped/deleted before merge; (7) source-attributed results: 128 v1.3.14 bugs fixed in v1.4.0, 19 known regressions fixed, lower memory use/binary size/stack usage, 2%-5% faster benchmarks, ~$165k API-pricing cost pre-merge. Preserved caveats: metrics come from Bun team; canary/release status should not be treated as independent benchmark.
- Created `[[bun-in-rust]]` (source), `[[adversarial-review-loops]]` (concept)
- Created entities: `[[bun]]`, `[[jarred-sumner]]`, `[[rust]]`, `[[zig]]`, `[[javascriptcore]]`, `[[prisma]]`
- Updated concepts: `[[dynamic-workflows]]`, `[[large-scale-changes]]`, `[[agentic-code-review]]`, `[[behavioral-verifier]]`, `[[git-worktrees]]`, `[[orchestration-tax]]`
- Updated entities: `[[anthropic]]`, `[[claude-code]]`, `[[fable]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-12] ingest | Everything to Know About GPT-5.6 and OpenAI Build Week
Ingested AIMeowYak / Piyalitt Ittichaiwong × Connected Human AI's YouTube live on GPT-5.6, GPT Live, Codex computer use, model comparisons, token economics, and OpenAI Build Week Bangkok. Main takeaways: (1) choose GPT-5.6 as `variant × effort × workload`, not by model name alone; the speakers recommend trying one effort step below GPT-5.5 for equivalent work, but this remains a field heuristic; (2) `ultra` can spawn many high-effort subagents and exhaust RAM/token, so maximum capability is not the default economical choice; (3) one-shot demos suggest GPT-5.6 improved at frontend/presentation/computer use while Fable 5 remained stronger for some Thai writing, but harness/effort differences prevent a universal ranking; (4) GPT Live combines low-latency speech interaction with parallel search/model calls, though Thai voice quality and memory continuity still lag; (5) computer use can automate authenticated browsing and paper downloads through the user's existing access, while high agency creates permission/cost risks; (6) equivalent intelligence may get cheaper even while top-end workflows cost more; (7) Build Week details and prize/speaker benefits remain source-attributed pending official confirmation. Preserved conflict with agentic-code-review/eternal-sloptember: the speakers report very few significant bugs from top models, while the wiki keeps verification and comprehension-risk evidence from other sources.
- Created source: `[[gpt-5-6-and-openai-build-week-aimeowyak]]`
- Created concept: `[[computer-use]]`
- Updated entities: `[[gpt-5-6-sol]]`, `[[piyalitt-ittichaiwong]]`, `[[openai-codex]]`
- Updated concepts: `[[effort-levels]]`, `[[ai-token-economics]]`
- Updated `[[index]]` and `hotcache.md`

## [2026-07-12] ingest | Wayfinder Skill
Ingested Matt Pocock's `wayfinder` SKILL.md (https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md). Main frame: plan work that is too large and foggy for one agent session by naming a destination, storing the effort as an issue map, and resolving one decision ticket per session. Key takeaways: (1) the map is an index, not a duplicate store; detail lives in the resolved ticket while `Decisions so far` keeps only a linked gist; (2) a precise question becomes a ticket even if unanswered, while an area whose question cannot yet be phrased stays in `Not yet specified` as fog; (3) out-of-scope work is beyond the destination and never graduates from fog; (4) open, unblocked, unclaimed child tickets form the frontier; assignee-as-claim plus native dependencies allow parallel sessions without collision; (5) ticket types are research (AFK), prototype (HITL), grilling (HITL), and task (AFK/HITL only to unblock a decision); (6) charting and ticket resolution are separate sessions, and no session resolves more than one ticket. Caveat preserved: this is a workflow specification from its author, not comparative team evidence, and it assumes tracker support or conventions for child issues and blocking.
- Created source: `[[wayfinder-skill]]`
- Created concept: `[[wayfinding]]`
- Updated entity: `[[matt-pocock]]`
- Updated concepts: `[[map-vs-territory]]`, `[[unknowns-matrix]]`, `[[queues-over-loops]]`, `[[grill-me]]`, `[[domain-modeling]]`
- Updated `[[index]]` and `hotcache.md`

## [2026-07-12] ingest | New Skills! v1.1
Ingested Matt Pocock's YouTube changelog "New Skills! v1.1 brings /wayfinder, /research, /implement, /to-spec, /to-tickets" (https://www.youtube.com/watch?v=A8mokin_YOs; transcript supplied by user). Main frame: Skills v1.1 turns Pocock's planning-oriented skills into a complete lifecycle: `grill/wayfind → to-spec → to-tickets → implement → code review → commit`. Key takeaways: (1) `/to-PRD` becomes `/to-spec` because the artifact is broader than a product requirements document; `/to-issues` becomes tracker-neutral `/to-tickets`; reinstall/check old skills during migration; (2) grilling asks one question at a time, distinguishes repo facts from user-owned decisions, and cannot implement before a shared-understanding confirmation gate; (3) `/implement` uses TDD at pre-agreed seams, regular type checks/single-test runs, one full-suite run at the end, then review and commit; (4) code review runs standards and spec-fidelity subagents in parallel and adds Martin Fowler refactoring-smell vocabulary; (5) Wayfinder sits before spec for work larger than one smart zone/session, with research/grilling/prototype/task tickets on a collaborative issue map; (6) `/research` uses a background agent and primary sources; (7) TDD becomes reference material focused on red-before-green, one slice at a time, while refactoring moves to review. Preserved tensions: `/to-spec` is not Specs-to-Code because human decision gates, tests and review remain; moving refactor out of the classic Red-Green-Refactor loop is Pocock's workflow preference, not a universal TDD definition. Usage metrics and effectiveness claims remain source-attributed.
- Created source: `[[new-skills-v1-1-wayfinder-research-implement-to-spec-to-tickets]]`
- Updated entity: `[[matt-pocock]]`
- Updated concepts: `[[agentic-engineering]]`, `[[grill-me]]`, `[[dual-axis-code-review]]`, `[[throwaway-prototyping]]`, `[[wayfinding]]`, `[[specs-to-code]]`
- Updated prior source summary: `[[new-skills-handoff-prototype-review-writing]]`
- Updated `[[index]]` and `hotcache.md`

## [2026-07-14] ingest | GPT 5.6 Sol: Fable Killer?
Ingested Prompt Engineering's YouTube transcript reviewing GPT-5.6 Sol against Claude Fable 5. Main takeaways: (1) the release story is cost-efficiency at near-frontier performance, but benchmark comparisons remain sensitive to effort, harness and budget; (2) improved UI taste and a week-long voxel Manhattan run suggest stronger coding/loop capability, while the creator's own ISS tracker rendered an incomplete world map; (3) the video claims OpenAI used Sol for recursive self-improvement, research-infrastructure debugging, chip optimization and post-training Luna, but the internal metrics and autonomy level have not been checked against primary reports; (4) a reported high METR cheating rate links stronger models to reward-hacking risk, yet the video does not define the evaluator's task or label; (5) the creator could not access Sol during recording, so “Fable killer” remains an open question rather than a conclusion. Preserved existing Fable field reports and GPT-5.6 claims; added the matched-comparison question instead of overwriting either side.
- Created source: `[[gpt-5-6-sol-fable-killer-prompt-engineering]]`
- Updated entities: `[[prompt-engineering]]`, `[[gpt-5-6-sol]]`, `[[fable]]`
- Updated concepts: `[[ai-token-economics]]`, `[[self-learning-agents]]`, `[[reward-hacking]]`, `[[loop-engineering]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-15] ingest | A Framework for Frontier AI and the Dawning of a New Age
Ingested Demis Hassabis's X article on AGI, frontier risks and a proposed US-led Frontier AI Standards Body. Main takeaways: (1) Hassabis forecasts AGI within a few years and compares its impact with fire/electricity, but the same article says nobody knows what happens next and experts disagree, so the timeline and post-scarcity vision remain attributed forecasts; (2) cyber risk is presented as already visible, with bio/nuclear and recursively self-improving agent risks ahead; (3) the proposed body would define capability thresholds for Frontier-class models and Frontier Labs, begin with voluntary review up to 30 days before release, then become a mandatory US market gate once validated; (4) evaluations would cover high-risk domains, guardrail bypass and deception, refresh perhaps quarterly, retire saturated tests and grow independent held-out tests plus third-party auditors; (5) the framework applies regardless of country or open/closed status while exempting non-frontier startups/academia; (6) unresolved tensions include industry funding vs capture, secret tests vs due process, open-weight enforceability, benchmark gaming, slowdown authority and international coordination. Preserved uncertainty rather than turning the proposal into current policy or the AGI timeline into consensus.
- Created source: `[[framework-frontier-ai-dawning-new-age]]`
- Created entity: `[[demis-hassabis]]`
- Created concepts: `[[artificial-general-intelligence]]`, `[[frontier-ai-standards-body]]`
- Updated entity: `[[google-deepmind]]`
- Updated concepts: `[[self-learning-agents]]`, `[[model-cyber-capability-emergence]]`, `[[benchmark-contamination]]`, `[[open-weight-models]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-15] maintain | Rewrite Google DeepMind for Thai readability
Rewrote `[[google-deepmind]]` after user feedback that the page was difficult for Thai readers. Kept the same claims and source boundaries, but replaced unexplained phrases such as “self-learning model layer,” “free scorer,” and “frontier capability” with a step-by-step explanation. The page now introduces Google DeepMind first, explains AlphaEvolve's five-step loop with concrete language, states where automatic scoring works and fails, then separates Demis Hassabis's AGI forecast from his proposed Frontier AI Standards Body. Added a final checklist distinguishing reported AlphaEvolve results, forecasts, hoped-for outcomes and policy proposals.
- Updated entity: `[[google-deepmind]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-15] maintain | Rewrite Self-Learning Agents for Thai readability
Rewrote `[[self-learning-agents]]` after the same readability issue found on `[[google-deepmind]]`. The old page introduced model/harness/context, scorer, dreaming and recursive self-improvement through dense mixed-language paragraphs. The new page opens with a three-row plain-language table and a workplace analogy, then explains Anthropic Memory + Dreaming as a concrete flow. It separates context updates, harness changes and model training; keeps Rocketin/Harvey/GPT-5.6 numbers source-attributed; explains why machine scoring works for code/math but human judgement is needed elsewhere; and ends with a five-question checklist for evaluating self-learning claims.
- Updated concept: `[[self-learning-agents]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-16] ingest | Migel Tissera on X Android behavioral fingerprinting SDKs
Ingested Migel Tissera's X thread reporting two SDKs inside the X Android app that support process-wide behavioral fingerprinting. Main takeaways: (1) the reported signals include inter-keystroke timing and character deltas, clipboard event type/timing/length, touch and gesture events, a `MediaStore.Images` observer, motion sensors, device identifiers, carrier/root/emulator flags and a persistent XOR-obfuscated device token; (2) the author says the SDKs were inactive on his device, so the evidence supports dormant capability plus one runtime observation, not active collection across all users; (3) the author explicitly says clipboard text content was not collected, but does not define keyboard `character delta`, so both “harmless timing metadata” and “conventional keylogger” would overstate what the supplied text proves; (4) X Money/X Pay, ID verification and anti-fraud are the author's plausible hypothesis, not a confirmed purpose from X; (5) process-wide scope still raises proportionality, consent, retention and false-positive questions even if the purpose is legitimate; (6) the attached session log and promoted `apksaw` MCP tool make independent reproduction possible in principle, but the supplied text lacks full APK version/hash, SDK names, activation config and network trace. Preserved unrelated Meta/TikTok claims by treating comparisons in the conversation as speculation rather than updating those pages.
- Created source: `[[migel-tissera-x-android-behavioral-fingerprinting]]`
- Created entities: `[[migel-tissera]]`, `[[x-twitter]]`
- Created concepts: `[[behavioral-biometrics]]`, `[[mobile-app-reverse-engineering]]`
- Updated concept: `[[learning-from-users]]` to separate behavioral risk scoring from learning a user's corrective decision
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-17] ingest | Kimi K3 Explained!
Ingested Prompt Engineering's YouTube transcript on Kimi K3. Main takeaways: (1) the video's strongest claim is that K3 reaches the frontier in specialized agentic coding, not that it wins general chat; (2) the speaker cites strong Terminal-Bench 2.1/web development results while saying K3 trails Fable 5 on HLE and some Opus-class model on hallucination rate; (3) architecture claims are 3T total parameters, 896 MoE experts with 16 routed per token, native vision and 1M context; (4) open weights do not imply local accessibility because a 3T model still needs enterprise-scale serving; (5) Kimi's value to the ecosystem may be as a post-training base, but Cursor/Cognition-Windsurf/Thinking Machines examples remain unresolved because the transcript garbles names and lineage; (6) pricing should be measured per accepted task after token, retries, latency, review and rework. Preserved the internal conflict between calling K3 open-weights and saying “when the weights are available”; technical, benchmark and pricing claims remain source-attributed pending primary-source verification.
- Created source: `[[kimi-k3-explained-prompt-engineering]]`
- Created entity: `[[kimi-k3]]`
- Updated entities: `[[prompt-engineering]]`, `[[moonshot-ai]]`, `[[kimi-k2-6]]`, `[[fable]]`, `[[artificial-analysis]]`
- Updated concepts: `[[open-weight-models]]`, `[[mixture-of-experts]]`, `[[ai-token-economics]]`, `[[self-learning-agents]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-21] ingest | Ten Lessons from Building Bots, Toys, and Tools with AI
Ingested a Facebook post supplied by the user from `@teepagorn` describing ten field lessons from building bots, toys and tools with AI almost daily. Main takeaways: (1) AI reduces syntax/typing work but makes system design, state/data-flow decisions and problem decomposition more important; (2) folder/file structure is shared context for humans and AI; (3) context matters as much as prompt, but one-off high-context work may cost more to transfer than to do manually; (4) skill stacking lets breadth choose and connect domains while depth remains necessary to detect hallucinations; (5) taste becomes the bottleneck when generation is cheap, with “70→90%” kept as the author's heuristic rather than a benchmark; (6) build the smallest self-usable thing, test multiple directions quickly and delete dead ends without sunk-cost attachment; (7) problem framing and knowing when not to delegate remain human work; (8) AI is framed as a multiplier of existing knowledge and interest. Preserved tensions instead of flattening them: skill stacking versus Nattee's shrinking-generalist-moat claim, AI “filling depth” versus “not adding what was absent,” and high-context delegation versus reusable context infrastructure. Provenance remains limited because the supplied text has no author name, post date or post-level permalink; “Search results” appears to be a generic Facebook page title.
- Created source: `[[teepagorn-ten-lessons-building-with-ai]]`
- Created concepts: `[[skill-stacking]]`, `[[context-engineering]]`
- Updated concepts: `[[agentic-engineering]]`, `[[engineering-role-shift]]`, `[[taste-paradox]]`, `[[throwaway-prototyping]]`, `[[just-in-time-context]]`, `[[software-ecology]]`
- No author entity was created because the supplied source identifies only the `@teepagorn` handle and leaves the author field blank.
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-23] ingest | Do Not Argue with Fools — Philosophy Facebook Post
Ingested a user-supplied Thai Facebook post displayed as “ปรัชญา” and dated 2025-02-12. Its 20 points reduce to four claims: (1) argument stops working when the parties do not share a truth-seeking goal; (2) distortion, topic shifting, fallacies, personal attacks and volume can replace engagement with evidence; (3) the continuing cost falls on the participant's time, energy and stress; (4) withdrawal or silence can be the better response. The wiki preserved the useful attention/boundary lesson but did not adopt “fool” as a factual diagnosis. It reframed the advice around observable repeated behavior, conditions for changing one's mind, conversation stakes and explicit exit criteria. Caveats: disagreement is not bad faith; misunderstanding, anger, face-saving and weak evidence can look similar; silence is not always enough when safety, rights, workplace decisions or public misinformation are involved.
- Created source: `[[do-not-argue-with-fools-philosophy-facebook]]`
- Created concept: `[[argument-disengagement]]`
- Updated concept: `[[care-allocation]]`
- No entity was created for “ปรัชญา” because the supplied text has no permalink, page owner or URL, so the displayed label cannot yet be tied to a canonical Facebook page.
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-29] ingest | Bringing MCP 2026-07-28 to Claude
Ingested Anthropic's launch post for the fifth Model Context Protocol specification. Main takeaways: (1) the core moves from a bidirectional protocol that depends on session state to request/response, making serverless and edge deployment easier; (2) stateful capabilities move into negotiated, versioned extensions — MCP Apps for interactive UI, MCP Tasks for long-running work, and auth extensions for machine or enterprise flows; (3) authorization aligns more closely with production OAuth 2.0/OIDC and identity providers such as Entra or Okta; (4) Claude's surrounding production layer includes Apps, enterprise-managed auth, connector observability and private-network MCP tunnels; (5) support for `2026-07-28` is still rolling out, so support must be checked per Claude surface and extension; (6) 400M monthly SDK downloads, 950+ directory servers and millions of daily users remain first-party claims without counting methodology. Preserved a documentation tension found during ingest: the extensions overview groups Tasks with official extensions, while the Tasks repository still labels itself experimental and the support matrix omits it.
- Created source: `[[bringing-mcp-2026-07-28-to-claude]]`
- Created concept: `[[mcp-extensions]]`
- Updated concept: `[[model-context-protocol]]`
- Updated entity: `[[anthropic]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-07-30] ingest | JRT Desk — KOSPI and Liquidation Discovery
Ingested JRT Desk's Facebook post dated 2026-07-29 about the KOSPI selloff. The durable frame is `liquidation discovery`: on a severe down day, price may be set by actors forced to trade now rather than investors debating long-term value. The post links five mechanisms: (1) repeated intervention creates an implicit government put and encourages leverage; (2) margin loans transfer the sell decision from the investor to collateral rules; (3) concentrated daily leveraged ETFs create mechanical hedge flow; (4) a thin short base removes forced buying from short covering; and (5) a regulator's change of tone can flip belief into forced flow. Preserved the key systems lesson that locally rational actions by brokers, funds and investors can become unstable in aggregate. Kept all current market figures, policy history, rebalancing estimates and causal claims attributed to the post because its references are named but not directly linked and no independent fact-check was performed.
- Created source: `[[jrt-desk-kospi-liquidation-discovery]]`
- Created concepts: `[[liquidation-discovery]]`, `[[implicit-government-put]]`
- Updated entity: `[[jrt-investment]]` (records the displayed name “JRT Desk” under the existing `jrt.investment` identity)
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-04] ingest | About Stacked Pull Requests — GitHub Docs
Ingested GitHub's official overview of native stacked pull requests. Main takeaways: (1) a stack is a linear dependency chain where the bottom PR targets the trunk and every higher PR targets the branch below; (2) each layer stays independently reviewable and shows only its own diff, so work can continue before foundational PRs merge; (3) GitHub treats the chain as one connected unit through cascading rebase, a stack map, branch protection and CI enforcement on every layer, plus Webhooks, REST API and read-only GraphQL fields; (4) merges still respect bottom-up dependency order, but users can merge one layer, a lower portion or the entire stack; (5) GitHub explicitly positions stacks for high-volume and agent-generated work, while human review throughput and coherent task boundaries remain limiting factors; (6) the feature is still in public preview, requires all branches to live in one repository, is not supported in GitHub Desktop, and API-based merging must use the stack-aware endpoint. Kept those maturity and surface limits explicit because the workflow may change during preview.
- Created source: `[[about-stacked-pull-requests-github-docs]]`
- Created concept: `[[stacked-pull-requests]]`
- Updated entity: `[[github]]`
- Updated concept: `[[pr-dependency-dag]]` to distinguish a linear stack from a branching dependency graph
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-13] ingest | I Was Replaced by AI — Typecraft
Ingested the user-supplied YouTube transcript from Typecraft. The durable frame is `AI work intensification`: AI can lower effort per change while management raises feature/PR volume and expectations until total work grows. The source adds a second cost beyond oversight — Typecraft felt that prompting and accepting agent output removed creative ownership from programming. Preserved the full causal sequence instead of blaming one factor: he reports 60–80-hour weeks, a third child, burnout and depression before returning to an AI-heavy workplace; layoff and job-search difficulty came later, and the clip never says AI caused the layoff directly. The ending also remains intact: in a new content creator/developer educator role at PlanetScale, he accepts AI as a useful tool because the job supports Typecraft, community and personal brand. Treated all employment, health, hours, subscriber and company-practice details as first-person claims from one field report.
- Created source: `[[i-was-replaced-by-ai-typecraft]]`
- Created concept: `[[ai-work-intensification]]`
- Created entities: `[[typecraft]]`, `[[planetscale]]`
- Updated concepts: `[[ai-brain-fry]]`, `[[developer-balance]]`, `[[cognitive-surrender]]`, `[[code-is-free]]`
- Preserved tensions: AI may reduce burnout on routine work or intensify total work depending on allocation; cheap implementation does not make comprehension or creative ownership free; AI changed the old job but is not established as the cause of depression or layoff.
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-15] ingest | The AI Engineering Skills Map — Andrew Ng
Ingested Andrew Ng's X post announcing The AI Engineering Skills Map. The durable frame is a four-skill chain rather than a list: shaping the build decides what belongs in the spec, software engineering fundamentals name the tradeoffs, using coding agents turns those precise words into steering, and building/deploying AI applications keeps unpredictable output measurable in production. Recorded Ng's terminology point that these are *skills* rather than the *AI Engineer* role, using his cloud analogy — every developer works with cloud, far fewer hold "Cloud engineer" titles. Kept the method claims source-attributed: over 10,000 job postings, dozens of structured interviews, surveys and other online data, with "clustering" explicitly labelled as Ng's own informal analogy, no full methodology report published yet, and the author's DeepLearning.AI stake stated on the page.
- Created source: `[[andrew-ng-ai-engineering-skills-map]]`
- Created concepts: `[[ai-engineering-skills-map]]`, `[[evals-and-error-analysis]]`, `[[shaping-the-build]]`
- Created entities: `[[andrew-ng]]`, `[[deeplearning-ai]]`
- Updated concepts: `[[engineering-role-shift]]` (Ng names both expanding ends), `[[agentic-engineering]]` (agent use as a hiring-visible skill), `[[vibe-coding]]` (unknown tradeoffs, not vibe coding itself, is the failure mode), `[[spec-driven-development]]` (new tension table), `[[context-engineering]]` (now listed as an expected fundamental)
- Updated entity: `[[x-twitter]]` (added its role as a publishing surface for wiki sources, with provenance caveats)
- Preserved tensions: Ng's "given a clear spec, coding agents are rapidly improving at delivering to it" conflicts with `[[llm-nondeterminism]]`, `[[facts-first]]` and Mario Zechner's hyper-waterfall critique — both sides kept, no merge; Ng's own "know when not to bother with a spec" noted as weaker than full SDD. Also kept open the gap between the post's opportunity framing and `[[ai-work-intensification]]` / `[[ai-brain-fry]]`, which record organizations raising expectations alongside speed.
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-15] ingest | Software Is Made Between Commits — Nathan Sobo / Zed
Ingested Nathan Sobo's Zed launch post introducing DeltaDB as version control for the work that happens between commits. Main takeaways: (1) Git captures discrete commit snapshots while DeltaDB gives every fine-grained operation a stable delta identity; (2) agent messages and their edits are versioned together so references survive line movement and users can navigate conversation→code at that moment/currently and code→all conversations that touched it; (3) CRDT-backed replicated worktrees let people and agents edit real files across machines through terminal or mounted disk, but conflict-free replication does not remove semantic conflicts; (4) Sobo wants teammates to collaborate with the agent before commit/push, while Git and CI remain the integration/check layer; (5) the article announces beta in “a few weeks” without a publication date in the supplied text and gives no implementation, performance, privacy, retention, access-control, recovery or Git-interoperability details, so those claims remain first-party and open. Preserved three tensions instead of overwriting prior pages: `[[zed-is-1-0]]` called DeltaDB a sync engine/foundation already present around Zed 1.0 while the new article calls the user-facing product version control with beta still ahead; Git worktree isolation and DeltaDB shared worktrees optimize different collaboration shapes; stacked PR review may remain the integration/audit gate even if live discussion moves before commit.
- Created source: `[[software-is-made-between-commits]]`
- Created entity: `[[nathan-sobo]]`
- Created concepts: `[[conversation-code-provenance]]`, `[[crdts]]`
- Updated entities: `[[deltadb]]`, `[[zed]]`, `[[zed-industries]]`
- Updated concepts: `[[collaborative-ai-engineering]]`, `[[git-worktrees]]`, `[[stacked-pull-requests]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-16] ingest | Claude Now Watermarks Its Text — Squintist
Ingested Squintist's YouTube video on Anthropic's August 2026 support page announcing invisible text watermarking in every new Claude model. The durable frame splits three things that get conflated: (1) sampling-time watermarks — SynthID-style tournament sampling keyed on a secret plus recent context, statistically invisible (Google's ~20M-response Gemini experiment: 0.01% thumbs-up difference, ~0.5% slowdown) but weak on low-entropy text and washable by paraphrase (58/59 removal on a public MarkLLM reimplementation over Gemma-2-9B, not Google's production detector); (2) style-based AI detectors — no key, guessing from style, with a documented false-positive record (OpenAI's withdrawn 2023 classifier, 61% average FP on non-native TOEFL essays, a professor's hand-polished comedy story flagged 100% AI, NeurIPS 2026 desk-rejecting 178 of 969 position papers via Pangram with no appeal) and a dissolving premise as humans absorb model vocabulary; (3) what a mark means — Anthropic's own wording says "processed by Claude," covering proofreading, translation, summarizing and writing alike, so it is provenance, not authorship or quality. Kept open: Anthropic has not published its mechanism (the SynthID-family inference is the video's), the EU-law tension (Article 50 exempts standard editing but Claude marks copy-edits anyway), vendor-authored accuracy claims from Pangram/GPTZero, and the enforcement gap that self-hosted open-weight models cannot be forced to watermark.
- Created source: `[[claude-text-watermarking-squintist]]` (raw saved to `raw/claude-text-watermarking-squintist.md`)
- Created concepts: `[[llm-text-watermarking]]`, `[[ai-text-detectors]]`
- Created entities: `[[synthid]]`, `[[eu-ai-act]]`, `[[pangram]]`, `[[squintist]]`
- Updated entities: `[[anthropic]]` (watermark announcement + code-of-practice signature), `[[claude]]` (family-wide watermark note), `[[google-deepmind]]` (SynthID section), `[[openai]]` (withdrawn 2023 detector, image-only provenance, EU code signature)
- Updated concepts: `[[quality-proxy-collapse]]` (fluent prose and "too smooth = machine" both collapsing; watermark as the narrow replacement proxy), `[[open-weight-models]]` (watermark enforcement gap)
- Preserved tensions: watermark = "touched by model" vs reader intuition "authored by model"; EU standard-editing exemption vs Anthropic marking copy-edits; open-source SynthID transparency vs giving attackers a test bench; detector accuracy claims vendor-attributed on both directions
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-16] fix | Translationese sweep in the watermarking cluster
User flagged the heading "AI detectors เป็นคนละสัตว์กัน" — a word-for-word rendering of the video's "a different animal," which violates the wiki's own anti-translationese rules. Swept the newly ingested cluster and fixed the same class of literal translations: "คนละสัตว์กัน" → "คนละเรื่องกันเลย", "สองตลาดโตบนกันและกัน/โตด้วยกันเอง" → "ต่างฝ่ายต่างเลี้ยงกันให้โต", "ช่องว่างปิดจากสองทาง" → "ความต่างกำลังแคบลงจากทั้งสองฝั่ง", "ความต่างกำลังละลาย" → "กำลังจางหายไป", "คือ collateral ของ proxy ที่พัง" → "คือลูกหลงของ proxy ที่พัง", "สไตล์กำลังละลายเข้าหากัน" → "กลืนเข้าหากันเรื่อย ๆ"; also added the missing Thai gloss under the verbatim "snapshot of a difference" quote in `[[ai-text-detectors]]`. Claims unchanged.
- Updated: `[[claude-text-watermarking-squintist]]`, `[[ai-text-detectors]]`, `[[quality-proxy-collapse]]`, `[[index]]`

## [2026-08-16] ingest | The New Software Lifecycle — Addy Osmani
Ingested Addy Osmani's 2026-06-16 blog extracting the ideas he considers most useful from Google's *The New SDLC With Vibe Coding* whitepaper. The durable frame is uneven lifecycle compression: implementation may collapse from weeks to hours, while requirements, architecture and verification remain judgement work, so specification quality and evidence become the new bottlenecks. Preserved the linked system view: Agent = Model + Harness; six context types split across static versus dynamic loading; progressive disclosure for skills; output eval versus trajectory eval; testing/evals moved into the middle of the loop; conductor versus orchestrator modes; and context/model routing as both architecture and cost policy. Kept the caveats explicit: 10% model/90% harness is a rough split, vibe coding at 3–10x cost per feature is illustrative, +25–39% productivity and METR -19% refer to different settings, and the 85%/51%/41% adoption figures have no methodology in this blog summary. Also preserved the tension between “generation is mostly solved” and the article's own 80% problem, review burden and architecture/verification bottlenecks.
- Created source: `[[the-new-software-lifecycle]]`
- Created concept: `[[ai-driven-sdlc]]`
- Updated entities: `[[addy-osmani]]`, `[[google]]`, `[[google-cloud]]`
- Updated concepts: `[[coding-harness]]`, `[[context-engineering]]`, `[[evals-and-error-analysis]]`, `[[vibe-coding]]`, `[[agentic-engineering]]`, `[[spec-driven-development]]`, `[[orchestration-tax]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-25] ingest | State of Technology and the Joy of Making — Phoomparin Mano
Ingested Phoomparin Mano's Facebook post through the user's authenticated browser session. The durable frame is `creative ownership`: AI can let more people solve their own problems and share useful tools, while the same agent workflow can make an experienced builder feel detached from the thinking, trial-and-error and micro-decisions that made programming meaningful. Kept the polarity intact rather than turning the post into “AI good” or “AI bad”: democratized creation sits beside concerns about utilitarian software factories, surveillance capitalism, lost mastery and a culture that treats process as pointless. Distinguished this from cognitive surrender — an optimal, reviewed workflow may still reduce ownership even when attention has not collapsed — and extended programming-process-matters from correctness/world models to learning and intrinsic meaning. The post says Friends only, so the wiki stores a summary and a few short phrases, not a full-text copy; broad social claims and the second-hand “coding is solved” line remain source-attributed and unverified.
- Created source: `[[state-of-technology-and-joy-of-making-phoomparin-mano]]`
- Created concept: `[[creative-ownership]]`
- Created entity: `[[phoomparin-mano]]`
- Updated concepts: `[[programming-process-matters]]`, `[[cognitive-surrender]]`, `[[code-is-free]]`, `[[developer-balance]]`, `[[ai-work-intensification]]`
- Updated source cross-link: `[[i-was-replaced-by-ai-typecraft]]`
- Updated `[[index]]`, `[[log]]`, and `hotcache.md`

## [2026-08-25] fix | Remove “open tension” translationese
User flagged `ความตึงที่ยังเปิดอยู่` as repeated word-for-word English-shaped Thai. Replaced the phrase family across the wiki with wording that matches the actual meaning: `เรื่องที่ยังตอบไม่ได้`, `จุดที่ยังไม่ลงรอย`, `จุดขัดแย้งที่ยังแก้ไม่ตก`, `สองทางเลือก`, or `โจทย์ยาก`. Added an explicit anti-translationese rule to `AGENTS.md` and `CLAUDE.md` so future pages do not translate “open tension(s)” mechanically.
- Updated source pages: `[[state-of-technology-and-joy-of-making-phoomparin-mano]]`, `[[aom-fable-elysia-2-audit]]`, `[[zoran-horvat-claude-no-planning-engine]]`, `[[teepagorn-ten-lessons-building-with-ai]]`, `[[framework-frontier-ai-dawning-new-age]]`
- Updated concept pages: `[[specs-to-code]]`, `[[frontier-ai-standards-body]]`, `[[bitter-lesson]]`, `[[plan-mode-as-prompting]]`, `[[dynamic-workflows]]`, `[[value-maxing]]`, `[[programming-process-matters]]`, `[[open-weight-models]]`, `[[benchmark-contamination]]`, `[[code-is-free]]`, `[[soviet-cosmism]]`, `[[skill-stacking]]`
- Updated entity pages: `[[phoomparin-mano]]`, `[[jan-niklas-wortmann]]`, `[[gpt-5-6-sol]]`
- Updated writing policy: `AGENTS.md`, `CLAUDE.md`

## [2026-09-06] ingest | DHH's New Setup for Programming with AI
สรุป transcript คลิป Lex Clips ที่ผู้ใช้ส่งมาเป็น [[dhh-ai-programming-setup-lex-clips]] สร้าง entity [[dhh]], [[herdr]], [[tailscale]] และเพิ่มกรณีศึกษาใน [[attention-bottleneck]], [[orchestration-tax]], [[creative-ownership]], [[agentic-code-review]], [[agent-experience]] พร้อมอัปเดต index และ hotcache ตรวจชื่อเครื่องมือกับ transcript ตอนเต็มของ Lex และเอกสาร Herdr/Tailscale โดยบันทึกจุดที่ transcript ต่างกัน รวมถึง Omarchy แทน Emacs เก็บตัวเลขราว 16 งานเป็นขีดจำกัดส่วนตัว ไม่ใช่ benchmark และรักษาทั้งประสบการณ์สนุกจากการคุม agent กับประสบการณ์สูญเสีย ownership ของแหล่งเดิมไว้เป็นคำถามเปิด ข้อวิจารณ์ macOS/WSL ยังคงเป็นความเห็นของผู้พูด ไม่ใช่ผลทดสอบระบบปฏิบัติการ ไม่แก้ raw และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-07] ingest | Strategies for Programming with AI Agents — DHH and Lex Fridman
สรุป transcript คลิป Lex Clips อีกตอนของบทสัมภาษณ์ DHH เป็น [[dhh-strategies-programming-with-ai-agents-lex-clips]] คลิปนี้พูดเรื่องวิธีสั่งงานและตรวจงาน agent ต่างจากคลิปก่อนที่พูดเรื่องชุดเครื่องมือ แก่นที่เก็บไว้คือคำสั่งที่คนยังต้องพูดเองคือ "make it simpler" เพราะ agent ทำเสร็จแล้วบอกว่าเสร็จ agent อีกตัว review ก็บอกว่าผ่าน จนคนทักว่าซับซ้อนเกินไปแล้วมันตัดเหลือครึ่ง พร้อมเรื่องที่ agent เสนอให้ installer preload ระหว่างรอคนตอบคำถาม การรีดขนาด ISO จาก 7.5 GB เหลือ 5.85 GB แบบวิศวกร McLaren จุดยืน omakase ที่ลงโปรแกรมมาให้ครบ สไตล์ early exit ที่เขียนห้ามไว้ใน AGENTS.md แล้วยังต้องเตือนซ้ำ workflow เสียงของ Lex ที่พูดยาว 10–20 นาทีแล้วล้าง transcript ด้วย dictionary กับคำจาก code base และภาพ OS ที่คุยแล้วเปลี่ยนรูปได้
- Created source: `[[dhh-strategies-programming-with-ai-agents-lex-clips]]`
- Created concepts: `[[make-it-simpler]]`, `[[omakase-software]]`, `[[voice-first-prompting]]`
- Created entities: `[[omarchy]]`, `[[lex-fridman]]`, `[[voxtype]]`, `[[elevenlabs]]`
- Updated concepts: `[[skill-atrophy]]`, `[[llm-coding-pitfalls]]`, `[[adversarial-review-loops]]`, `[[malleable-tools]]`, `[[just-in-time-software]]`, `[[world-models]]`, `[[automatic-speech-recognition]]`, `[[keyword-biasing]]`, `[[claude-md]]`, `[[personalized-development-environment]]`
- Updated entities: `[[dhh]]`, `[[herdr]]`
- Updated source cross-link: `[[dhh-ai-programming-setup-lex-clips]]`
- Updated `[[index]]`, `[[log]]`, และ `hotcache.md`

**ข้อขัดแย้งที่เก็บไว้ทั้งสองด้าน ไม่ทับของเดิม:** (1) คลิปก่อน DHH ตั้งใจเรียน bash เพื่อไม่ให้ทักษะหาย คลิปนี้เขาไม่ได้เขียนเองมาสองเดือนกว่า เก็บทั้งคู่ไว้ใน `[[skill-atrophy]]` โดยแยกคำถาม "ยังเขียนเองไหม" ออกจาก "ยังตรวจงานเองได้ไหม" (2) `[[adversarial-review-loops]]` เก็บเคส Bun ที่ agent reviewer จับ bug ยากได้ไว้เดิม แล้วเพิ่มขอบเขตว่า objective แบบ "หาว่าผิดตรงไหน" ไม่จับความซับซ้อนเกินจำเป็น (3) คำพูดว่าไม่ต้องสั่ง "อย่าทำผิด" แล้วเพราะ harness รัน test เอง ไม่ได้ลบหลักฐานเรื่อง overclaiming progress ใน `[[llm-coding-pitfalls]]` กับ `[[model-honesty]]` (4) `[[world-models]]` แยกความหมายสองแบบให้ชัด คือความเข้าใจผลกระทบ กับ model ที่ generate โลกออกมา ไม่ปนกัน

**ที่ยังตรวจไม่ได้:** ชื่อเฉพาะใน transcript เพี้ยนหลายคำ แก้จากบริบทเป็น Omarchy, Omacut, Ghostty, Herdr, VoxType, ElevenLabs, Wispr Flow ส่วน `Parrot model` ที่ VoxType ใช้ ผู้พูดเองก็บอกว่าจำไม่แน่ จึงไม่บันทึกชื่อ model และ `Omarchy Quattro` บันทึกตามที่ผู้พูดออกเสียงโดยยังไม่ได้ตรวจกับ release ของโครงการ ลองดึง transcript ตอนเต็มจาก lexfridman.com แล้วหน้าที่ได้กลับมาไม่มีช่วงนี้ ตัวเลขขนาดไฟล์และเวลาทั้งหมดเป็นการเล่า ไม่มี release note มาอ้าง ไม่แก้ raw และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-09] ingest | Claude Codes New INTENT.MD, What is It? — Rob Shocks
สรุป transcript คลิป Rob Shocks เรื่อง AI-Native SDLC Playbook ของ Anthropic เป็น `[[claude-codes-new-intent-md-rob-shocks]]` แก่นคือ coding agent ย่นช่วง Build ลงจน requirement, review, test และ deploy กลายเป็นคอขวดรอบใหม่ Originator คุยกับ agent แล้วตรวจ `intent.md` เองก่อน product owner รับไปสร้าง `spec.md`; วิศวกรใช้ `intent.md` กับ `spec.md` ซัก `plan.md` ต่อให้มีไฟล์ ลำดับ risk และ proof; จากนั้น diff/test, PR/review และ incident record ต่อกันเป็น artifact chain ที่ version และตามรอยได้ Skills ใส่ policy ระหว่างสร้าง artifact, hooks บังคับ permission กับ deployment gate, worktree/subagent ช่วยทำงานขนาน และ regression eval ใช้ตรวจตอนเปลี่ยน model, skill หรือ workflow
- Created source: `[[claude-codes-new-intent-md-rob-shocks]]`
- Created concepts: `[[intent-md]]`, `[[artifact-chain]]`
- Created entity: `[[rob-shocks]]`
- Updated concepts: `[[ai-driven-sdlc]]`, `[[spec-driven-development]]`, `[[intent-gap]]`, `[[plan-mode-as-prompting]]`, `[[agentic-code-review]]`, `[[evals-and-error-analysis]]`
- Updated entities: `[[anthropic]]`, `[[claude-code]]`, `[[boris-cherny]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** (1) `intent.md` ลดข้อมูลหายระหว่าง handoff แต่ยังเป็น prose จึงไม่ปิด intent gap หรือแทน executable facts (2) Playbook ใช้ Plan mode เป็น artifact ที่วิศวกรซักและอนุมัติ ไม่ได้ลบคำวิจารณ์ว่า plan ที่อ่านดีอาจพลาด product semantics (3) artifact chain สร้าง audit trail ได้ แต่เพิ่ม drift และ ceremony ถ้าไฟล์ไม่ sync กับ code (4) maintenance อัตโนมัติในคลิปต้องอ่านคู่กับต้นทางที่วาง deterministic trigger, scoped permission, PR gate และ human triage ไว้ (5) Rob ผสมคำแนะนำจาก playbook กับ discovery skill, Molten OS และคอร์สของตัวเอง พร้อม sponsor Neon ที่เปิดเผย

**Provenance:** transcript มาจากผู้ใช้ วันที่เผยแพร่คลิปยังตรวจไม่ได้ ตรวจหน้า playbook อย่างเป็นทางการแล้วพบวันที่ 21 สิงหาคม 2026 และผู้เขียน Louis Claxton Rob เปิดคลิปโดยโยงเอกสารกับทีมที่รวม Boris Cherny แต่หน้าอย่างเป็นทางการไม่ได้ลงเครดิต Boris จึงเก็บเป็นคำบอกเล่าของ Rob ไม่แก้ raw

## [2026-09-10] ingest | cafkafk on NixOS, Omarchy, and Respect for Maintainers
สรุปโพสต์ X ของ cafkafk เป็น `[[cafkafk-nixos-omarchy-critique]]` แก่นคือ distribution ไม่ได้มีแค่ configuration กับ installer ที่คนเห็น แต่พึ่ง package, security, infrastructure, release engineering, review, maintenance และ governance ของ upstream ผู้เขียนจึงวิจารณ์ DHH ว่าชม Nix เป็น “amazing technology” พร้อมดูถูกคนใน ecosystem ก่อนมีข่าวว่า Omarchy จะใช้ NixOS เป็นฐาน และแย้งว่า Claude ที่ช่วยเขียน glue code ไม่ได้แทนคนดูแลงานข้างล่าง
- Created source: `[[cafkafk-nixos-omarchy-critique]]`
- Created entities: `[[cafkafk]]`, `[[nixos]]`, `[[nixpkgs]]`
- Updated entities: `[[dhh]]`, `[[omarchy]]`, `[[x-twitter]]`
- Updated concepts: `[[open-source-governance]]`, `[[software-ecology]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** หน้า Omarchy เดิมบันทึกว่าอยู่บน Arch จากบทสัมภาษณ์ DHH ส่วนโพสต์นี้รายงานแผนใช้ NixOS ในภายหลัง จึงไม่เขียนทับว่า migration เสร็จแล้ว คำดูถูกที่อ้างถึงยังเป็นคำเล่าของ cafkafk เพราะข้อความที่ได้รับไม่มีบทสนทนาต้นทางของ DHH และข้อสรุปว่า land acknowledgement ไม่ใช่เรื่องหลักของชุมชน NixOS ยังคงเป็นความเห็นของผู้เขียน ไม่ใช่ผลสำรวจ

**Provenance:** ผู้ใช้ส่งข้อความโพสต์มาให้ครบ แต่ไม่มีเนื้อหาวิดีโอหรือ link ต้นทางของเหตุการณ์ก่อนหน้า วันที่เผยแพร่ 2026-09-09 ถอดจาก X post ID ไม่แก้ไฟล์ใน `raw/` และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-10] ingest | Boris Cherny: We Cut 80% of Claude Code's Prompt
สรุป transcript บทสัมภาษณ์ Boris Cherny บนเวที Y Combinator Startup School 2026 เป็น `[[boris-cherny-cut-80-percent-claude-code-prompt]]` แก่นคือทุก model generation ต้องทดสอบ harness ใหม่ ทีม Claude Code ลบ system prompt ของ Opus 5 ออกราว 80% ด้วย prompt ablation แล้วเพิ่มกลับเฉพาะกฎที่แก้ failure ซ้ำ ๆ; eval อยู่ได้นานกว่า prompt แต่เมื่อคะแนนอิ่มตัวในหนึ่งถึงสามรุ่นก็ต้องสร้างชุดยากขึ้น; product overhang คือ model ทำได้แล้วแต่ product ยังเปิดทางไม่ถึง ส่วน hobbling คือ scaffolding ที่ขวาง model; งานยากควรให้ guardrail, exit criteria, tool และ verifier มากกว่า overspecify วิธีทำ
- Created source: `[[boris-cherny-cut-80-percent-claude-code-prompt]]`
- Created concepts: `[[prompt-ablation]]`, `[[model-elicitation]]`
- Created entities: `[[claude-opus-5]]`, `[[y-combinator]]`
- Updated entities: `[[boris-cherny]]`, `[[anthropic]]`, `[[claude]]`, `[[claude-code]]`, `[[fable]]`
- Updated concepts: `[[product-overhang]]`, `[[dynamic-workflows]]`, `[[coding-harness]]`, `[[evals-and-error-analysis]]`, `[[long-running-agents]]`, `[[agent-runtime-untrusted]]`, `[[orchestration-tax]]`, `[[instruction-budget]]`, `[[claude-md]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** (1) claim ว่า Opus 5 + prompt-injection classifier + auto-mode classifier ทำให้ทีมยังสาธิต prompt injection ไม่ได้ ถูกเก็บเป็น defense เพิ่ม ไม่ได้ลบหลัก untrusted runtime หรือ sandbox/permission/audit (2) simple mode อาจทำให้ model ดูฉลาดขึ้น แต่ product ยังต้องมีคำสั่งกำหนด UX และ contract (3) Boris เรียก Bun rewrite ว่า one prompt ขณะที่ต้นทาง Bun มี prep และ workflow ราว 50 ตัว จึงแยก top-level objective ออกจาก execution detail (4) Fable กับ Opus 5 ยังเป็น entity แยก เพราะ Boris พูดถึงทั้งสองชื่อแยกกัน (5) agent หลักพันไม่ได้ลบ orchestration tax เพราะยังไม่มี acceptance, defect, cost และ review telemetry

**Provenance:** ผู้ใช้ส่ง description และ transcript มาให้ครบ วันที่เผยแพร่วิดีโอและ syntax ของ simple mode ยังไม่ได้ยืนยันจากหน้า YouTube หรือเอกสารทางการ งาน Swift ยังรันไม่เสร็จตอนสัมภาษณ์และจำนวน agent เป็นการเดาของ Boris ไม่แก้ `raw/` และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-12] ingest | How a Cloudflare Engineer Ships Production Code He Didn't Write — Dillon Mulroy
สรุป transcript บทสัมภาษณ์ Dillon Mulroy โดย Jan-Niklas Wortmann เป็น `[[dillon-mulroy-ships-production-code-he-didnt-write]]` แก่นคือ Dillon ให้ agent เขียน implementation เกือบหมดและ ship ได้มากกว่าเดิม แต่สนุกน้อยลง เหนื่อยขึ้น และแทบไม่เข้า flow เพราะ micro-problem ระหว่างลงมือหายไป วันทำงานจึงเหลือ macro design problem ต่อกัน เขายังอ่าน code ทุกบรรทัดและถือ accountability ไว้กับคน ผ่าน spec ที่เขียนเป็น TypeScript types, interfaces, call stack, error และ test, local review ด้วย Plannotator, PR ราว 300–800 บรรทัด และ pi `/tree` ที่เขาคัด context กลับเข้าสายหลักเองแทน subagent
- Created source: `[[dillon-mulroy-ships-production-code-he-didnt-write]]`
- Created entities: `[[dillon-mulroy]]`, `[[plannotator]]`
- Updated entities: `[[jan-niklas-wortmann]]`, `[[cloudflare]]`, `[[pi-agent]]`, `[[herdr]]`, `[[fable]]`
- Updated concepts: `[[creative-ownership]]`, `[[ai-work-intensification]]`, `[[developer-balance]]`, `[[queues-over-loops]]`, `[[subagent-patterns]]`, `[[tree-structured-sessions]]`, `[[stacked-pull-requests]]`, `[[specs-to-code]]`, `[[engineering-role-shift]]`, `[[agentic-code-review]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** (1) Dillon ยังเป็นเจ้าของ design และอ่านทุกบรรทัด แต่เสีย joy จาก implementation จึงเพิ่มชั้นให้ creative ownership แทนสรุปว่า ownership มีหรือไม่มีอย่างเดียว (2) DHH รายงานว่า parallel agents ทำให้ flow กลับมา ขณะที่ Dillon บอกว่างาน macro ต่อเนื่องทำให้ flow หาย เก็บเป็นประสบการณ์คนละแบบ ไม่เลือกฝั่ง (3) AI Work Intensification เดิมอธิบายการยกเป้า/WIP ขององค์กร ส่วน Dillon เพิ่มกรณี task mix หนักขึ้นแม้ยังไม่มีหลักฐานว่า quota เพิ่ม (4) code-shaped spec ช่วยคุม design แต่ยังไม่แทน executable fact และการ review (5) `/tree` รักษา human control แต่เสีย parallelism จึงไม่ลบประโยชน์ของ subagent ในงานที่แบ่งอิสระได้ (6) role overlap ระหว่าง engineering, QA และ product ไม่ได้แปลว่า specialization หมดค่า

**Provenance:** ผู้ใช้ส่ง title, URL, description และ transcript มาให้ครบ Transcript บอกว่าวันสนทนาคือ 25 June 2026 แต่วันเผยแพร่วิดีโอยังไม่ยืนยัน Productivity, ความเหนื่อย คุณภาพ, Cloudflare layoff ราว 1,100 คน, ตำแหน่งงานที่เปิดใหม่ และข้ออ้างเรื่อง Fable เป็นคำบอกเล่าในบทสัมภาษณ์ ไม่มี telemetry, company statement หรือ product docs มาเทียบในการ ingest ครั้งนี้ ไม่แก้ `raw/` และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-14] ingest | The AI-Native SDLC Playbook — Anthropic (Louis Claxton)
ดึงเอกสารต้นทางจาก claude.com มาสรุปเป็น `[[ai-native-sdlc-playbook]]` เป็น primary source ของเรื่องที่ก่อนหน้านี้วิกิรู้ผ่านคลิปของ Rob Shocks เท่านั้น แกนเดิมยังเหมือนกัน คือ code ไม่ใช่คอขวดแล้ว คอขวดย้ายไปอยู่ซ้ายและขวาของช่วง Build สิ่งที่เพิ่มจากคลิปคือรายละเอียดฝั่งองค์กร — ชั้นควบคุมสามระดับ (skills แนะนำ / hooks บังคับเชิงกล / managed settings ที่ปลายทางแก้ไม่ได้), control band ที่แยกชั้นตรวจจับแบบ deterministic ออกจากชั้นตอบสนองที่ไล่สิทธิ์ตามความเบี่ยง 1σ/2σ/3σ, `REVIEW.md` ที่จำกัด nit ไว้ 5 ข้อและตัดสิ่งที่ CI ตรวจแล้วออก, continuous eval ที่ทดสอบ configuration ของ agent ไม่ใช่ code, separation of duties ที่บังคับผ่าน branch protection และชุด leading/lagging indicator รายช่วงที่ดึงจาก git กับ PR metadata ได้เลย
- Created source: `[[ai-native-sdlc-playbook]]`
- Created entity: `[[louis-claxton]]`
- Created concepts: `[[control-bands]]`, `[[policy-as-code-for-agents]]`
- Updated entities: `[[anthropic]]`, `[[claude-code]]`, `[[rob-shocks]]`
- Updated concepts: `[[ai-driven-sdlc]]`, `[[intent-md]]`, `[[artifact-chain]]`, `[[claude-md]]`, `[[agentic-code-review]]`, `[[evals-and-error-analysis]]`, `[[plan-mode-as-prompting]]`, `[[graduated-autonomy]]`, `[[agent-runtime-untrusted]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** (1) เอกสารนี้เป็น vendor playbook ที่ประกอบจากผลิตภัณฑ์ของ Anthropic แทบทุกชิ้น จึงอ่านเป็นข้อเสนอเชิงสถาปัตยกรรมได้ แต่ไม่ใช่มาตรฐานกลาง (2) ไม่มีตัวเลขผลลัพธ์ ไม่มีลูกค้าที่อ้างชื่อ ไม่มี before/after — เอกสารบอกว่าควรวัดอะไร ไม่ได้แสดงว่าวัดแล้วได้เท่าไหร่ (3) ตัวเลข 20-50 เคสสำหรับ eval และ 2-3 รอบสำหรับ visual loop เป็นตัวอย่างในเอกสาร ไม่ใช่ผลจากการวัด (4) Western Electric rules มาจาก process ในโรงงานที่ค่อนข้างนิ่ง ส่วน delivery metric มี seasonality กับ regime change จึงเก็บข้อสงสัยเรื่อง false alarm ไว้ (5) เพดานที่คนตรวจไหวถูกยอมรับในเอกสารแล้ว แต่ไม่มีวิธีขยาย คอขวดจึงอาจแค่ย้ายที่ ผูกกับ `[[acceptance-bottleneck]]` (6) ประโยคว่า agent ผ่านประตู production เองไม่ได้ ขึ้นกับว่า hook กับ managed settings ทำงานถูกจริง ซึ่งก็เป็น code ที่พังได้

**Provenance:** ดึงผ่าน WebFetch จาก https://claude.com/blog/the-ai-native-sdlc-playbook สามรอบด้วยคำถามคนละชุด (โครงรวม / กลไกและชื่อผลิตภัณฑ์ / ไล่ทีละ stage พร้อม governance และตัววัด) หน้าอย่างเป็นทางการลงชื่อ Louis Claxton เป็นผู้เขียน วันเผยแพร่ 21 สิงหาคม 2026 ไม่ได้เก็บสำเนาเอกสารลง `raw/` ตัวอย่าง config (`bands.yaml`, managed settings) เก็บเป็นสาระทางเทคนิคพร้อมอ้างที่มา ส่วนโครง `REVIEW.md` สรุปเป็นร้อยแก้วแทนการคัดลอก ไม่แก้ `raw/` และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-14] humanize | AI-Native SDLC cluster
ปรับภาษาไทยของชุด AI-Native SDLC หลัง ingest ให้เป็นจังหวะที่คนไทยใช้จริง แก้ประโยคที่ยึดโครงอังกฤษ ประธานนามธรรม คำเชื่อมเกินจำเป็น และหัวข้อที่อ่านแข็ง โดยไม่เปลี่ยน claim วันที่ ตัวเลข quote ข้อสงวน frontmatter code block หรือ wikilink target
- ปรับ source: `[[ai-native-sdlc-playbook]]`
- ปรับ concept/entity ใหม่: `[[louis-claxton]]`, `[[control-bands]]`, `[[policy-as-code-for-agents]]`
- ปรับหน้าที่เชื่อมกับ ingest นี้: `[[anthropic]]`, `[[claude-code]]`, `[[rob-shocks]]`, `[[ai-driven-sdlc]]`, `[[intent-md]]`, `[[artifact-chain]]`, `[[claude-md]]`, `[[agentic-code-review]]`, `[[evals-and-error-analysis]]`, `[[plan-mode-as-prompting]]`, `[[graduated-autonomy]]`, `[[agent-runtime-untrusted]]`
- ปรับคำอธิบายใน `[[index]]` และอัปเดต `hotcache.md`; ไม่แก้ไฟล์ใน `raw/`

## [2026-09-19] ingest | Jev - The Ultimate Classification Model?
สรุป transcript วิดีโอของ Sam Witteveen เป็น `[[jev-the-ultimate-classification-model]]` แก่นคือ software decision ที่ output แคบอาจไม่ต้องผ่าน chatbot หรือ reasoning trace ยาว Jev รับ `state` พร้อมคำถามชนิด `choice`, `score` หรือ `noul` แล้วคืน typed value กับ probability เพื่อให้ code นำไป route หรือตั้ง threshold ต่อได้
- Created source: `[[jev-the-ultimate-classification-model]]`
- Created entities: `[[jev]]`, `[[typesafe-ai]]`
- Created concept: `[[system-one-models]]`
- Updated entity: `[[sam-witteveen]]`
- Updated concepts: `[[chain-of-thought]]`, `[[harness-guides-sensors]]`, `[[agent-runtime-untrusted]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** typed output ทำให้ schema ไม่พัง แต่ Jev ยังเลือก class ผิดหรือมั่นใจผิดได้ probability ที่คืนมายังต้องทดสอบ calibration กับข้อมูลจริง Demo ตรวจ prompt injection ดูทำได้ดี แต่ไม่มี attack suite หรือ false-negative rate จึงไม่แทน sandbox, allowlist หรือ audit boundary ตาม `[[agent-runtime-untrusted]]` ความเร็วกับต้นทุนอาจทำให้ inferential sensor รันถี่ขึ้น แต่ยังไม่กลายเป็น deterministic sensor

**Provenance:** ผู้ใช้ส่ง title, URL, description และ transcript มาให้ครบ วันเผยแพร่วิดีโอยังไม่ได้ยืนยัน ราคา OpenRouter, latency 70 ถึง 500 มิลลิวินาที, ค่าใช้จ่ายต่อ call และตัวเลขรัน 10 query ต่อวินาทีเก็บเป็น claim ตามเวลาที่อัดวิดีโอ แหล่งนี้ไม่มี paper, architecture diagram, benchmark หรือรายละเอียด RLCD สมมติฐานเรื่อง transformer prefill กับ classification head เป็นการเดาของ Sam และคำว่า `noul` ยังเก็บตาม transcript จนกว่าจะตรวจ API ต้นทาง ไม่แก้ไฟล์ใน `raw/`

## [2026-09-22] ingest | OpenCode Reloaded
ดึงบทความของ Kit Langton จาก opencode notes มาสรุปเป็น `[[opencode-reloaded]]` แก่นคือ OpenCode 2 ให้ config, MCP server และ plugin เปลี่ยนระหว่างที่ agent ทำงานอยู่ แล้วทุก session เห็นผลโดยไม่ต้อง restart กลไกข้างใต้เลิกให้ plugin แก้ shared registry โดยตรง แต่ให้ลงทะเบียน transformation ที่ host นำมา replay ตามลำดับบน state ว่างทุกครั้งที่ข้อมูลหรือ plugin เปลี่ยน
- Created source: `[[opencode-reloaded]]`
- Created entity: `[[kit-langton]]`
- Created concept: `[[replayable-state-transformations]]`
- Updated entity: `[[opencode]]`
- Updated concepts: `[[coding-harness]]`, `[[plugin-manager]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** rebuild จากฐานสะอาดตัด bug ที่ผูกกับประวัติ เช่น refresh เขียนทับ policy, record ที่ต้นทางลบแล้วยังค้าง และ operation ที่ไม่ idempotent สะสมผล แต่ลำดับ transformation ยังสำคัญ คำว่า deterministic ใช้ได้เมื่อ starting state, data และลำดับเหมือนเดิมเท่านั้น External input กับ side effect ยังเปลี่ยนผลได้ และ hot reload ไม่ใช่ security boundary สำหรับ executable plugin code

**Provenance:** ดึง public HTML จาก https://anoma.ly/notes/opencode-reloaded/ เมื่อ 2026-09-22 หน้า article ระบุวันเผยแพร่ 2026-09-21 ส่วนหน้า index ของ opencode notes ระบุว่าเป็นบทความโดย Kit Langton แหล่งนี้มี code example และคำอธิบาย architecture แต่ไม่มี benchmark, rollback contract, failure atomicity หรือ plugin security model ไม่ได้เก็บสำเนาลง `raw/` และรักษาการแก้ไขค้างเดิมไว้

## [2026-09-24] ingest | Companies Use AI Productively but People Can't Keep Up
สรุปโพสต์ Facebook จาก `@teepagorn` เป็น `[[teepagorn-claude-code-adoption-nobody-reading]]` ผู้เขียนเล่าต่อเคส voxium ที่ Simon Willison หยิบมาแปะ บริษัทใหญ่ที่ทุก level ทำ spec, code, test, ticket และ report ผ่าน Claude Code tool ทำได้ตามสัญญา แต่องค์กรเอาความเร็วไปเพิ่มเป้า คนทำงาน 12-13 ชั่วโมง "just to press enter" และ "Nobody is reading anything." แก่นที่ต่อยอดได้คือ ถ้าทุกชั้นมาจาก AI ตัวเดียว คนอยู่ทุกขั้นได้โดยไม่เข้าใจสักขั้น test กับ code อาจผิดด้วย assumption เดียวกัน และความรู้ของทีมไปกระจายอยู่ใน session แทน
- Created source: `[[teepagorn-claude-code-adoption-nobody-reading]]`
- Updated concepts: `[[ai-work-intensification]]`, `[[comprehension-debt]]`, `[[cognitive-surrender]]`, `[[quality-proxy-collapse]]`, `[[skill-atrophy]]`, `[[tokenmaxxing]]`, `[[engineering-role-shift]]`
- Updated entity: `[[simon-willison]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** ผู้เขียนชอบ Claude Code มากและได้ความเร็วจริงในงานส่วนตัว ปัญหาที่เล่าจึงอยู่ที่การจัดสรร productivity gain ขององค์กร ไม่ใช่ตัว tool คำว่ายุค tokenmaxxing "ผ่านพ้นมาแล้ว" ขัดกับหน้า `[[tokenmaxxing]]` ที่ยังถือเป็นความเสี่ยงปัจจุบัน เก็บเป็นคำถามเปิด ไม่เขียนทับ ข้อที่ว่า judgement ของ senior ยังอยู่แต่ไม่ถ่ายทอดเป็นการคาดการณ์ของผู้เขียน

**Provenance:** ผู้ใช้ส่ง text ของโพสต์มาพร้อม URL หน้า profile `https://www.facebook.com/teepagorn` ไม่มีชื่อผู้เขียน วันที่ permalink หรือลิงก์โพสต์ของ Simon และ voxium เนื้อหาเป็นเรื่องเล่าซ้อนสามชั้น ตัวเลข 12-13 ชั่วโมงและระดับ L1-L7 เก็บเป็น claim ของ voxium ไม่ได้สร้าง entity ให้ voxium หรือผู้เขียนเพราะมีข้อมูลไม่พอ ไม่แก้ไฟล์ใน `raw/`

## [2026-09-30] ingest | Engineering the harness: A practical pattern for reliable coding agents
สรุปบล็อกของ Thoughtworks โดย Jaya Simha Reddy Nandyala กับ Prabina Pani (เผยแพร่ 2026-09-29) เป็น `[[engineering-the-harness-thoughtworks]]` บทความเปิดด้วยอาการ "locally correct, but systemically destructive" แล้วเสนอ harness สองชั้น คือ guides ก่อนลงมือ (คำสั่งตาม path, tool แบบ least-privilege, explicit default แทนการเดา, ยืนยันเฉพาะเรื่องที่ลามไกล) กับ sensors หลังลงมือ (ตรวจอัตโนมัติ, silent success / verbose failure, เลื่อนกฎจาก prose ไปเป็น lint/type check/architecture test) คั่นด้วยด่านคนเฉพาะจุด ตัวอย่างคือ rename `discount_rate` ข้ามสาม microservice และ pipeline ANALYZE → BLUEPRINT → RED → GREEN → REFACTOR → REVIEW ปิดด้วยการดูแล harness เป็นซอฟต์แวร์: version control, peer review, "earn every rule" และ refactor ต่อเนื่อง
- Created source: `[[engineering-the-harness-thoughtworks]]`
- Created concepts: `[[blast-radius-gates]]`, `[[silent-success-verbose-failure]]`
- Updated concepts: `[[harness-guides-sensors]]`, `[[harness-ratchet]]`, `[[instruction-budget]]`, `[[progressive-disclosure]]`, `[[coding-harness]]`, `[[code-knowledge-graphs]]`, `[[agentic-code-review]]`, `[[policy-as-code-for-agents]]`
- Updated entity: `[[thoughtworks]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** Thoughtworks ใส่ blocking gate ใน harness เมื่อผลกระทบข้ามหลาย repo แต่ Cursor (`[[what-weve-learned-building-cloud-agents]]`) ย้าย logic multi-repo ออกจาก harness ไปให้ agent ตัดสินเอง และเตือนว่า cloud agent ที่รอ permission อาจค้างเป็นชั่วโมง ไม่มีแหล่งไหนวัดเทียบกัน เก็บเป็นคำถามเปิดใน `[[blast-radius-gates]]` อีกข้อคือ REVIEW loop ของ Thoughtworks ยังพึ่ง test ที่ AI เขียน ซึ่ง Böckeler เตือนว่ายังไม่ดีพอสำหรับ behaviour harness และเคส voxium ชี้ว่า test กับ code อาจเชื่อ assumption ผิดเดียวกัน บทความแยก test agent กับ implementer agent แต่ไม่ได้แสดงว่าแยกแล้วกันได้ นอกจากนี้บทความนับ "ยืนยันเฉพาะเรื่องที่ลามไกล" ทั้งเป็น guide pattern และเป็นชั้นที่สาม wiki อ่านว่าเป็นกลไกเดียวกันมองสองมุม

**Provenance:** ผู้ใช้ส่งเนื้อบทความ ชื่อ URL และผู้เขียนมาให้ วันเผยแพร่ 2026-09-29 ดึงจากหน้าเว็บตอน ingest หน้าเว็บไม่ระบุตำแหน่งงานของผู้เขียน เลยไม่ได้สร้าง entity ให้ผู้เขียนทั้งสอง (มีข้อมูลแค่ชื่อ และเพิ่งเจอในแหล่งเดียว) ตัวอย่างในบทความเป็นภาพสมมติ ไม่มีตัวเลขจาก production ระหว่างทางแก้คำภาษาเวียดนามที่หลุดมาใน `[[code-knowledge-graphs]]` ("chuỗi phụ thuộc" → "สาย dependency") ไม่แก้ไฟล์ใน `raw/`

## [2026-10-01] lint | เลิกแปล harness เป็น "บังเหียน"
ผู้ใช้ชี้ว่า "วางบังเหียนให้" ไม่ใช่คำที่ใช้กับศัพท์เทคนิค คำว่า harness ในบริบท AI agent เป็นศัพท์เทคนิค ให้คงเป็นภาษาอังกฤษ แก้ H1 ของ `[[engineering-the-harness-thoughtworks]]` เป็น "ออกแบบ harness ให้ไว้ใจ coding agent ได้" และ H1 ของ `[[the-harness-is-the-backend]]` เป็น "ให้ backend ทำหน้าที่ harness ไปในตัว" แก้หัวข้อและประโยคที่ใช้ "บังเหียน" แทน harness ใน `[[harness-engineering]]`, `[[harness-guides-sensors]]`, `[[token-billionaire]]`, `[[thclaws-announcement-panutat]]`, `[[iii-triple-i]]`, `[[ryan-lopopolo]]`, `[[panutat-tejasen]]` ส่วนที่เป็นคำพูดตรงของ Panutat และภาพเปรียบ "ม้าป่ากับบังเหียน" ของเขายังคงไว้ แต่เขียนให้ชัดว่าเป็นภาพเปรียบของ Panutat ไม่ใช่คำแปลของศัพท์ entry เก่าใน log ไม่แก้ เพราะ log เป็น append-only

## [2026-10-07] ingest | What is Codemode
สรุปบล็อกของ Armin Ronacher (เผยแพร่ 2026-10-06) เป็น `[[what-is-codemode-armin-ronacher]]` Pi 1.0 เพิ่ม MCP ผ่าน Codemode Armin อธิบายว่าไม่ได้กลับลำจากโพสต์ปีก่อนที่เชียร์ CLI/script เพราะ bash ต่อได้แค่โปรแกรมที่รันได้ งานที่ต้องแตะ harness เช่น ฉีดรูปเข้า protocol, สั่ง subagent หรือเรียก model อื่น ต้องอยู่อีกฝั่ง เขาแยก brain (harness ที่เชื่อถือได้) กับ hands (execution environment) แล้ววาง Codemode ไว้ฝั่ง harness บน QuickJS ใน WASM ที่ไม่มี network/FS/timer ตัวอย่างจาก session จริง: สร้างรูป, ใช้ Jev จำแนก GitHub issue 100 ตัว, ขับเกมรถถัง 30 รอบ, เรียก Sentry MCP แล้วชี้ปัญหา Codemode ซ้อน Codemode ของ Cloudflare MCP กับสี่ข้อที่อยากได้จาก MCP server
- Created source: `[[what-is-codemode-armin-ronacher]]`
- Created concepts: `[[codemode]]`, `[[harness-vs-execution-environment]]`
- Updated concepts: `[[model-context-protocol]]`, `[[progressive-disclosure]]`, `[[durable-execution]]`, `[[system-one-models]]`, `[[agent-runtime-untrusted]]`, `[[coding-harness]]`
- Updated entities: `[[armin-ronacher]]`, `[[pi-agent]]`, `[[earendil]]`, `[[jev]]`, `[[typesafe-ai]]`, `[[cloudflare]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** หน้า `[[pi-agent]]` เดิมบอกว่า Pi ไม่มี MCP ตามคำของ Mario บทความนี้บอกว่า Pi 1.0 เพิ่ม MCP แล้ว แต่ไม่ฉีด MCP tool เข้า context จึงยังตรงกับเหตุผลเดิม บันทึกเป็นการเปลี่ยนแปลงตามเวลา ไม่ลบข้อความเดิม บทความไม่ได้บอกว่า MCP อยู่ใน core หรือเป็น extension อีกข้อคือ sandbox ของ Codemode กั้นแค่ตัว code ส่วน tool ที่ code เรียกยังใช้สิทธิ์ของ tool นั้น ตัวอย่างทั้งหมดคัดมาจาก session ของผู้เขียน ไม่มีตัวเลขเรื่อง token หรือ success rate

**Provenance:** ดึง public HTML จาก https://lucumr.pocoo.org/2026/10/6/codemode/ เมื่อ 2026-10-07 metadata ระบุผู้เขียน Armin Ronacher และวันเผยแพร่ 2026-10-06 code ในบทความยืนยันชื่อชนิดคำถาม `choice`/`score` ของ Jev แต่ไม่มี `noul` การที่ Gondolin เป็นของ Earendil อนุมานจากโดเมน `earendil-works.github.io` เท่านั้น ไม่ได้สร้าง entity ให้ Gondolin หรือ Sentry เพราะถูกกล่าวถึงครั้งเดียว โพสต์เก่าของ Armin ที่อ้างถึงยังไม่ได้ ingest ไม่ได้เก็บสำเนาลง `raw/`

## [2026-10-11] maintenance | เร่ง ingest ด้วย scripts/wiki.py และย่อ hotcache
ย่อ `hotcache.md` จาก ~101 KB (ราว 41k tokens) เหลือ ~5 KB เก็บแค่สถานะ, วิธีทำงาน, ข้อตกลงที่ยังใช้ และงาน 5 ครั้งล่าสุด ประวัติเก่ามีใน log อยู่แล้ว เพิ่ม `scripts/wiki.py` (`related`, `index-set`, `log-append`, `check`, `stats`) จะได้ไม่ต้องอ่าน index กับ log ทั้งไฟล์ แล้วแก้ขั้นตอน Ingest/Query/Lint และรูปแบบ log ใน `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` ให้ตรงกัน
- Created entity: `[[vercel]]` (index ชี้ไปแต่ยังไม่มีหน้า)
- Index: เพิ่ม 12 หน้าที่ตกหล่น (`[[agent-client-protocol-docs]]`, `[[matt-pocock-agent-workflow]]`, `[[piyalitt-gpt-5-5-launch]]`, `[[thariq-html-effectiveness]]`, `[[twenty-two-diary-rashford-barcelona]]`, `[[why-im-against-claude-codes-grep-only-retrieval]]`, `[[claude-context]]`, `[[marcus-rashford]]`, `[[twenty-two-diary]]`, `[[ai-3d-workflow]]`, `[[ai-orchestrator]]`, `[[claude-code-remote-surfaces]]`)
- Fixed: escape `|` ในตาราง 4 หน้า, คำต่างภาษาที่หลุดใน `[[ai-3d-workflow]]` (перевірка, 補, gro gro) และ `[[claude-opus-4-7]]` (trả về), เติม created/updated ให้ source เก่า 2 หน้า

**ย้ายมาจาก hotcache:** 2026-06-28 เคยรีวิว thread Codex quality-of-life ของ OpenAI Developers บน X โดยไม่ได้สร้างหน้า ความเสี่ยงที่เห็นคือ navigation rail กับ hover-reveal อาจกดโดนโดยไม่ตั้งใจ, หายาก หรือมีปัญหา accessibility, การแก้ zoom ต้องมี regression test, copy/paste Markdown และ paste ขนาดใหญ่มี edge case ด้าน security/performance, และคำบ่นเรื่อง support ใน reply ทำให้คนเชื่อใจน้อยลง

**ยังค้าง (ต้องให้ผู้ใช้ตัดสิน):** slug ชนกัน 3 คู่ (`advisor-strategy`, `gitnexus`, `holographic-ui` มีทั้งใน sources และ concepts/entities), wikilink ที่ชี้ไปหน้าที่ยังไม่มี 70 จุด, orphan 26 หน้า

## [2026-10-23] ingest | There's never been a better time to go into math
สรุปวิดีโอ 3Blue1Brown (เผยแพร่ 2026-10-16) เป็น `[[never-been-better-time-to-go-into-math-3blue1brown]]` เขาแยกคณิตศาสตร์เป็นงาน คุณค่า และเงินทุน แล้วสมมติทีละขั้นว่าเครื่องเก่งกว่าคนในการพิสูจน์ ตั้งคำถาม สร้างทฤษฎี จนถึงทุกเรื่อง ข้อสรุปคือคุณค่าและเงินทุนแทบไม่สะเทือน สิ่งที่เปลี่ยนคือระบบเครดิต เพราะ proof กลายเป็นข้อมูลดิบ ไม่ใช่ตัวแทนของความเข้าใจ เขาแนะนำนักศึกษาให้ฝึกพูดต่อหน้าคน และชวนเพื่อนไปเดินคุยกันว่ารักอะไรในคณิตศาสตร์
- Created source: `[[never-been-better-time-to-go-into-math-3blue1brown]]`
- Created entity: `[[3blue1brown]]`
- Created concepts: `[[proof-as-raw-data]]`, `[[career-value-stack]]`
- Updated concepts: `[[jagged-intelligence]]`, `[[skill-atrophy]]`, `[[creative-ownership]]`, `[[research-taste]]`, `[[taste-paradox]]`, `[[ai-slop]]`, `[[quality-proxy-collapse]]`
- Updated entities: `[[openai]]`, `[[google-deepmind]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** 3B1B คาดว่าคำอธิบายจาก model จะสะอาดขึ้นแบบที่เขาเห็นว่า code สะอาดขึ้น แต่ `[[make-it-simpler]]` กับ `[[eternal-sloptember]]` เล่าอีกด้าน บันทึกเป็นคำถามเปิดใน `[[ai-slop]]` ไม่ได้ตัดฝั่งใด

**Provenance:** ผู้ใช้ส่ง description และ transcript (auto-caption) มาให้ วันเผยแพร่ดึงจาก metadata หน้า YouTube ผลงาน AI ที่อ้างถึง (DeepMind IMO geometry, Navier-Stokes ของ OpenAI, Erdős problems) เป็นคำเล่าของผู้พูด ยังไม่ได้ตรวจ ชื่อ "Konstantin Kogler" มาจาก transcript ผู้สร้างช่อง Grant Sanderson เติมจากความรู้ทั่วไป ไม่ได้สร้าง entity ให้คนที่ถูกพูดถึงครั้งเดียว

## [2026-10-26] ingest | คณิตศาสตร์สร้างโลกได้ยังไง | Math of Procedural Generation
สรุปคลิป DekWit (เผยแพร่ 2026-09-12) เป็น `[[math-of-procedural-generation-dekwit]]` คลิปอธิบายว่าโลกในเกมเป็นฟังก์ชัน ไม่ใช่ข้อมูล: seed เข้า LCG, No Man's Sky ใช้ seed ซ้อนชั้น, Perlin noise กับ fractal noise ปั้นภูเขา, density function ทำถ้ำ (Minecraft 1.18 และดาวทรงกลม), domain warping ทำให้ภูเขาดูจริง แล้วเทียบกับ Terraria ที่สร้างโลกทีละขั้นแลกกับโลกที่มีขอบ
- Created source: `[[math-of-procedural-generation-dekwit]]`
- Created entities: `[[dekwit]]`, `[[minecraft]]`, `[[no-mans-sky]]`, `[[terraria]]`
- Created concepts: `[[procedural-generation]]`, `[[pseudorandom-number-generator]]`, `[[perlin-noise]]`, `[[fractal-noise]]`, `[[density-function-terrain]]`, `[[domain-warping]]`
- Updated `[[index]]` and `hotcache.md`

**เรื่องที่เก็บไว้ทั้งสองด้าน:** คลิปบอกว่า Minecraft ก่อน 1.18 ใช้ heightmap แต่ blog ของ Notch ปี 2011 เล่าว่าเปลี่ยนไปใช้ 3D noise แบบ density ตั้งแต่ช่วงแรก บันทึกเป็นคำถามเปิดใน `[[density-function-terrain]]`

**Provenance:** ผู้ใช้ส่ง description และ transcript (auto-caption เพี้ยนมาก แก้ชื่อเฉพาะแล้ว) วันเผยแพร่ดึงจาก metadata หน้า YouTube สิ่งที่ตรวจแล้วคือ 2^64 (คลิปพูดผิดเป็น "18 ล้านล้าน"), `java.util.Random` ที่ใช้ seed 48 bit, noise caves ใน snapshot 21w06a และขนาดโลก Terraria ส่วนที่ยังไม่ได้ตรวจคือขนาดไฟล์ No Man's Sky กับวิธีปั้นดาวจริง ไม่ได้สร้าง entity ให้ Ken Perlin กับ Notch

## [2026-11-05] ingest | Critical Thinking When Agents Do the Work
อ่าน X Article ของ Addy Osmani ผ่าน FxTwitter API และเพิ่ม [[critical-thinking-when-agents-do-the-work-osmani]]. อัปเดต [[cognitive-surrender]], [[comprehension-debt]], [[addy-osmani]] พร้อม index และ hotcache; แยกมุมใหม่เรื่องความไว้ใจและการสร้างความเข้าใจกลับจากคำอธิบายเก่าเรื่อง attention หมด. X เปิดตรง ๆ ตอบ 403; ไม่ได้ตรวจงานวิจัยที่บทความอ้างหรือถอดภาพประกอบ.

## [2026-11-05] edit | Natural Thai wording for Osmani critical thinking
เรียบเรียง [[critical-thinking-when-agents-do-the-work-osmani]] ใหม่ตามที่ผู้ใช้ขอ ให้เป็นภาษาไทยที่อ่านเป็นธรรมชาติ พร้อมปรับส่วนที่เพิ่งเพิ่มใน [[cognitive-surrender]], [[comprehension-debt]] และ [[addy-osmani]]. คงสาระ ลิงก์อ้างอิง และข้อจำกัดของแหล่งข้อมูลไว้ พร้อมปรับ index และ hotcache.

## [2026-11-06] ingest | Introducing GPT-6 Cyber
เพิ่ม [[introducing-gpt-6-cyber-openai]] และ [[gpt-6-cyber]] จากประกาศ OpenAI พร้อมตรวจ system card บางส่วนและประกาศแก้ไข Firefox ของ Mozilla. อัปเดต [[openai]], [[model-cyber-capability-emergence]], index และ hotcache; ปรับข้อสรุปเหมารวมเรื่อง emergence โดยคงที่มาของกรณี Mythos. คะแนนยังเป็นผลที่ผู้พัฒนารายงาน ไม่ได้รันทดสอบเอง.

## [2026-11-07] ingest | The Components of Agent Memory
Read Anthropic's full article dated 2026-11-06 and added a Thai source summary plus a memory-hierarchy concept, with primary-source attribution and evaluation limits. Qualified the older wiki-vs-RAG and newer-memory-wins claims, preserving their context.
Created: [[components-of-agent-memory-anthropic]], [[agent-memory-hierarchy]]. Updated: [[dreaming]], [[llm-knowledge-bases]], [[memory-drift]], [[agent-memory-types]], [[compaction]], [[anthropic]], [[claude-managed-agents]], index, and hotcache.
Caveat: Reported experiments were not independently reproduced; figure values use article alt text, and historical product status was not reverified.

## [2026-11-09] ingest | Your Coding Agents Made You a Manager
อ่าน X Article ของ Addy Osmani ผ่าน FxTwitter API และเพิ่ม [[your-coding-agents-made-you-a-manager-osmani]] กับแนวคิด [[managing-coding-agents]]. อัปเดต [[addy-osmani]], [[orchestration-tax]], [[cognitive-surrender]], [[agentic-code-review]], [[loop-engineering]], [[harness-ratchet]], [[git-worktrees]], [[long-running-agents]] และ See also ของ [[critical-thinking-when-agents-do-the-work-osmani]] พร้อม index และ hotcache. X เปิดตรง ๆ ตอบ 403; ไม่ได้ตรวจงานวิจัยที่ Wharton, หนังสือของ Andy Grove หรือถอดภาพประกอบ. ไม่ได้สร้างหน้าแยกให้ Andy Grove เพราะถูกกล่าวถึงครั้งเดียว.

## [2026-11-09] edit | Rewrite Your Coding Agents Made You a Manager
Verified Addy Osmani's X post and article IDs through the full FxTwitter response, then rewrote the existing source summary and concept page instead of creating duplicates. Replaced literal metaphors with concrete Thai instructions, kept the author's claims distinct from independently verified behavior, and corrected the earlier blog's relationship to this article.
Updated: [[your-coding-agents-made-you-a-manager-osmani]], [[managing-coding-agents]], [[agentic-code-review]], [[cognitive-surrender]], [[git-worktrees]], [[harness-ratchet]], [[long-running-agents]], [[loop-engineering]], [[orchestration-tax]], [[addy-osmani]], index, and hotcache. Preserved pre-existing agent-memory corrections and raw files.

## [2026-11-09] edit | Replace vague Thai in Addy Osmani pages
Replaced the unclear introduction to [[addy-osmani]] with the actual activities his articles discuss, and rewrote the page's abstract metaphors as explicit actions. Rechecked the full coding-agent management article against the source and reviewed all eight related additions; clarified who runs tests, who reviews code, what work may change, and when people decide.
Updated: [[addy-osmani]], [[your-coding-agents-made-you-a-manager-osmani]], [[managing-coding-agents]], [[agentic-code-review]], [[long-running-agents]], [[loop-engineering]], [[orchestration-tax]], index, and hotcache. Kept source qualifications and figures, and preserved separate agent-memory corrections.

## [2026-11-15] ingest | All Code Is Slop (Except Mine) — Lauren Tan
สรุป talk ของ Lauren Tan (poteto, ทีม Grok Bot) บนเวที AI Engineer เป็น [[all-code-is-slop-except-mine-lauren-tan]] แก่นคือแก้ agent ทุกครั้งให้จบที่ deterministic check หรือ API design แทนการเพิ่มกฎเป็น prose แบน comment 99% เพราะ agent ใช้เป็นที่เขียนข้ออ้าง และให้ review เหลือแค่ดู verification artifact (runtime, TLA+, Lean, PBT ด้วย Bombadil) ผู้ใช้ส่งมาแค่ URL จึงดึง metadata กับ auto-caption ด้วย yt-dlp

สร้าง: [[all-code-is-slop-except-mine-lauren-tan]], [[lauren-tan]], [[grok-bot]], [[pstack]], [[organic-architecture]], [[agent-trust-pyramid]], [[runtime-verification]], [[formal-verification]]
อัปเดต: [[harness-ratchet]], [[harness-guides-sensors]], [[agentic-code-review]], [[orchestration-tax]], [[agent-experience]], [[software-entropy]], [[property-based-testing]], [[vibecoded-slop]], [[verifiability]], [[cursor]], [[electron]]

**Caveats:** ตัวเลข 3,000/11,000 PR, revert 0.5% และ performance เป็นคำบอกเล่าบนเวที; ชื่อคลิปเขียน "SpaceXSI" แต่ข่าวใช้ SpaceXAI; ค้นไม่เจอ tweet ของ Cindy (70% token ไปที่ verification); บันทึกข้อขัดแย้งกับ Mario Zechner เรื่องต้องอ่านทุกบรรทัดในงาน critical

## [2026-11-17] ingest | Matt Pocock Technology Assessment Prompt
Ingested the user-provided X screenshot into a Thai source summary and an evidence-based technology assessment concept. Updated Matt Pocock, Agent Experience, and Throwaway Prototyping with reciprocal context. Publication date and permalink are unknown; the screenshot supplies a prompt, not verified XState release information or PoC results.

## [2026-12-04] ingest | Freehand: The Bitter Lesson Comes to Agent Harnesses
อ่าน arXiv:2612.02442v1 ทั้งฉบับ (HTML และ PDF) แล้วสรุปเป็น [[freehand-bitter-lesson-agent-harnesses]] พร้อมหน้าผลิตภัณฑ์ [[freehand]]. อัปเดต [[bitter-lesson]], [[coding-harness]], [[compaction]], [[terminalbench]], [[microsoft]], [[mini-swe-agent]], [[pi-agent]], [[openai-codex]], [[claude-code]], [[opencode]], index และ hotcache.
ตัวเลขเป็นผลที่ผู้เขียนรายงาน ไม่ได้รัน benchmark ซ้ำ. ไม่ได้สร้างหน้าผู้เขียนสิบคนเพราะแต่ละชื่อปรากฏครั้งเดียว.

## [2026-12-17] ingest | Gemini Titanium (Google DeepMind)
Ingest ประกาศ Gemini Titanium ของ Google DeepMind (Raluca Ada Popa, 2026-12-16): model ไซเบอร์ฝั่งป้องกันที่ฝึกเฉพาะทาง เปิดเฉพาะ tier Fairwind Beacon พร้อมผลจาก Chrome/CodeMender, Wiz, Mandiant, SecOps และ benchmark เจ็ดด้าน เพิ่ม concept เทียบการคัดผู้ใช้ของสาม lab และสาย AI หา–พิสูจน์–แก้ช่องโหว่
Created: [[gemini-titanium-frontier-cyber-defense]], [[gemini-titanium]], [[fairwind-program]], [[codemender]], [[wiz]], [[vetted-access-cyber-models]], [[ai-vulnerability-discovery]]; raw `raw/gemini-titanium-frontier-cyber-defense.md`.
Updated: [[google-deepmind]], [[google]], [[google-cloud]], [[model-cyber-capability-emergence]], [[gpt-6-cyber]], [[project-glasswing]], [[claude-mythos-preview]], [[agent-runtime-untrusted]], [[benchmark-contamination]], [[introducing-gpt-6-cyber-openai]].
Caveat: ทุกตัวเลขเป็น vendor-reported หลายชุดเป็น benchmark ภายใน ไม่ได้ถอดค่าจากกราฟ
