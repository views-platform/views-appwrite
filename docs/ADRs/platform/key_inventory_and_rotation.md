# The Appwrite keys — what exists, who holds it, and how to rotate one

**Status: ACTIVE.** Non-normative companion to the [Appwrite Seam Contract](appwrite_seam_contract.md).
Added 2026-11-12.

> **NON-NORMATIVE.** This document imposes no obligation the [seam
> contract](appwrite_seam_contract.md) does not already impose. Where it says *must*, it is reporting
> an obligation that lives elsewhere, and says where. It exists because the key inventory lived in
> three places that disagreed — and the one place that is supposed to be canonical was the one that
> was wrong. Nothing here needs ratification, and adding to it triggers no version bump.

**Who this is for:** you are about to rotate a key, issue a new one, or work out why a request is
returning 401.

---

## 1. Why this document exists — read this before trusting anything else here

On **2026-11-12** a session in this repository read `coordinate_registry.toml`, found *"both
platform keys expire 2026-11-17, no stagger and no fallback"*, and reported a five-day emergency to
the operator.

**There was no emergency.** The keys had been rotated three weeks earlier, and the operator had
confirmed it from the console twice in the preceding two days. Everything in use expires in 2027.

Every other repository on the seam had been updated. **The canonical registry — the one artefact
whose entire purpose is to be the inventory — was the last to know, and nothing anywhere compared
the two.** þing-04's `aðgát §1` had named the exact contradiction a day earlier: *"different names,
eleven months apart, successors or a stale registry, nobody knows which."* The operator answered it
at **G2-1**. The answer reached the þing record and never reached this repo.

That is register cluster **I**'s thesis — *"no inventory stays true"* — and the fourth instance in
the four it lists. It is also why §2 below carries a read-date on every row: **a key fact without a
date and a reader is a soft fact, and this platform plans against those.**

## 2. What exists today

> **Why the holders are lettered rather than named.** This repository is public. A public repository
> does not record which organisation holds a credential to a VIEWS service — that is a disclosure
> about a third party, who has not agreed to it, and it cannot be withdrawn once pushed. Partner A
> and Partner B are stable labels: the same letter means the same holder everywhere in this file.
> **Who they are is tracked in the operator's own partner-key records, not here.**
>
> Note what this does *not* fix: two of the console key names above still contain a holder's name,
> because the console is authoritative for a key's name and renaming a live key is a coordinated act
> with an external party. That is filed as views-crafdapi#276 and is not decided here.


**Five keys are in use.** Two more exist and are retired.

| Console key | Who holds it | Scopes | Expires | Last established |
|---|---|---|---|---|
| `pipeline-core-writer` | the producer: `views-models`, `views-pipeline-core`, `views-postprocessing` | **9**, both vocabularies — enumerated below | **2027-10-29** | console, **2026-11-17** (scopes); 2026-11-11 (expiry) |
| `faoapi-server` | the `views-faoapi` box **and** its daily monitor | 4, all reads | **2027-10-29** | console, 2026-11-11 (þing-04 G2-1) |
| `faoapi-caller-fao` | **Partner A** — they present it as `X-API-Key` | 3 | **2027-10-20** | console, 2026-11-12 — *in use* |
| `crafdapi-probe` | `views-crafdapi` smoke, notebooks, integration tests, daily monitor | per views-crafdapi ADR-038 | **never** | console, 2026-10-20 |
| `crafd-caller-read` | **Partner B** — external partner | **14**, all `.read` | **never** | console, 2026-11-11 (þing-04 G2) |

| Retired key | Was | Scopes | Dies | State |
|---|---|---|---|---|
| `VIEWS Pipeline Core` | the producer key | 20 as read 2026-08-05 | **EXPIRED 2026-11-17 12:35** | gone. Kept as a fallback for write scopes that turned out to be present all along |
| `faoapi-legacy-shared-RETIRING` | Partner A's key — the partner *and* server *and* dev/ops at once | 20 as read 2026-08-02 | **EXPIRED 2026-11-17 16:10** | gone. Renamed 2026-10-20; nothing authenticated with it |

**Sources, so the next reader can re-verify rather than re-trust:**

- Successor names, 11-month terms, and *"the two expiring keys are the old ones"* —
  `þingit/04_audience_isolation/baton.md:116`, the operator's own G2-1 answer, console read
  2026-11-11.
