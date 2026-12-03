# ai-lab

![tests](https://github.com/sebasbecerra70/ai-lab/actions/workflows/test.yml/badge.svg)

**Applied AI across operations, product, and business.** Small, working projects that use current AI and ML techniques on real business problems in data center operations, product management, business development and supply chain. Techniques include RAG, tool-calling agents, MCP servers, LLM evals, structured extraction, classic ML and optimization.

Each project is self-contained and has:
- a README covering the problem, why it matters, the architecture and how to run it;
- tests that run **offline**. LLM calls go through a small `LLMClient` interface with a deterministic mock, and setting `ANTHROPIC_API_KEY` switches to real model calls;
- standard-library-first code that's easy to read in one sitting.

## Projects
<!-- INDEX:START -->
| Date | Project | Technique | Domain | Stack |
|------|---------|-----------|--------|-------|
| 2026-10-05 | [SOP RAG Assistant](projects/2026-10-05-sop-rag-assistant): cited Q&A over warehouse SOPs | RAG, grounding guardrails | Supply Chain | Python |
| 2026-10-05 | [Tool-Calling Ops Agent](projects/2026-10-05-tool-calling-agent): Agent loop that answers ops questions with calculator, lookup and unit tools | tool-calling agent | AI Engineering | Python |
| 2026-10-06 | [Data Center Capacity Planner](projects/2026-10-06-datacenter-capacity-planner): Power, cooling and space headroom per hall with a run-out forecast | scenario simulation | Data Center Ops | Python |
| 2026-10-07 | [Feature Request Clustering](projects/2026-10-07-feature-request-clustering): TF-IDF + k-means groups feature requests; an LLM names each theme | TF-IDF, k-means, LLM labeling | Product | Python |
| 2026-10-08 | [Explainable Lead Scoring](projects/2026-10-08-lead-scoring-model): From-scratch logistic regression that scores B2B leads and says why | logistic regression | Business Development | Python |
| 2026-10-09 | [Invoice Extraction with Guardrails](projects/2026-10-09-invoice-extraction): LLM pulls invoice fields to a JSON schema; validation and regex catch errors | LLM structured extraction | Supply Chain | Python |
| 2026-10-10 | [LLM Eval Harness](projects/2026-10-10-llm-eval-harness): Code-defined test cases, four grader types and a CI gate for LLM apps | LLM evaluation, LLM-as-judge | AI Engineering | Python |
| 2026-10-11 | [Alert Triage Assistant](projects/2026-10-11-alert-triage-assistant): Dedupes and correlates monitoring alerts, scores severity, drafts on-call notes | topology correlation + LLM summary | Data Center Ops | Python |
| 2026-10-12 | [RICE Prioritizer](projects/2026-10-12-rice-prioritizer): RICE scores, Monte Carlo rank confidence and a capacity-aware roadmap | scoring model, Monte Carlo sensitivity | Product | TypeScript |
| 2026-10-13 | [RFP Answer Drafter](projects/2026-10-13-rfp-answer-rag): RAG over past proposals drafts cited RFP answers or routes them to SMEs | RAG (BM25) with confidence threshold | Business Development | Python |
| 2026-10-14 | [Demand Forecasting Baselines](projects/2026-10-14-demand-forecasting): Naive, moving average, Holt-Winters and Croston, compared by backtest WAPE | time-series forecasting, backtesting | Supply Chain | Python |
| 2026-10-15 | [Inventory MCP Server](projects/2026-10-15-mcp-server-inventory): Dependency-free MCP server exposing inventory tools and resources over stdio | Model Context Protocol (JSON-RPC 2.0), tool schemas | AI Engineering | TypeScript |
| 2026-10-16 | [Rack Placement Optimizer](projects/2026-10-16-rack-placement-optimizer): Bin-pack servers into racks under power, U-space and anti-affinity rules | bin-packing heuristics (FFD, BFD, consolidation pass) | Data Center Ops | Python |
| 2026-10-17 | [A/B Test Analyzer](projects/2026-10-17-ab-test-analyzer): Z-tests, confidence intervals, power planning and SRM checks for experiments | frequentist hypothesis testing, power analysis, chi-square SRM | Product | Python |
| 2026-10-18 | [CRM Pipeline Forecast](projects/2026-10-18-crm-pipeline-forecast): Stage-weighted and Monte Carlo quarterly forecast with deal-aging decay | empirical stage conversion, Monte Carlo simulation | Business Development | Python |
| 2026-10-19 | [Delivery Route Optimizer](projects/2026-10-19-route-optimization): Capacitated vehicle routing with Clarke-Wright savings and 2-opt | Clarke-Wright savings heuristic, 2-opt local search | Supply Chain | Python |
| 2026-10-20 | [LLM-as-Judge with Bias Checks](projects/2026-10-20-llm-as-judge): Pairwise and rubric LLM judging with position-swap and human agreement stats | LLM-as-judge, position-bias swap, Cohen's kappa | AI Engineering | Python |
| 2026-10-21 | [Incident Postmortem Generator](projects/2026-10-21-incident-postmortem-generator): Merge logs and incident chat into a timeline, then draft a blameless postmortem | log parsing, event classification, grounded LLM drafting with checks | Data Center Ops | Python |
| 2026-10-22 | [PRD Drafter](projects/2026-10-22-prd-drafter): Structured PM interview, LLM-filled PRD template and a completeness checker | structured elicitation, templated LLM generation, rule-based doc linting | Product | TypeScript |
| 2026-10-23 | [Account Research Agent](projects/2026-10-23-account-research-agent): Tool-using agent reads company profiles and writes a cited account brief | multi-step tool-calling agent, BM25 search, citation grounding check | Business Development | Python |
| 2026-10-24 | [Inventory Reorder Agent](projects/2026-10-24-inventory-reorder-agent): Reorder points and EOQ drive PO proposals routed by approval thresholds | safety stock / ROP / EOQ, policy-gated agent with LLM memos | Supply Chain | Python |
| 2026-10-25 | [Prompt Injection Guardrails](projects/2026-10-25-prompt-injection-guardrails): Input/output guard pipeline: injection scoring, PII redaction, tool allow-list | heuristic injection detection, PII redaction, policy-checked tool calls | AI Engineering | Python |
| 2026-10-26 | [Disk Failure Prediction](projects/2026-10-26-disk-failure-prediction): Logistic regression on SMART-like telemetry with a cost-optimal alert threshold | logistic regression, precision/recall at threshold, cost curve | Data Center Ops | Python |
| 2026-10-27 | [Review Sentiment Insights](projects/2026-10-27-review-sentiment-insights): Lexicon sentiment and aspect extraction rank pain points; an LLM writes the brief | lexicon sentiment with negation, aspect extraction, grounded LLM summary | Product | Python |
| 2026-10-28 | [Pricing Simulator](projects/2026-10-28-pricing-simulator): Price elasticity what-ifs, pocket-price waterfall and discount break-even | log-log elasticity regression, constant-elasticity demand, price waterfall | Business Development | TypeScript |
| 2026-10-29 | [Shipment Delay Risk](projects/2026-10-29-shipment-delay-risk): Boosted decision stumps that score delay risk per lane, carrier and load | AdaBoost decision stump ensemble | Supply Chain | Python |
| 2026-10-30 | [Semantic Search](projects/2026-10-30-semantic-search): Hashed n-gram embeddings, an LSH vector index and BM25 hybrid retrieval | hashed embeddings, BM25, reciprocal rank fusion | AI Engineering | Python |
| 2026-10-31 | [Change Risk Scorer](projects/2026-10-31-change-risk-scorer): Scores change requests on blast radius, rollback and timing for the CAB | dependency-graph failure simulation, Bayesian failure rates, risk matrix | Data Center Ops | Python |
| 2026-11-01 | [Churn Prediction](projects/2026-11-01-churn-prediction): Cohort retention, an early-warning churn model and its top drivers | cohort analysis, logistic regression | Product | Python |
| 2026-11-02 | [Outreach Personalization](projects/2026-11-02-outreach-personalization): LLM-drafted prospect emails gated by an eval suite with a revise loop | LLM generation, rule-based evals, critique-and-revise | Business Development | Python |
| 2026-11-03 | [Meeting Action Items](projects/2026-11-03-meeting-action-items): Owners, due dates and decisions from meeting notes, exported as a checklist | LLM structured extraction with schema validation and regex fallback | Operations | TypeScript |
| 2026-11-04 | [Model Router](projects/2026-11-04-model-router): Route prompts to a small or large model by predicted difficulty | logistic regression classifier, cost/quality frontier | AI Engineering | Python |
| 2026-11-05 | [Energy-Aware Job Scheduler](projects/2026-11-05-energy-aware-job-scheduler): Shift batch jobs into cheap or low-carbon hours without missing deadlines | constrained greedy scheduling with capacity, cost/carbon objective | Data Center Ops | Python |
| 2026-11-06 | [User Interview Synthesizer](projects/2026-11-06-user-interview-synthesizer): Tag interview transcripts by theme, build an affinity map, summarize insights | codebook tagging, affinity clustering, citation-checked LLM summary | Product | TypeScript |
| 2026-11-07 | [Partner Fit Scorer](projects/2026-11-07-partner-fit-scorer): Rank potential partners with AHP-derived weights and a robustness check | AHP pairwise weights, multi-criteria scoring, sensitivity analysis | Business Development | Python |
| 2026-11-08 | [Warehouse Slotting Optimizer](projects/2026-11-08-warehouse-slotting): ABC velocity analysis and slot assignment that cuts picker travel | ABC/Pareto analysis, greedy assignment, order-pick route simulation | Supply Chain | Python |
| 2026-11-09 | [Prompt Caching Cost Model](projects/2026-11-09-prompt-caching-cost-model): Simulate LLM token spend with and without prompt caching across traffic patterns | discrete-event simulation of cache TTLs, cost modeling | AI Engineering | TypeScript |
| 2026-11-10 | [SLA Error Budget Calculator](projects/2026-11-10-sla-error-budget): SLO error budgets, burn rates, multi-window alerts and SLA credits | SRE burn-rate math, multi-window alert replay | Data Center Ops | Python |
| 2026-11-11 | [Product Metrics Anomaly Detection](projects/2026-11-11-metrics-anomaly-detection): Find real anomalies in seasonal product KPIs with decomposition and robust z-scores | seasonal decomposition, robust z-score (median/MAD) | Product | Python |
| 2026-11-12 | [Contract Clause Extractor](projects/2026-11-12-contract-clause-extractor): Find, classify and risk-flag contract clauses with an LLM and a rules fallback | LLM structured extraction with validation, regex rules fallback | Business Development | Python |
| 2026-11-13 | [Supplier Risk Scoring](projects/2026-11-13-supplier-risk-scoring): Composite supplier risk index with spend exposure and what-if scenarios | weighted composite index, piecewise scoring, scenario stress testing | Supply Chain | Python |
| 2026-11-14 | [Multi-Agent Planner](projects/2026-11-14-multi-agent-planner): Planner, executor and critic agents coordinating through a shared scratchpad | multi-agent orchestration, tool calling, critic loop, deterministic mock LLM | AI Engineering | Python |
| 2026-11-15 | [Runbook Q&A](projects/2026-11-15-runbook-qa): Step-by-step answers from data center runbooks, with citations and refusals | RAG with BM25, citation validation, safety refusal guard | Data Center Ops | Python |
| 2026-11-16 | [Roadmap Scheduler](projects/2026-11-16-roadmap-scheduler): Schedule a dependency graph of epics under team capacity and find the critical path | topological sort, critical path method, resource-constrained list scheduling | Product | TypeScript |
| 2026-11-17 | [Market Sizing Model](projects/2026-11-17-market-sizing): TAM/SAM/SOM top-down and bottom-up, reconciled, with sensitivity tables | top-down vs bottom-up sizing, tornado and two-way sensitivity analysis | Business Development | Python |
| 2026-11-18 | [Shipping Document Classifier](projects/2026-11-18-document-classifier): Naive Bayes from scratch sorts BOLs, invoices, packing lists and customs docs | multinomial naive Bayes, k-fold cross-validation, confidence-based review queue | Supply Chain | Python |
| 2026-11-19 | [Structured Output Validator](projects/2026-11-19-structured-output-validator): Validate LLM JSON against a schema, repair locally, re-ask with errors | JSON Schema validation, deterministic repair, error-guided retry loop | AI Engineering | TypeScript |
| 2026-11-20 | [IT Ticket Routing](projects/2026-11-20-ticket-routing): TF-IDF centroid classifier routes IT tickets to queues, with a triage fallback | TF-IDF, nearest-centroid (Rocchio) classifier, confidence and margin thresholds | Operations | Python |
| 2026-11-21 | [OKR Reporter](projects/2026-11-21-okr-reporter): Score OKRs from live metrics, forecast quarter-end, draft the status update | pace-adjusted progress, linear trend forecast, grounded LLM narrative | Product | Python |
| 2026-11-22 | [Competitive Intel Digest](projects/2026-11-22-competitive-intel-digest): Diff competitor pricing and pages, rank the changes, write a cited digest | structured pricing diff, noise-filtered text diff, severity rules, cited LLM summary | Business Development | Python |
| 2026-11-23 | [Safety Stock Calculator](projects/2026-11-23-safety-stock-calculator): Safety stock under demand and lead-time variability, with service-level tradeoffs | normal approximation, loss function fill rate, Monte Carlo validation | Supply Chain | Python |
| 2026-11-24 | [Text-to-SQL Analyst](projects/2026-11-24-text-to-sql): Ask questions in English over SQLite with schema grounding and a read-only guard | schema linking, LLM SQL generation, layered read-only guard, error-feedback retry | AI Engineering | Python |
| 2026-11-25 | [Log Anomaly Detection](projects/2026-11-25-log-anomaly-detection): Mine log templates Drain-style and flag new, bursting or silent event types | Drain parse-tree template mining, Poisson/robust z-score frequency anomalies | Data Center Ops | Python |
| 2026-11-26 | [Release Notes Generator](projects/2026-11-26-release-notes-generator): Group conventional commits into user-facing release notes with an LLM polish | conventional-commit parsing, semver inference, guarded LLM rewrite | Product | TypeScript |
| 2026-11-27 | [Sales Call Summarizer](projects/2026-11-27-sales-call-summarizer): Extracts MEDDIC from sales calls with verified quotes and scores deal health | LLM structured extraction with evidence verification, weighted health scoring | Business Development | Python |
| 2026-11-28 | [Dock Door Scheduler](projects/2026-11-28-dock-scheduling): Assigns truck appointments to dock doors to cut yard wait and detention | greedy construction + local search | Supply Chain | Python |
| 2026-11-29 | [RAG Chunking Benchmark](projects/2026-11-29-rag-chunking-benchmark): Fixed, sentence and heading chunking scored on recall@k with labeled questions | BM25 retrieval evaluation, recall@k and MRR | AI Engineering | Python |
| 2026-11-30 | [Hardware Refresh Planner](projects/2026-11-30-hardware-refresh-planner): Server lifecycle and TCO model that picks which cohorts to refresh under budget | TCO/NPV model + knapsack DP + wait-for-next-gen option | Data Center Ops | Python |
| 2026-12-01 | [Bandit Experiments](projects/2026-12-01-bandit-experiments): Epsilon-greedy, UCB1 and Thompson sampling vs an A/B test, compared on regret | multi-armed bandits + Monte Carlo simulation | Product | TypeScript |
| 2026-12-02 | [Discount Approval Agent](projects/2026-12-02-discount-approval-agent): Deal desk agent: policy rules, escalation, win-rate model, checked LLM memo | rules engine + logistic regression + grounded LLM memo | Business Development | Python |
| 2026-12-03 | [KPI Narrator](projects/2026-12-03-kpi-narrator): KPI table to executive summary: variance analysis, LLM narrative, number checks | price-volume-mix variance + LLM narrative with faithfulness check | Operations | Python |
<!-- INDEX:END -->

## How projects are published
Projects are built and tested in batches, then queued in [`upcoming/`](upcoming). A scheduled GitHub Action ([`publish.yml`](.github/workflows/publish.yml)) releases one per day. It re-runs the project's tests, moves it into `projects/` and adds it to the index. Projects are built with AI assistance (Claude).

Conventions for adding a project are in [CONVENTIONS.md](CONVENTIONS.md).
