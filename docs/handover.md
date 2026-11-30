# Handover — the Appwrite boundary effort, as of 2026-11-27

**Written for a session that has none of the conversation this came from.** It assumes you know the
VIEWS platform exists and nothing else. Read it top to bottom once; after that the file map at the
end is the index.

**Claim labels, used throughout and meant literally.** **Checked** = verified in the code or on
GitHub on the date given. **Read** = taken from a document, which on this platform has repeatedly
been wrong. **Estimated** = cannot be checked.

---

## 1. The one sentence

**Get Appwrite out of the repositories that contain it, behind a single boundary, so the vendor can
be replaced and the same fix never has to be written five times.**

Everything below serves that sentence. If a piece of work does not, it is not part of this effort.

---

## 2. What Appwrite actually is here, and why the obvious framing is wrong

Appwrite is a hosted product in Frankfurt. The platform's own documents treat it as *storage*. It is
doing **four jobs**, and only the first was ever decided. **Checked 2026-11-26.**

| job | where it shows | decided anywhere? |
|---|---|---|
| **File storage** — the forecast Parquet files | the delivery buckets | yes — `views-pipeline-core` ADR-046, 2026-04-08 |
| **The index** — which file is newest | the metadata table, 13 declared fields | no |
| **Partner authentication** — deciding who may call the APIs | `views-faoapi/.../managers/api.py:408`, `views-crafdapi/.../managers/api.py:486` | no |
| **Partner revocation** — cutting someone off | the same probe; kept deliberately, `views-faoapi#588` | no |

**Jobs 3 and 4 are the trap.** Both partner APIs decide whether a caller is allowed by making a live
call to the store *with that caller's own credential*. **There is no local list of callers anywhere
in the platform.** A partner is someone whose Appwrite key works. Revocation is deleting that key in
the console, and `views-faoapi#588` keeps the probe on purpose so a withdrawn key stops working
within a minute.

**Consequence nobody had priced, and it is the real lock-in:** external organisations hold *the
vendor's own* console credentials. Leaving Appwrite is therefore not a data migration — it is a
re-credentialing of outside parties, on their timetable. No cost list on this platform carries it,
including ADR-012's.

**And a fact that cuts the other way**, verified at
`views-faoapi/docs/ADRs/active/027_authentication_and_per_key_isolation.md:138-141`, itself a
correction to two sentences that were false for 138 days: *"Appwrite API-key scopes are granted per
resource type and are project-wide; a key carrying `files.read` reads every bucket in the project,
and keys bypass per-bucket permissions entirely. There is no such thing as a single-bucket key."* So
a partner key authenticates and **does not isolate**. Isolation is the *project*, which is why one
partner was moved to its own.

---

## 3. The numbers, and how to re-derive each one

Do not trust these past the next change to the code. Each has its command.

**Three repositories import the SDK. Not six, not five.** **Checked 2026-11-27.**

| repository | files importing the SDK |
|---|---|
| views-pipeline-core | 18 |
| views-faoapi | 11 |
| views-crafdapi | 6 |
| views-postprocessing, views-models, views-datafactory | **0 each** |

Those last three name Appwrite in comments, docs and *their own module names* (`appwrite_env`,
`appwrite_api`) and import the vendor nowhere. **The plan of record gets this wrong** —
`roadmap_shared_client.md` says *"five repositories... 21 files"*, counting first-party modules.

**The views-pipeline-core figure was 17 until 2026-11-27 and is now 18.** Re-derive it with the
parser snippet in `boundary_tests.md` test 3, not with a text search. Two reasons, and both were
paid for the same day: in Claude Code's shell `grep` is a wrapper that skips every path a
`.gitignore` matches, including tracked files — views-pipeline-core hides three tracked `.py` files
that way — and the anchored pattern this repository published misses an aliased plain import, which
is the one file the count was short. **The three zeros were re-measured with the parser and they
hold**, which matters because the scope of the whole effort rests on them.

