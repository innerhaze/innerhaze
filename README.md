# Sebastián Sánchez Cuartas

I work on the quality side of commercial location data: deciding whether a dataset
can answer the question someone is asking, and building the checks that make that
answer hold.

Every repository here runs on synthetic data. You can install it, run the command
in the README, and change a rule to watch the result change. I rebuilt each method
from zero, because the production code is private. The decisions are the same ones
I made at work.

---

## What's here

**[mobility-catchment-analysis](https://github.com/innerhaze/mobility-catchment-analysis)**
Where a store's customers come from, and how to tell staff from customers in device
data with nothing labeled. Compares a fixed H3 grid against convex and concave hulls
fitted to the observed points, and explains why the grid imposes a shape the data does
not have. Runnable reproduction with synthetic pings, three figures and an interactive
map.

**[data-validation-architecture](https://github.com/innerhaze/data-validation-architecture)**
The five-layer stack that ran in front of a client export: field invariants, schema
conformance, value-level profiling, record-level pattern scans, three-way database to
export congruence. Written in the order the layers run, with the reasoning for the
order and the defect classes each one caught.

**[llm-verification-patterns](https://github.com/innerhaze/llm-verification-patterns)**
When a model's verdict can be trusted enough to write to production. A reviewer, an
independent deterministic check that re-derives the decision from the numbers, and a
sampling audit that halts the batch on disagreement. Includes why a confidence
threshold does not solve this, and when to replace the model with a static rule.

**[compiled-context-patterns](https://github.com/innerhaze/compiled-context-patterns)**
The other half of that write path: what the model is shown before it answers.
The brief is compiled per entity from the database and the registries instead
of written per run, and the ranking of conflicting evidence is stated inside
it, so a verified domain outranking a wrong-looking name is a decision taken
upstream. Also when a second model counts as corroboration and when it does not.
**[domain-rules-as-config](https://github.com/innerhaze/domain-rules-as-config)**
Expert judgment written down as executable configuration instead of living in one
person's head. Rule registries that carry their own rationale, market context as
structured input rather than prose in a prompt, and the cases where the system should
stop and ask rather than decide.

**[safe-mutation-patterns](https://github.com/innerhaze/safe-mutation-patterns)**
Writing to a shared production table you do not own and cannot migrate. Typed-reason
guards, idempotency through a deterministic hash, per-query-class timeouts, and what
to do when a service does not behave the way the team assumes.

**[operator-driven-pipelines](https://github.com/innerhaze/operator-driven-pipelines)**
Designing a pipeline for a domain expert to run rather than an engineer to maintain.
Preflight ahead of execution, punch-lists instead of mid-run questions, and the argument
for when an automated decision is justified at all: only when a downstream check bounds
the cost of getting it wrong.

**[paramo-thesis-summary](https://github.com/innerhaze/paramo-thesis-summary)**
Whether connectivity between Andean páramo fragments, which shifted through the
Pleistocene, can still be read in how Espeletiinae lineages diverged. It can:
historical connectivity explains divergence better than straight-line distance
once patches are far apart. No established method existed for the question, so I
built one. Movement-cost surfaces from elevation and a paleoclimatic
reconstruction, graph metrics in Graphab across one habitat configuration per 100 m band of
treeline position, driven from R so they ran unattended. The generalized dissimilarity model would
not accept distance matrices as predictors, which is what connectivity produces,
so each index went in through an NMDS embedding instead. Links out to four
repositories holding the code for each step.

---

## Where this comes from

Two years as a data quality engineer on the pre-sales side of a location-data
company, in Python, SQL and PostgreSQL with PostGIS.

The longest-running system I owned was the validation that runs before a client
opens an export: fifteen months, three codebases, a repository migration in
between. I wrote three of its five layers, plus the orchestrator, the command line
interface and the criteria manager, and I extended the two layers that pre-dated me.
Then I automated the audit work I had been doing by hand. I was the only author of
that pipeline. An agent runs it end to end, and the model's own judgment in it comes
to 480 lines out of 43,731. The rest is the harness that decides when to believe the
model. The pipeline reaches the database through typed tools on its own MCP server.

I also wrote the domain rules down as configuration: an inventory of 66 audit
specifications for more than a dozen markets, in version-controlled YAML. The checks
read those files, so the rules do not live in my head.

Two modeling problems came through the same door. I separated staff from customers
in device pings with nothing labeled, and I fitted catchment geometry with no
criterion for the right shape. The repositories above hold both methods.

Requests arrived through the sales team, which owned the customer relationship. I
decided what the data could support, produced the sample or the analysis, and
nothing shipped until it passed my checks.

---

## Before that

A biologist, Universidad de Antioquia. The thesis above is where the habits came
from: a number that looks plausible is not the same as a number that is right. It was
the last thing I did before the location-data work. The four repositories it links to hold the
code for each step.

Georeferencing for a university entomological collection in 2023, during the degree,
was my first paid work with spatial data.

---

## Tools

`Python` `SQL` `R` · `PostgreSQL` `PostGIS` `Shapely` `GeoPandas` `H3` `alphashape` `OSMnx` `QGIS` `Graphab` · `pandas` `Polars` `NumPy` `SciPy` · `FastMCP` `Pydantic` `Anthropic API` · `pytest` `Git`

---

## Contact

Medellín, Colombia · [sebasadmon@gmail.com](mailto:sebasadmon@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sebastian-sanchez-cuartas)
