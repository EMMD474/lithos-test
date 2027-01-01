Done. Three skills plus four commands, installed globally — no repos needed.
~/.config/opencode/
├── skills/
│   ├── project-pipeline/            # the orchestrator + decision support system
│   ├── software-design-architecture/ # readiness gate, styles, tradeoffs, ADRs
│   └── it-project-management/        # WBS, estimation, RAID, governance
└── commands/
    ├── pipeline.md                  # /pipeline <idea>
    ├── intake.md                    # /intake <idea>
    ├── architect.md                 # /architect
    └── plan.md                      # /plan
How it processes an idea
Stage	Gate question	Artifact
0 Intake	Can this be decided at all?	00-brief.md
1 Readiness	Do we know enough to decide architecture — and if not, what must we find out?	01-readiness.md
2 Architecture	Which option wins against the drivers, and what does it cost us?	02-architecture.md + decisions/ADR-*.md
3 Delivery plan	Can this be staffed, sequenced, and resourced?	03-plan.md + registers/raid.md
4 Consistency review	Do the four artifacts contradict each other?	04-review.md
Stage 1 is the piece you described: it produces an Architecture Readiness Tasks table (ID, why it blocks, what evidence answers it, owner, effort) and a PASS / PASS-WITH-ASSUMPTIONS / BLOCKED verdict. If blocked, that task list is the output — it won't invent a design on soft inputs.
Each gate can be overridden, but only by explicit risk acceptance; run all stages doesn't count.
Using it
/pipeline farm tool: track feed, mortality, egg output, client debt; spreadsheet + WhatsApp today
or just describe the project and say run this through the project pipeline. /intake, /architect, and /plan run single stages and resume from existing artifacts.
Outputs default to docs/project/ in the current directory and ask once at intake. Size routing means a weekend script gets a one-page plan, not an ATAM.
Validation
I ran two full end-to-end dry runs (in /tmp/opencode/pipeline-test, 9 artifacts each), then fixed what they exposed:
- Regulated projects were being auto-classified XL — compliance is now a separate axis that sets a floor of M, not XL.
- Two competing assumption registers — now a single registers/raid.md, created at stage 1, with stage ownership defined.
- Colliding IDs (R1 meant both a readiness task and a risk) — now one namespace: DRV, QA, RT, AS, RK, IS, DP, CH, DEC, ADR.
- A full run could silently convert BLOCKED to pass — now it must name the gaps and record override_reason.
- Missing template sections (skills matrix, communication plan, lessons, architecture assumptions) and no stage-4 template — all added.
- Stage 4 only checked scope creep, not silent drops — now bidirectional, plus an arithmetic recomputation check.
On repos
These live as plain directories that OpenCode loads on save, so no repository is required. If you later want them versioned or shared, the docs support pointing skills in opencode.json at another directory — one repo for the trio makes more sense than two, since the orchestrator hard-depends on both. Say the word and I'll set that up. Nothing was committed here.