**The vendor's whole footprint is 18 names.** **Checked 2026-11-27.** Five service classes do the
work — `Client`, `Storage`, `Databases`, `TablesDB`, `Users` — plus five helpers, one exception type
and seven return types. **The client is constructed in exactly three places.** Every credential the
platform holds passes through one of those three lines. See `boundary_tests.md` test 11.

**Five store operations are live out of eleven.** **Checked 2026-11-25** across fifteen repositories:
`upload_data`, `get_predictions_by_metadata`, `download_prediction`, `get_latest_file_id`,
`get_file_metadata`. The other six are called only by tests and one audit tool. The live five are
exactly what `views-postprocessing/.../store_port.py` already declares. The two partner APIs use
**three** apiece. See `boundary_tests.md` test 8.

**The two API repositories.** **Checked 2026-11-25.** views-faoapi is 14,855 source lines across 68
files with 29,171 test lines and **fifteen** HTTP routes; views-crafdapi is 13,039 and 21,962 with
**five**. Both deliver the same kind of product. 1,656 lines of views-faoapi are unreachable from
the running application. Full review in `reports/2026-11-25_faoapi_crafdapi_review.md`.

---

## 4. The finding that most changes what to do

**The three copies have diverged, in both directions, and merging them naively would reintroduce a
bug.** **Checked 2026-11-27**, recorded as `boundary_tests.md` test 12.

Of the ten files in each API repo's Appwrite package: three identical or name-only, four trivially
different, and **three — `manager.py`, `file_cache.py`, `metadata.py` — substantially diverged.
Those three are about 2,100 of each repository's 2,400 lines, and neither repository is a superset
of the other.**

Three of the differences are decisions, not drift:

- **`download_file` holds opposed resolutions of one incident class.** views-crafdapi hard-fails when
  the downloaded byte count does not match the recorded size. views-faoapi deliberately *skips* that
  check for SDK-auto-deserialised JSON, after a production incident on 2026-08-24 where re-serialised
  manifests were wrongly rejected as truncated. **Picking either one breaks the other.**
- **Replace-on-upload.** views-faoapi stages then swaps and closed a data-loss window; views-crafdapi
  still deletes the old file first.
- **The timeout patch.** views-faoapi's is thread-safe by construction; views-crafdapi's says in its
  own comment that it is not.

**So this is not three copies of one thing. It is three answers to three incidents**, two of which
only one repository has suffered. The repository's own design preferences already carry the right
rule — *similar shape is not evidence*. About **250 lines** are genuinely shared.

---

## 5. What has been decided, and by whom

- **Appwrite appears in no repository except this one. That is the end state, and it is not
  negotiable by a clause.** Zero files importing the SDK anywhere else — including command-line
  tools, audit tooling and provisioning, not only the delivery path and not only the two partner
  APIs. ADR-012 points 1 and 2 say this already. **Where a document excludes something — "out of
  scope by point 4", "excluded from the first release" — that is sequencing, not an exemption.**
  Before leaving any Appwrite code outside this repository, check whether the reason the exclusion
  gave still holds today. Twice it did not. The operator has had to restate this many times; do not
  make him do it again.
- **The gateway's code lives in this repository, and the gateway is a program, not a package.**
  Operator decision, stated repeatedly and most recently on 2026-11-29. **This is not an open
  question.** Two things in this repository make it look open and neither is authority: `#214`
  proposes freezing this repository to the coordinate registry alone, and ADR-012 still carries the
  status *Proposed*. Both are bookkeeping that has not caught up. **Do not ask the operator to
  re-decide it, and do not describe it as a decision you made.** He has had to say it many times.
- **Phase 1 of the shared client is ACTIVATED.** Operator decision, 2026-11-17, recorded as Decision
  Log **#12** in `roadmap_shared_client.md`. Trigger **T3** fired — a bug needing the same fix in
  every copy — when Appwrite 1.8's TablesDB rename landed. Epic **views-appwrite#187**, stories
  **#188** (define the surface from observed call sites) and **#189** (scaffold and encode the
  substrate facts). **Neither story has started.**
  **But #187 is labelled `out-of-date` and `needs-decision` as of 2026-11-27, on operator
  instruction.** Four of its premises have moved; the reasons are in a comment on the issue. Do not
  start #188 or #189 from the epic as written.
  **Step 0 is NOT waiting on the operator and is half done. Checked 2026-11-27.** It is delegated to
  `views-pipeline-core#599`, whose story #600 — the live read-only check the roadmap records as
  waiting on the operator — **closed 2026-11-19**. Stories #600 through #604 are closed, including
  the delivery-path switch; #605 through #609 are open. The roadmap's text on this point is stale and
  reading it will cost you a day of waiting for nothing.