- Successor dates and roles — `views-postprocessing/tests/test_credential_expiry.py:40-79`, which is
  also the platform's only executing expiry tripwire.
- Partner A confirmed on their own key — `views-faoapi/reports/technical_risk_register.md:4156-4169`,
  **C-259 resolved 2026-11-12**: the partner is on their own key and the console shows it in use.
- `crafdapi-probe` / `crafd-caller-read` never expire —
  `views-crafdapi/deployment/RELEASE_RUNBOOK.md:367-369`, console read 2026-10-20.
- The split that produced that pair — `views-faoapi/deployment/KEY_SPLIT_AND_ROTATION_RUNBOOK.md`
  and `views-faoapi/reports/post_mortems/2026-10-20_the_night_the_key_was_proven.md`.

### `pipeline-core-writer`'s nine scopes, read 2026-11-17

Operator console read, relayed through views-crafdapi and views-pipeline-core
(**views-pipeline-core#598**). Console list only — **not a live call.**

| Group | Scopes |
|---|---|
| Databases, old vocabulary | `collections.read` · `documents.read` · `documents.write` |
| Databases, TablesDB-era | `tables.read` · `rows.read` · `rows.write` |
| Storage | `buckets.read` · `files.read` · `files.write` |

**This answers the question §6 carried for nineteen days.** `documents.write`, `rows.write` and
`files.write` are all present, so the producer's write scopes exist. It also means
**views-pipeline-core's migration to TablesDB needs no new scopes** — this key already carries both
vocabularies. That is a property of *this* key, not of the platform: a key created in the console
after Appwrite 1.8 is offered only the new vocabulary (see §5).

**Two things it does not settle.** A console reading is not a request, so seam contract §8's rule
stands and the proof is views-pipeline-core's pre-merge read-only live call. And it says nothing
about the deprecated endpoints continuing to work — they are the retired half of a renamed API
called by a pinned SDK.

**The recorded count was six.** The six are exactly one database vocabulary plus storage; the three
missed are the TablesDB twins the console ticked beside them. Same shape as `crafd-caller-read`'s
6 → 14. The working hypothesis, which fits the numbers and is not a proven cause: **every scope
count on this platform taken at rotation time undercounts by one generation.**

### Three figures in this table are not as solid as they look

**The 2027 expiry *times* are not a console reading.** Each successor was created on 2026-10-29 with
a one-year term, so the *date* is arithmetic and the time is creation-order guesswork.
`test_credential_expiry.py` says so in its own comment and declines to invent precision; this
document declines with it. **Do not quote a time.**

**`faoapi-caller-fao`'s three scopes are not established anywhere this repo can read.** The runbook
that nominally defines them grants `files.read, documents.read, databases.read` — and
**views-faoapi#543 / C-282 record that a key built to exactly that table returned
`401 … missing scopes (["buckets.read"])` on every request.** So the table is wrong, the key works
(verified 28/28 on 2026-10-20), and therefore the key does not carry what the table says. The actual
three need a console read. Recorded as unknown rather than copied.

**The scope *counts* disagree across records.** This repo read 20 scopes on each old key
(2026-07-31 / 2026-08-02); views-postprocessing calls the same pair "36-scope keys" in October. Both
may be right — Appwrite has since split the vocabulary into further generations — but nobody has
reconciled them, and a count without a date is worth nothing. **Partly closed 2026-11-17** by
`pipeline-core-writer`'s 6 → 9 above, which explains the mechanism without reconciling the 20
against the 36. `crafd-caller-read`'s fourteen are still un-enumerated.

## 3. One variable name holds four different keys

This is the single most dangerous fact about rotating anything here.

```
APPWRITE_DATASTORE_API_KEY
```

That one name carries **`pipeline-core-writer`** in `views-models/.env`, **`faoapi-server`** on the
faoapi box and in views-faoapi's Actions secrets, **`crafdapi-probe`** in views-crafdapi's, and
Partner A's own **`faoapi-caller-fao`** in the `.env` they create from our delivery bundle.

**A rotation that updates "everywhere `APPWRITE_DATASTORE_API_KEY` appears" with one new value
cross-wires three identities.** views-crafdapi's register **C-256** records this having cost real
time twice.

**Therefore the inventory below is keyed by console key, never by variable name.** If you are
holding a checklist organised by variable name, throw it away.

### 3.1 Sourcing a dotenv file to read one name silently reinstates every other name in it

**Reproduced in views-models on 2026-11-29**, before it ever reached a rotation — their #755, PR #758,
merged `7e124af2`. **Read**: reported by that session, not re-run here.

The shape. A loader needs one new name out of `.env` — in their case the CRAF'd publisher key — and
gets it by sourcing the file. **Sourcing sets every name in the file, not the one you came for.** So:

- the operator exports a freshly rotated `APPWRITE_DATASTORE_API_KEY` into the shell;
- `.env` still holds the pre-rotation value, which is exactly the state a rotation creates;
- the loader sources `.env` for the publisher key and replaces the rotated value with the stale one;
- **exit 0, no warning.** The child process received the old key while the shell held the new one.

**Why nothing caught it.** Their validator asserts that the *name* is exported. It never asserts which
*value* arrives. A presence check cannot see this class of fault at all, and the window it opens is
precisely the one a rotation creates: after the shell is updated and before the file is. A rotation
could therefore appear to succeed while the old key went on being used.

**The same thing happens in the operator's own shell, and nothing warns them there either.**
`set -a; . /root/.secrets; set +a` on the GPU pod, run *after* exporting a freshly rotated key,
overwrites it with the file's value by the same mechanism. **Checked 2026-11-29** at views-models
`d05f050d`: `tools/podrun/pod_run_fao_delivery.sh` **sources nothing itself** — it has no executable
sourcing line, and `/root/.secrets` appears twice as text only, a comment at `:159` and an `echo` of
the shape at `:241`. So this one is visible and deliberate rather than hidden in a library, and the
ordering is the operator's to get right. The outcome is identical. *(An earlier note here guessed that
script did the sourcing. It does not; the views-models session checked and was right.)*

