# Scope of the guide

**Written on 2026-12-10, reviewed and validated by the editor on 2026-12-15** (readers, decisions, what earns a
place, size, the confidential offers page, the datacenter blueprint); two points stay open at the end. What the guide is for, whom it
serves, what earns a place in it and what does not. The pruning check of `vault-watch-agent` reads this file (`[rules] scope` in
`vault-watch.toml`) and lists what the guide could drop; an addition should pass the same test before it is written.
Not reader-facing: the public statement is `projet/guide.md`.

## Who the guide serves

Three readers, who land on a page straight from a search engine (`editorial-basics.md`):

- **A, the decision maker**: the manager of an SME, a practice or a public body who wonders whether AI run on their
  own machines answers their confidentiality and cost constraints. They read the « En bref », the blueprint table,
  the cost comparison and the pages on sovereignty.
- **B, the implementer**: a developer or an administrator new to local AI, who sizes an installation, deploys it and
  keeps it running.
- **C, the general public** (added by the editor on 2026-12-15): anyone who uses an online assistant and wonders what
  becomes of what they type, and the AI enthusiast who wants to keep control of their data and tools rather than hand
  it to the large providers. They read the confidentiality chapter (`07-confidentialite/`), the lexicon and the
  « En bref » of the other pages, which are written without assuming a technical background. The body of the
  technical chapters stays written for B.

Not served: researchers, people who train models from scratch, operators of very large clusters, hobbyists who
compare benchmark scores.

## The decisions it helps with

1. **Whether handing your data to a large online provider is a risk**: what these services keep, reuse, have read by
   people and disclose, and what a local model changes.
2. **Local or not**: confidentiality, the legal framework, and the cost against an online API.
3. **Which architecture**: one of the four blueprints, by number of users, model size and budget.
4. **Which hardware**: memory first (unified memory, VRAM, bandwidth), then the machines and cards a reader can buy
   today.
5. **Which software**: inference engine, model family and size, quantization, RAG, clustering, and when fine-tuning
   is worth it.
6. **Which assistant or agent on top**, and what it is allowed to do with the data.
7. **How to run it safely**: security, monitoring, evaluation, migration.
8. **What the law requires** of an organisation in France and in the European Union (GDPR, AI Act, health data,
   qualified hosting), with the dates the obligations apply.

## What earns a place

- What changes one of these decisions: a limit, a figure used to size, a price that moves a break-even point, a
  risk, an obligation.
- What lets a reader run a good model on the cheapest hardware that does the job, with the least friction, while
  keeping the most control over their data: the cheaper tier that is enough, the engine or the setting that makes a
  small machine usable, the default that sends data out and how to close it. The choice and the setting that
  matters, not the installation steps.
- The physics behind a sizing rule (why memory decides), explained once, in the foundations.
- For each choice, the option the guide recommends and the alternatives a reader will really be offered or already
  owns, with what separates them. A few, not all.
- A tool sheet (`solutions/`) only for a tool that meets the conditions its comparison page states (« Ce qui donne
  droit à une fiche »: a living project, an open licence, a local model without an account). The others hold in one
  line of the comparison table.
- A security advisory for as long as a version the guide still allows is affected. A legal obligation for as long as
  it is in force or announced.
- A piece of news (a release, an announcement, a study) when it changed one of the decisions: a new memory tier, a
  price break, a new obligation, a risk nobody had described.
- A lexicon entry for a term the chapter pages use and their reader (B, or C in the confidentiality chapter) cannot
  be assumed to know.
- The page that lists who sells confidential AI offers (`07-confidentialite/confidential-ai-offers.md`): a comparison
  the first two decisions need, not a catalogue (decided on 2026-12-15). If it grows too much, it gets a pass of its
  own; the pruning check does not shorten it.

## What does not

- **Superseded hardware, models, versions and practices.** Once the replacement is what a reader would buy or run,
  the older one goes; one line says what replaced it when a reader may still own it or has to migrate from it.
  Second-hand hardware that is still the cheapest way to a memory tier is not superseded.
- **Tools the comparisons no longer keep.** Their sheet is deleted; Git keeps it (done for Aider, Cursor CLI, Khoj
  and OpenHuman on 2026-12-07).
- **Catalogues**: every model of a family, every card of a range, every flag of an engine, every vendor of a market.
  The guide gives the rule and the few examples that carry the choice; the vendor's documentation has the rest.
- **Figures that feed no rule and no choice**: a benchmark score quoted for its own sake, a specification nobody
  sizes with.
- **History**: how a tool or the field got where it is, successive versions, what a project used to be called.
  Exception: the former name readers still know a tool by, said once (TextGen, formerly text-generation-webui).
- **Steps the official documentation gives as well**, beyond what a first working installation needs.
- **Online services**, except as the point of comparison for cost and confidentiality, and for what they do with the
  data entrusted to them (decision 1).
- **The operation of a datacenter.** Blueprint D is not the guide's target (decided on 2026-12-15): it keeps the
  decision and its orders of magnitude, so that the tiers read from the very small business to the large group.
- **Research without something a reader can run**, beyond a line where it is about to change a decision.
- **News that changed no decision**, once it is no longer news.

## Never pruned

- A security warning that still applies, a legal obligation in force.
- The « En bref » of a page, its prerequisites, the blueprint table of the index.
- The source of a statement that stays: a footnote goes only with its sentence.
- The pages under `projet/`.

## The size of the guide

Decided by the editor, for a guide the public reads easily and that costs less to maintain:

- **Hard limit: the French pages stay under 600,000 tokens** (2026-12-15; it was 500,000 on 2026-12-11). Above it, an
  addition says what it replaces.
- **Aim: as close to 400,000 tokens as the decisions above allow** (2026-12-11, not revised with the limit).

Counted as the agent's whole-guide reading counts it (Claude Code, Opus 5.5): 575,000 tokens on 2026-12-10 for
142 French pages and 1,206 KB, about 2.1 bytes per token. So 600,000 tokens is about 1,260 KB and 400,000 about
840 KB, the size of the guide on 2026-11-21.

## Where the guide stands

On 2026-12-10: 142 French pages, 1,206 KB, of which a quarter is sources and references. It weighed 572 KB from
July to October 2026 and 887 KB on 2026-12-01. The growth is additions (new pages and sections), not history left
beside current facts.

On 2026-12-15, after the reduction of the long pages and the first two lots of the sensitive-data report: 142 French
pages, 1,077 KB, about 513,000 tokens by the same ratio (bytes of the tracked pages, not a new count by the agent).

## Not decided yet

The editor has not settled these. The pruning check lists no finding that depends on one of them.

- How the size is shared between the chapters.
- How long a piece of news that changed no decision may stay (a quarter?).