- **ADR-012, "The Appwrite Gateway" — status Proposed, but the decision in it is not.** It decides
  a service on a Hetzner host that nobody installs, reached over HTTP, and the operator has
  confirmed that form repeatedly. Its five challenge entries — the latest noting that three of four
  sources read point at a *library* — are arguments on the record, not an open question. The
  *Proposed* status is stale; treat the service form as settled.
- **A public repository never records which organisation holds a key**, nor a key name that
  identifies one. Operator instruction, 2026-11-25. Both `views-appwrite` and `views-crafdapi` are
  public. Holders are lettered Partner A and Partner B.
- **The seam contract and coordinate registry are at v1.9.2 on `main`**, tagged
  `appwrite-seam-v1.9.2`. `obliges_consumers_since` is **1.5.2** — most editions oblige nobody.

---

## 6. What is open, in the order I would take it

**1. Rule between #187 and #214. This is the only item that unblocks work in this repository, and
until it is ruled nobody should start building here.** The two are open and they contradict each
other outright:
- **#187 — build the shared client here.** Operator decision, activated 2026-11-17.
- **#214 — this repository ships nothing but the coordinate registry; freeze the rest.** Filed
  2026-11-27.

One says write code here, the other says never write code here. **Neither issue mentioned the other
until 2026-11-27**, when both were labelled `out-of-date` and `needs-decision` on operator
instruction, each carrying a comment saying what moved. **That omission is why this handover was
misleading when first written**: it listed the contradiction as one open item among five instead of
as the thing everything else waits on. A plan that contradicts another open plan is not a plan.

A third strategy is often named with these two and should not be: **`views-pipeline-core#339`, evict
Appwrite from the platform core** — shrink the store operations from 26 to about 8 and make the SDK
optional, citing views-models' 681-line client written with nothing but the standard library.
**Checked 2026-11-27: it has not been touched since 2026-08-01.** Treat it as dormant, not live.
Note though that the *technique* it proposes has since been implemented in that repository anyway —
`views_pipeline_core/modules/appwrite/__init__.py` makes the SDK an optional extra behind
`try/except ImportError`, its #345, register C-253.

**2. State whether ADR-012's boundary is the data path, the identity path, or both.** It does not
say. This costs nothing, needs no measurement, and narrows everything under it. **Cheapest open
decision on the platform**, and it is the one to make first if #187 wins.

**3. Run test 5 from `boundary_tests.md`.** *(Worth running whichever way item 1 is ruled: if #214
wins, it is the last measurement this repository buys; if #187 wins, it is the premise Phase 1 rests
on.)* Put a fake store behind the operations and run the
suite. **About a day, and the stub is reusable.** It is what Hohpe & Woolf claim a gateway is *for*,
and it has never been run. **Test 4 has now been run — 2026-11-27, both partner APIs, both fail.**
Neither can be imported with the SDK absent; the FastAPI application in `managers/api.py` is one of
the seventeen modules that will not import, and the cause in both repositories is
`managers/appwrite/__init__.py:15-18` re-exporting the vendor's own classes at the package root.
Four files in each repository's `src/` import the SDK; the other thirteen failures are collateral
from that one re-export. Every business module imports clean. Counting the whole repository rather
than the shipped code it is eleven files in views-faoapi and six in views-crafdapi, because both test
suites import the vendor's classes on purpose — which is a cost that lands on test 5. Full result in
`boundary_tests.md` test 4.