**Why that script is the one that holds a publish secret at all. Checked 2026-11-29.** The three
rented-hardware runners refuse any Appwrite credential by pattern rather than by roster —
`compgen -v | grep -E '^APPWRITE_'` at `pod_run_baseline_arms.sh:130`, `pod_run_chrome_box.sh:258`
and `pod_run_crafd_chain.sh:242` — which is why a name nobody enumerated is still caught.
`pod_run_fao_delivery.sh` is not one of them: it is the laptop-side delivery driver and it *requires*
the datastore credential.

**That refusal is deliberate foresight, not luck, and the record should say so.** It is
views-models#721, and its own comment states the intent — *"Guide rule 5, as a PATTERN not a roster
(#721): any `APPWRITE_*` on rented hardware is a finding"* — with `pod_run_chrome_box.sh:252` and
`pod_run_crafd_chain.sh:236` naming spellings that did not exist yet. **Read**, corrected by the
views-models session on 2026-11-29 after an earlier version of this section implied luck.

**The rule it embodies is worth stating beside the one below, because it is its positive twin: ask
the system what exists, rather than asking a list.** A roster of credential names goes stale the day
someone mints a new one; `compgen -v` cannot.

### The family, now with four instances

Each was found independently, in a different place, by a different session. The shape is the same
every time: **a check asked whether a name was there, and the answer was yes.**

| | What was present | What arrived |
|---|---|---|
| §3 | `APPWRITE_DATASTORE_API_KEY`, everywhere | four different keys, depending on the machine |
| §3.1, library | the name, exported | the pre-rotation value, from a sourced file |
| §3.1, operator shell | the name, exported | the pre-rotation value, from `/root/.secrets` |
| views-models PR #760 | the name, declared | whitespace — accepted as *declared*, failing later as a 401 |

The fourth had **two carriers**, not one: an exported space or tab, and `NAME=" "` in a `.env` file,
where the loader's own quote-stripping turned a quoted space into a bare one. The second is the
harder case, because the extraction logic *produced* the bad value rather than passing one through —
a check written against "what the file contains" would not have seen it.

**So the rule for this seam, and it is the one worth carrying into the rotation design in
views-appwrite#9 (O1):**

1. **Read one name out of a file; never source a file to get one name.**
2. **Assert the value that arrives, never that a name exists.** A presence check is not a
   verification step. It cannot distinguish a rotated key from a stale one, a key from whitespace, or
   one identity's key from another's — and all three have now happened.
3. Treat a whitespace-only value as absent, and `unset` the name, so that what a loader reports and
   what the child receives are the same thing.

**A constraint pulls against rule 2, and it is recorded here so that nobody resolves it by printing
something.** Verification must not render the value. views-models already pins this for the secret
with `test_the_secret_value_is_never_rendered`, and **a digest is not an escape hatch**: a short
secret's digest is brute-forceable, so emitting one is emitting the secret slowly. So *assert the
value that arrives* means comparing, in memory, against what the loader recorded that it set —
never emitting either side, never logging a digest of a secret, and never writing one to an
artefact. The comparison's output is a name and a verdict. **Read**, raised by the views-models
session on 2026-11-29 while designing their validator (their #761).

**And do not read "there is a test for it" as "the property holds".** views-postprocessing's
`test_the_environment_refusal_logs_names_and_never_values` guards the **output**: it sets a sentinel
secret, triggers the refusal, and asserts the sentinel reaches no log record. A function that began
reading values and comparing them in memory would still pass it — correctly, because this prohibition
permits exactly that. The test forbids *emitting*, not *reading*. **Read**, reported by that session
on 2026-11-29.

The fourth instance is **read** — views-models PR #760, reported 2026-11-29, open at the time of
writing and not re-run here.

### The same shape outside credentials: a negative search result

**The family is not only about environments.** On 2026-11-29 the views-postprocessing session
searched this repository for rule 2 and reported that it existed nowhere but in a commit subject. It
was in the body of the file they had pinned. The command was
`git grep -n "assert the value that arrives"` — case-sensitive, carrying the wording of the commit
*subject* (*"not that a name exists"*) against a body that says *"never"* and opens with a capital
`A`. Two near misses in one command, and a confident `no match`. My own first search for the same
sentence missed it too, by the capital alone.

**So: a negative result from a search is evidence about the search, not about the code.** It is rule
2 wearing different clothes — the tool reported on the *name* of the thing rather than on the thing,
and the answer was *no*. The operational form of this warning, with the commands that avoid it, is in
`docs/boundary_tests.md` under the note on the instrument; it is cross-referenced here because the
two were being kept apart as a tooling quirk and a credential hazard when they are one shape.

### One repository cannot acquire this shape, and how it got there is the transferable part

**views-postprocessing is structurally immune, verified by that session on 2026-11-29 rather than
assumed. Read.** Its `tests/env_declaration/test_the_dotenv_borrow_is_dead` forbids the mechanism by
**AST parse rather than by text search** — it catches an import of `dotenv`, or a call to
`load_dotenv`, `find_dotenv` or `dotenv_values`, anywhere in the package. Exactly four modules there
read the environment, each `os.getenv` on one name at a time.

Two things make that worth copying rather than admiring. The guard forbids the **mechanism**, not the
symptom, so it cannot be satisfied by a loader that sources a file carefully. And it parses rather
than greps, which matters on this platform specifically: the shell's `grep` skips paths a
`.gitignore` matches, so a text-search guard can report clean while the thing it forbids sits in a
tracked file.

### The counterweight, which matters as much as the rule

**Applying rule 3 destroys information, and the platform has only one copy of it left.** Once a
loader treats whitespace as absent and `unset`s the name, a mistyped key and a key nobody set arrive
downstream as **the same absence**. views-postprocessing named this consequence and views-models
registered it as their **C-202**: the distinction now survives in exactly one `echo` line in one shell
function. Nothing downstream consumes it, no exit code reflects it, no artefact records it. A later
tidy-up that merged those two messages into one would delete this platform's only way to tell *"the
operator mistyped it"* from *"nobody set it"*, and nothing would report the loss. It is guarded there
by a test requiring the two messages to differ. **Read**, reported 2026-11-29.

**So O1's design carries both halves.** Having stopped trusting that a name is present, do not also
stop recording *why* it was not: a verification step says which value arrived, **and** an absence says
which kind of absence it was.

## 4. Every surface that holds a key value

Measured across all 19 repositories on 2026-11-12. **Tier A is authoritative: missing one causes an
outage or a silent blind spot.**

### `pipeline-core-writer` — the producer

| Surface | Where | Note |
|---|---|---|
| `views-models/.env` | line 17 | **the sole carrier.** `tools/credentials/platform_env.sh:157` says so explicitly; appended by `bootstrap.sh:107-132`; exported at `platform_env.sh:225`; sourced by `monthly_run.sh:147-148` and `tools/launcher/postprocessor.sh:50,230` |
| `/root/.secrets` on the GPU pod | — | **no file in any repo points at it.** `tools/podrun/pod_run_fao_delivery.sh:158-160` requires the values be exported, e.g. `set -a; . /root/.secrets; set +a`. A grep-driven checklist misses this |
| password manager | — | declared source of truth: `views-crafdapi/deployment/RELEASE_RUNBOOK.md:350-354` |

`views-pipeline-core` and `views-postprocessing` **read** this key and supply it nowhere — they
inherit the process environment. That is by design, and it means they need no rotation step.

### `faoapi-server` — the faoapi box and its monitor

| Surface | Where | Note |
|---|---|---|
| `/home/views-faoapi-deploy/.env.faoapi` | declared at `views-faoapi/deployment/views-faoapi.service:23`; written by `deployment/bootstrap.sh:100`, **under the variable name `APPWRITE_DATASTORE_API_KEY`** | not in any repo — lives only on the box. §3 records that this name carries `faoapi-server` on this box |
| `/home/views-faoapi-deploy/.env.faoapi-server-key` | declared at `views-faoapi/deployment/views-faoapi.service:35` as `EnvironmentFile=-`; written by `bash bootstrap.sh serverkey` (`deployment/bootstrap.sh:139`), **under the variable name `APPWRITE_FAOAPI_SERVER_API_KEY`** | **ADDED 2026-12-01. This row was missing, and it is the one the loader actually reads** — `managers/forecast_loader.py:54`, with no fallback to any other name. Reported by the views-faoapi session on views-faoapi#634 |
| views-faoapi **Actions secret** | `.github/workflows/data-freshness.yml:75,90` | **the holder its own runbook forgot** (register **C-345**). A dead key here leaves the job **green**, not red — it stops reporting, which looks like nothing being wrong |

**§3's hazard, running the other way, on one box. Checked 2026-12-01 at views-faoapi `5f2d241`.**

§3 says one variable name holds four different key values. **Here one key value is held under two
different variable names, in two files, on the same machine**: `APPWRITE_DATASTORE_API_KEY` in
`.env.faoapi` and `APPWRITE_FAOAPI_SERVER_API_KEY` in `.env.faoapi-server-key`. `bootstrap.sh`
writes them at `:100` and `:139` from two separate operator inputs, so **nothing makes them equal** —
they are equal only if the operator supplied the same value twice.

**Why this is the row that matters for a rotation.** A rotation driven from the old two-row table
replaces the key in `.env.faoapi` and in the Actions secret, and misses the file the loader reads.
The service's health endpoint keeps answering, because the loader does not raise when its key is
absent or stale — it logs at CRITICAL and the data routes answer 503. So the failure looks like
"the API is up but has no data", which is not a shape anyone connects to a key rotation.

**Two things this entry does not establish**, because they cannot be read from a repository:
whether the two names currently hold the same value on the box, and what still reads
`APPWRITE_DATASTORE_API_KEY` there now that the loader reads the other name. Both are console or
box questions for the operator. **Until they are answered, rotate all three surfaces together and
assume neither name is redundant.**

### `crafdapi-probe` — crafdapi

| Surface | Where |
|---|---|
| `/home/views-crafdapi-deploy/.env.crafdapi` | `views-crafdapi/deployment/views-crafdapi.service:38`, written by `deployment/bootstrap.sh:117`; also read by `deployment/partner_key_check.py` |
| views-crafdapi **Actions secret** | `.github/workflows/data-freshness.yml:86,101,256` — opens an issue when its key is rejected (#173) |
| `views-crafdapi/.env` | line 7, local dev |

### `faoapi-caller-fao` — Partner A's own

Held by Partner A, on their machines. **Nothing in this platform installs it.** The only artefact here is
the placeholder in the delivery bundle (`fao_delivery_*/.env.example`), with instructions at
`views-faoapi/notebooks/README.md:116,131`. Changing it means a message to the partner and their clock, not
ours.

### `crafd-caller-read` — Partner B's own

Same shape: held by the partner. It appears in **no code anywhere in the workspace** — only in the
registry and the þing record.

### Not in any repository, and therefore missed by every grep

- **the Better Stack monitor** — `views-faoapi/reports/ops/betterstack_deployment.md:59`: the
  `faoapi — forecast health` monitor sends a valid key in an `X-API-Key` header. This surface exists
  only in prose; nothing in any repo fails if it is missed.
- **`/root/.secrets` on the GPU pod**, above.

### Stale copies that still hold a live value

`views-models/.env.bak` and `views-models/.env.bak-2026-08-02-134410` both contain a key value.
`bootstrap.sh:126` creates a new timestamped backup on every run, so this set grows with each
rotation. They break nothing; they are leak surface, and they should be purged in the same change as
any rotation.

## 5. How to rotate a key

### The two substrate facts the procedure rests on

From Appwrite's own documentation, read 2026-11-12 (`appwrite.io/docs/partners/project/key-rotation`,
`appwrite.io/docs/advanced/platform/api-keys`):

> **"Updating a key changes its name, scopes, and expiry while keeping the same secret."**
>
> **"The secret is returned once, on creation, and never again."** There is no call that reads it
> back.

Two consequences that decide which job you are doing:

1. **Extending an expiry propagates nothing.** The secret does not change, so no `.env`, no Actions
   secret, no box and no partner is touched. It is a console edit and it is finished.
2. **A new secret must be caught at creation** and then reaches every surface in §4 by hand. Miss
   one and §4 tells you which failure you get.

Also: creating long-lived keys through the Project API was **deprecated 2026-08-17**, and Appwrite
Cloud now blocks an API key from creating another key. **Long-lived keys are created in the console**
— which is to say, by the operator (seam contract §9; þing-01 **D4**: *"a console action no repo can
own"*). No agent can do this step.

### The order, and it is the order that was actually used

> **create the new key → repoint each holder → confirm each holder works → only then delete the old
> key.**

The old and new keys coexist through the middle steps, which is what makes stopping safe at any
point before the last one. **The delete is immediate and is the only irreversible step.**

**This is not a procedure invented for this document.** It is what was executed on 2026-10-20 (the
partner-key split) and 2026-10-29 (the producer and server keys), across the surfaces in §4, successfully.
That is the strongest evidence this platform has about rotation, and it is why the step-by-step
detail is **not** restated here:

| For | Follow | Which is |
|---|---|---|
| the faoapi keys and anything shaped like them | `views-faoapi/deployment/KEY_SPLIT_AND_ROTATION_RUNBOOK.md` | 252 lines, executed 2026-10-20, with an undo for every step and the monitor-is-silently-broken trap called out |
| a partner key | `views-crafdapi/deployment/PARTNER_KEYS.md` | þing-04 **D7** / views-crafdapi#183 — issue, fence-check, warm, send, revoke |

A second copy drifts. Go to those; this document's job is §2, §3 and §4 — **which keys exist, who
holds each, and every place a value lives** — because that is the part no per-repo runbook can see.

### Two traps that have each cost a real outage

**A `200` does not mean the key works.** views-models **C-114** measured it against live Appwrite on
2026-08-02: a real key returned `200, total=461`; **a garbage key and an empty key both returned
`200, total=0`.** Listing files was the only call either surface made, so a dead credential was
indistinguishable from an empty bucket — and the verdict a human read was *"nothing landed lately"*,
which is unremarkable on a monthly cadence. The fix was to GET the bucket itself: **401 if the key is
rejected, 404 if the coordinate is wrong.** The generalisation is worth more than the incident: *an
empty result and a refused request are the same bytes unless something distinguishes them.*

**A `/health` 200 proves one scope, not three.** `views-crafdapi/deployment/RELEASE_RUNBOOK.md:358-362`:
`/health` exercises `buckets.read` only, so a key missing `documents.read` or `files.read` still
answers 200 there. The smoke tests (`views-faoapi/src/views_faoapi/smoke.py`,
`views-crafdapi/src/views_crafdapi/smoke.py`) are what exercise all three.

**And a corollary about scopes, measured the hard way.** During the 2026-10-29 rotation, a full
source trace of every SDK call site *and* an independent second analysis both predicted Appwrite's
modern namespaced scopes (`documentsdb.*`). **Both were wrong** — the server answered
`401 … missing scopes (["collections.read"])` and `(["documents.read"])`, because `appwrite==19.2.0`
still calls the legacy endpoints, so the **deprecated** scope names are the authorising ones and the
modern-looking ones are inert (views-faoapi#543). Seam contract §5.5 was corrected on the same
grounds a day later, independently. **Reading the code does not tell you which scope the substrate
will demand. Only the substrate does.**

**A third trap, and it is the live one: a key issued today cannot call the API your code calls.**
Appwrite 1.8 renamed the Databases API to **TablesDB** (collections → tables, documents → rows), and
a key created in the console *after* that rename is offered **only** `tables.*`/`rows.*`. Such a key
answers `databases.list_documents` with `401 general_unauthorized_scope` and `tablesDB.list_rows`
with success — measured by views-crafdapi in the crafdapi project, **2026-11-13**. Before 1.8 the
generations were **additive**: the console ticked both vocabularies, so any key could call either
API, which is why nobody noticed which API they were calling. **So the rule is not that the
deprecated names authorise. The rule is that the API surface you call must match the scope
generation your key carries.** Seam contract **§8** carries this with its three consequences.

**What this means when you issue the next key.** Ask which API the consuming code calls *before*
ticking scopes, and if the answer is "the old one", note that the key you are about to create may
not be offered the scopes it needs at all. The platform's existing keys are fine because they
predate the rename and carry both vocabularies — `pipeline-core-writer`'s nine are enumerated in
§2. The next key will not be.

## 6. What is still owed

| Item | Owner | By when | Tracked |
|---|---|---|---|
| ~~**The faoapi box's env file.**~~ **SCREENED CLEAN 2026-11-18** — the mtime is `2026-10-29 23:04:41 +0000`, so the file was rewritten by `bootstrap.sh` part 2 on the evening of the platform rotation, nine days after the retired key was renamed out of use. Part 2 cannot run at all without the operator supplying the secret in the environment (`bootstrap.sh:74`), so the value written that evening is the one the operator was rotating to: `faoapi-server`. See the note below for what an mtime cannot settle | — | **closed, with a free backstop** | [views-faoapi#568](https://github.com/views-platform/views-faoapi/issues/568) — answered there; can be closed in that repo |
| **`pipeline-core-writer`'s write scopes: proven for the old vocabulary, unproven for the new.** **(a) The scopes exist** — `files.write`, `documents.write` and `rows.write` read in the console 2026-11-17 (§2). **(b) `files.write` and `documents.write` are PROVEN BY REQUESTS** — every FAO and shelf delivery writes through them, and the operator confirmed 2026-12-01 that a FAO forecast was uploaded the week before with this key unchanged. The Appwrite console's own usage page for the shared project shows **13.2K POSTs in November**, including `unfao_bucket/files`. This row previously said these were closed *by a console read*; they are closed by the deliveries, which is what §8 asks for. **(c) `rows.write` is NOT proven** — the contract §2 states it precisely: *"nothing has written through `rows.write`"*. That is the TablesDB-era write scope, and §8's rule stands for it: a scope is proven by a request. **The first metadata write on views-pipeline-core 3.6.0 will be its first exercise**, because that release switched the metadata reads *and writes* to TablesDB. If the key lacks it, or the deprecated-versus-modern name trap applies again, that write returns 401 and the delivery fails at the metadata step. **Corrected 2026-12-01**, after this row and a session reading it both generalised a sentence about one scope into a claim about three. | — | **(a) and (b) closed · (c) open** | [views-postprocessing#332](https://github.com/views-platform/views-postprocessing/issues/332) — that session holds it open on its own restated gate; the half that concerns `files.write`/`documents.write` is answered |
| **`crafd-caller-read` has no expiry**, so nothing will ever force it to be reviewed (**C-66**). Both an expiry-with-renewal and a deliberate no-expiry are defensible; *only the absence of a decision is not*. Decide before `PRODUCTIONAPI_API_KEY` is issued, or the default propagates to a third external party by inheritance | operator | before the next external key | [views-appwrite#12](https://github.com/views-platform/views-appwrite/issues/12), **C-66** |
| **Scope counts and `faoapi-caller-fao`'s actual three scopes** — §2's caveats. One console sitting closes all of it | operator | opportunistic | [views-appwrite#12](https://github.com/views-platform/views-appwrite/issues/12); `faoapi-caller-fao`'s three at [views-faoapi#543](https://github.com/views-platform/views-faoapi/issues/543) |

> **The first row's deadline was my error, corrected 2026-11-17.** This table and
> views-faoapi#568 both said the env-file question *"stops being recoverable from the box"* after the
> retired key expired at 16:10. That is wrong: **expiry removes the key, not the file.** The file
> still holds whatever string it holds, so the mtime screen and the hash comparison both work today
> and will work next month. Nothing was lost by not acting before 16:10, and the row keeps its owner
> and loses its deadline. Recorded rather than quietly edited, because a manufactured deadline is the
> same defect as a missed one in the opposite direction.
>
> **The screen ran 2026-11-18 and came back clean.** `stat -c '%y'` on
> `/home/views-faoapi-deploy/.env.faoapi` reads **`2026-10-29 23:04:41 +0000`** — operator screen
> share, read in this session. `bootstrap.sh:89` is the file's only writer and `bootstrap.sh:74`
> refuses to proceed unless the operator supplies the secret in the process environment, so the
> timestamp dates the write to the rotation itself rather than to any earlier deploy. **What an
> mtime cannot settle** is which string went in; it dates the write, not the value. That residual is
> removed at zero cost by a check the box already runs: the release runbook's post-deploy smoke line
> (`views-faoapi/deployment/RELEASE_RUNBOOK.md:119`) sources this very file and makes a live Appwrite
> call, and since the retired key expired at 16:10 on 2026-11-17 that call now **discriminates** —
> before expiry both keys authenticated and a passing smoke proved nothing. No separate action is
> owed: the next deploy answers it, and answers it loudly if the answer is bad.
>
> **The second row closed in the cheapest possible way, nineteen days late.** It was carried as
> *unproven* on the stated grounds that only a write to the production store could settle it — so a
> retired key was retained as its fallback and allowed to expire unused at 12:35 today. A **console
> read** settled it the same day: the write scopes were ticked the whole time. *"It needs a live
> write"* and *"nobody has looked"* are different claims, and this table stated the first while
> meaning the second. Seam contract §8 now carries the rule: a credential question answerable by
> reading a key's own scope list must never be queued behind a production action.
>
> **Each row above is tracked somewhere a date can fire, added 2026-11-12.** Written in a
> table here, "still owed" is prose in a document nobody is obliged to re-read — the failure
> mode **C-85** exists to name. The two dated rows now have issues in the repositories that
> would feel them, filed because an unknown that is not tracked does not survive the session
> that found it. Neither issue asks for a code change: both are operator actions with a
> deadline, and the deadline is the point.

## 7. What this document is not

**It is not a rotation mechanism, and it does not close C-27.** Register **C-27** — *rotating a
secret value has no propagation mechanism* — stays open. There is no secret store, no
injection-at-launch and no per-process slots; §4 is a hand-maintained list, and the contract's §5.4
promise that *"replacing a key is a routine chore"* is still unearned. Seam contract §9 **O1** owns
the design task, views-appwrite#9 owns the issue.

What changed is the evidence: the 2026-10-20 and 2026-10-29 rotations were manual multi-surface
surgery and they **worked**, with one holder forgotten and caught (C-345). That is worth recording
and it is not a mechanism.

**It is not a second expiry tripwire.** `views-postprocessing/tests/test_credential_expiry.py`
already fires 30 days before the earliest expiry, has an acknowledgement escape so it cannot hold a
merge queue hostage, and is correctly maintained. Its own docstring names the alternative — *"a date
to act on, not a mechanism to build, and inventing a mechanism would be building the wrong thing to
feel busy."* A second one here would be exactly that.

**It does not touch þing-02 D4's sequence.** Probe a scoped key → issue tier keys → declare schema →
relocate `create_*` → narrow scopes is ratified and unchanged; none of it has happened, and
`APPWRITE_READ_API_KEY` / `APPWRITE_WRITE_API_KEY` / `APPWRITE_PROVISION_API_KEY` are still
`status = "planned"` in the registry. What happened in October is permitted by þing-02 **E5** —
*"Partner A's key is reissued **like-for-like** (scopes unchanged); any dev/ops key produced by the split
is a scoped key and falls under D9's gate"* — and a like-for-like reissue is not a scoped key. The
split bought **revocability**, not least privilege. Narrowing is still owed, and
views-pipeline-core#489 records that it never happened.

---

*Non-normative companion to the [Appwrite Seam Contract](appwrite_seam_contract.md). If a statement
here conflicts with the contract, the contract wins and this document is wrong. If it conflicts with
the **console**, the console wins and both are wrong — that is the failure in §1.*