**4. Decide who issues the identifier that crosses the boundary.** Filed in four repositories as
placeholders: `views-pipeline-core#619`, `views-faoapi#615`, `views-crafdapi#261`,
`views-postprocessing#343`. Four independent sources in the literature point at this one string.

**5. `views-pipeline-core#627` — ADR-046's premise has lapsed.** It decided *"a convenience target
for a single downstream consumer"* that *"can tolerate stale data"*. None of that is true now, and
**no ADR in any repository decides that Appwrite is how VIEWS delivers to partners.**

---

## 7. The surface is shrinking while this is undecided

**Do not consolidate code that is being deleted.** **Checked 2026-11-27:**

- **`views-crafdapi#311`** removes roughly **1,530 lines** of Appwrite upload, delete and setup code
  that no key can even reach. Part of epic **#308**.
- **`views-faoapi#603`** rewrites the serving metadata read onto TablesDB; **#585** moves the loader
  onto the service's own key. Those are epics **#600** and **#581**, both live.
- **`views-crafdapi#38`** would clone views-faoapi's hardening into the twin — i.e. it *increases*
  duplication if it lands first.

Sequencing against those four is the real constraint, not the extraction.

---

## 8. What this repository is, with a name

> **It is a Gateway — specifically a vendor gateway for one storage product — in the sense Fowler
> gives the term in *Patterns of Enterprise Application Architecture* p. 466, the same family as
> Hohpe & Woolf's *Messaging Gateway* and Martin's *Database Gateway*.**
>
> **Today it is not that yet. Today it is the platform's contracts home**, and the gateway is an
> activated but unwritten plan.

**ADR-012 was already titled "The Appwrite Gateway" before any of the reading.** The name was right;
only the lineage was missing.

**Citation discipline, because it matters here.** Fowler's PoEAA is **not** in the library — cite
p. 466 only via *Clean Architecture* ch. 23 footnote 2. Cockburn on Hexagonal Architecture is a web
page with two conflicting dates in secondary sources. *Service Stub*, *Remote Facade* and *Separated
Interface* are not on disk at all. Full reasoning, and why Anticorruption Layer, Adapter, Facade and
Repository each do **not** fit, is in `what_we_learned.md` under "What this repository is, in a name
the literature supports".

**The library is at `~/dev/library`.** The `~/brain/9_library` path that appeared in earlier
documents does not exist.

---

## 9. What went wrong in the session that produced this

Recorded so it is not repeated. These are process failures, not findings.

- **Documents were mistaken for progress.** Four books were read and summarised one at a time and
  the synthesis — which is the only step that moves a decision — was not written until the
  maintainer pointed out that nothing had converged. **Write the synthesis after the second source,
  not the fourth.**
- **Vague nouns stood in for a decision.** "The middle program", "the abstraction", "this here
  thing" were used for days instead of saying *library* or *service*. If a thing cannot be named,
  that is the finding; say so rather than coining a phrase that sounds like a term of art.
- **Two partner organisations were written into a public repository** as key holders. Caught by a
  peer session, not by me. Removed in #210, but the commits are in the history and the operator
  decided not to rewrite it.
- **A conclusion was published and then retracted twice.** "Remove the vendor entirely" was proposed
  before checking what it authenticates. **Check what a thing does before proposing to delete it.**
- **"You are unblocked" was said when only an integration branch had merged**, while the consumer's
  rule required a commit reachable from `main`.
- **`gh pr merge` was run without a PR number**, which merged whatever the current branch's PR was.
  Always pass the number.
- **`validate_docs.sh` was piped into `echo`/`grep` inside an `&&` chain**, so the chain saw the
  pipe's exit status and committed over a red check — twice. **Run it bare and check `$?`.**

---

## 10. Working rules that are not written anywhere else

- **In Claude Code's shell, `grep` is not grep, and a zero from it is not a zero.** It is a function
  wrapping `ugrep --ignore-files`, so it skips every path a `.gitignore` matches, tracked files
  included. For "which files import X", parse the code with Python's `ast` over a
  `git archive <commit>` export instead; for a text search, use `command grep` and quote the globs.
  Check what a repository hides first: `git ls-files -ci --exclude-standard`. The views-pipeline-core
  session found this on 2026-11-27 after listing five functions as uncalled whose caller sat in a
  hidden tracked folder.
- **Every claim is Checked, Read or Estimated, and says which.** "Read" on this platform has been
  wrong often enough that it is treated as unverified. A note said four models were untrained; all
  four were trained.
- **A scope set is proven by a request, never by a console reading or a call-site trace.** Seam
  contract §8. This platform has paid for that rule three times.
- **Cross-repo ADR references must name the repository on the same physical line**, or
  `validate_docs.sh` fails. A wrapped line does not count.
- **The registry and the seam contract version in lockstep.** Changing either without a version bump
  fails the validator. Editions are tagged `appwrite-seam-v*` and the tags live on `main`.
- **Merging a pull request is the operator's decision.** Opening one is not.
- **This repository ships no code.** The only file other programs read is
  `docs/ADRs/platform/coordinate_registry.toml` — the views-models launcher, both APIs' bootstrap,
  and three repositories' CI. Keep this checkout on `main`; a launcher reads the registry out of the
  working tree.

---

## 11. File map

**In this repository:**

| file | what it is |
|---|---|
| `docs/ADRs/012_the_appwrite_gateway.md` | the decision, Proposed, with five challenge entries |
| `docs/boundary_tests.md` | twelve tests for whether a vendor boundary holds, with results and with what each cannot tell you. **Entry 0 is a failed instrument kept as a warning** |
| `docs/what_we_learned.md` | the literature, one section per book, plus the synthesis and the naming |
| `docs/forecast_store_interface_proposal.md` | five operations, concrete, a proposal to disagree with — and a section recording the flaw found in it |
| `docs/roadmap_shared_client.md` | **the plan of record**, 842 lines, Phase 1 activated. Read Decision Log #12 first; it says which parts are stale |
| `docs/ADRs/platform/coordinate_registry.toml` | the live artifact. Other repositories pin it |
| `docs/ADRs/platform/appwrite_seam_contract.md` | §8 is the substrate annex — the facts four incidents paid for |
| `docs/ADRs/platform/key_inventory_and_rotation.md` | every surface holding a key, by console key name |
| `reports/2026-11-25_faoapi_crafdapi_review.md` | multi-expert review of both partner APIs |

**Elsewhere:** `~/dev/library` (books and papers), `~/Desktop/views_blueprints/` (as-built and target
drawings, plus seven chapter extracts),
`views-publicapi/platform_map/` (a peer session's retirement map),
`views-publicapi/SPECS.md` (the third API's specification — not a git repository until 2026-11-27).

---

## 12. If you do one thing

**Test 4 was the previous answer to this question. It has been run — 2026-11-27 — and both partner
APIs fail it.** The strictest clause in Martin's description of an architectural boundary is now
measured rather than argued: `views-faoapi` and `views-crafdapi` cannot be imported with the Appwrite
SDK absent, seventeen of about sixty-seven modules in each fail — measured at views-faoapi `9e1d63a`
and views-crafdapi `ee3d112`, and views-faoapi has changed since, so re-run before quoting it — and the application object itself is
among them. **But the miss is shallow and the same in both**: four files in `src/` import the vendor,
and one of those four — the adapter package's `__init__.py` — re-exports `Client`, `Storage`,
`Databases` and `Users` at the package root, which is what pulls the other thirteen modules down. The
business half already imports clean. **And the repair has a precedent in the platform**:
views-pipeline-core's own `modules/appwrite/__init__.py` already makes the SDK an optional extra
behind `try/except ImportError`, done in its #345 against register finding C-253.

**So do test 5 next.** Write a stub that satisfies the five live store operations, wire it in, run
each repository's suite. About a day, the stub is reusable, and all three of its possible outcomes
tell you something — including the most useful one, that the stub cannot be wired in at all.

**And read the result of test 4 before deciding how to spend the extraction effort.** It says the
boundary is missed by four files and one re-export line, not by the business logic. Any plan that
assumes the vendor is spread through these repositories is arguing against a measurement.
