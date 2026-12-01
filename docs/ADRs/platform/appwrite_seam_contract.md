# The Appwrite Seam Contract — Identity, Secrets & Configuration

> **SCOPE BANNER: this ADR governs the VIEWS *platform seam*, not the views-appwrite
> repository.** It is the canonical contract for identity, secrets, and shared configuration on
> the Appwrite seam, referenced **by URL at a pinned tag/commit** from every consumer repo. It is
> not this repo's internal architecture, and homing it here does not activate this repo as code
> (þing-01, D7).

| Field | Value |
|---|---|
| **Former name** | **`PLATFORM-001`** — retired 2026-07-31 by [ADR-011](../011_naming_of_cross_repo_contracts.md). Historical text, amendment-log entries and þing records keep the old name deliberately; renaming history is erasure. Citations reaching this document as `PLATFORM-001` are correct and resolve here. |
| Status | **Accepted** — ratified as amended by þing-02, 2026-07-31; v1.4.0–v1.4.4 were observation-driven; **v1.5.0 adds §4.1; v1.6.0 adds §10.1; v1.7.0's §4.2 struck by v1.7.1** |
| Version | **1.9.5** (changes by supersession + version bump; **never silent edit** — consumers pin) |
| Amended | 2026-12-01 — **v1.9.5**: **The producer's write scopes are proven by a request, and the CRAF'd publisher key gains a surface row.** At 03:18 UTC on 2026-12-01 views-pipeline-core's 3.6.0 write probe (their #609) performed `create_file`, `create_row`, `delete_row` and `delete_file` with `pipeline-core-writer`, and a row written through TablesDB was returned by `databases.list_documents`. §2's statement that the write half was console-read only is superseded in place: **`files.write` and `rows.write` are now established the way §8 requires**, and the generation matrix is closed on both halves — v1.8.3 proved the two surfaces address the same rows for reads, this proves it for writes. It also answers the half of views-postprocessing#332 that concerned the producer key. **Also:** the key inventory gains a §4 surface row for `APPWRITE_CRAFD_PUBLISHER_API_KEY`, which had none — §4's sweep was taken 2026-11-12 and the key was created 2026-11-25, so it was never enumerated; the console is the only carrier this repository can record, answered on views-models#765. **Observation-driven: no clause changes and `obliges_consumers_since` stays at 1.5.2.** 2026-12-01 — **v1.9.4**: **A name is minted for the key views-faoapi has been using all along, and a superseding note now names who cited the superseded fact.** The companion registry gains `[secret.APPWRITE_FAOAPI_SERVER_API_KEY]`. The console key `faoapi-server` was created by the operator 2026-11-11 and the key inventory has recorded it since v1.8.1, but the registry carried no slot — while the sibling `APPWRITE_CRAFDAPI_SERVER_API_KEY` has had one since v1.9.0 — so views-faoapi invented the coordinate name locally, which is the pathology the registry's own commentary exists to remove. **The asymmetry was the defect, not the name.** Requested by views-faoapi#634 (their register C-357, Tier 2); tracked as views-appwrite#208; locations read at views-faoapi `5f2d241`. The slot does **not** enumerate the key's scopes — four, all reads, is a console reading, and §8 says that is not a capability (views-faoapi#601 owns the enumeration) — and it does **not** close §9 **O2**'s faoapi half: that service now loads under its own key while still validating callers with theirs, and whether that answers O2 belongs to that repository and the operator. **Also, and it is the smaller edit with the longer reach:** when a fact in this contract is superseded in place, the superseding note now **names the downstream repositories known to cite the superseded fact**. Asked for by the views-postprocessing session on 2026-12-01, after it measured that citing a sibling's open issue as the reason an interlock is closed has gone stale there **four times** — gaps of 37, 14, 27 and 20 days — and that the 2026-08-26 remedy for the first two *re-created the mechanism* by re-pointing both citations at views-appwrite#171, which was itself answered on 2026-11-11 and sat unnoticed for twenty days. This repository already supersedes in place rather than deleting, so the reader is at the note anyway; naming the citers costs a line and is currently the only mechanism either side has. **Additive; obliges nobody — `obliges_consumers_since` stays at 1.5.2.** 2026-11-29 — **v1.9.3**: **A comment in the companion registry named the wrong script and the wrong mechanism for how the UN FAO delivery receives its coordinates.** The C-51 commentary said `un_fao/run.sh` exports the secret from a `.env`; checked at views-models `6d4a4b17` and `1bd8f097`, `apis/un_fao/run.sh` is the old manual launcher for the faoapi *web service*, sources the repo-root `.env`, and exports only `GITHUB_TOKEN`. The delivery is declared in `deliveries/un_fao.py` and launched through `tools/launcher/postprocessor.sh`, which sources `tools/credentials/platform_env.sh` and calls `platform_env_require_registry`. **The conclusion is kept** — a raise leaves the delivery with no coordinates, because they come from the registry and nowhere else — only the evidence under it changes. Raised as an edition rather than a silent edit because views-faoapi is retiring that launcher (views-models#284) and a reviewer reading the old passage would have concluded the monthly delivery was at risk. **Comment text only; no clause changes, no values change, nothing to re-pin; `obliges_consumers_since` stays at 1.5.2.** 2026-11-27 — **v1.9.2**: **The console key names are not the names this contract predicted, and §2 stops naming who holds a key.** The CRAF'd audience project holds `server-2026-11`, `publisher-2026-11` and three partner-tier reader keys — **there is no `crafdapi-server`**, the name v1.9.0 uses, and there never was; scope for scope the server key matches what v1.9.0 specified, only the name differs. **This repository is public**, so §2's observed-state table no longer records which organisation holds a credential: its holders are now Partner A and Partner B, the lettering the companion key inventory uses, where a letter means the same holder in both documents. Every operational fact is kept; only the organisation is gone. Two console key names still carry a holder's name and no document edit fixes that — views-crafdapi#276. **Clause-touching but obliges nobody; `obliges_consumers_since` stays at 1.5.2.** 2026-11-27 — **v1.9.1**: **A name is minted for the CRAF'd audience project's publisher key, and that project's containers are measured.** New slot `[secret.APPWRITE_CRAFD_PUBLISHER_API_KEY]` — the producer's write identity in the CRAF'd audience project, held by views-postprocessing. **A second slot is structural:** an Appwrite key authenticates against exactly one project, so the shared-project producer key cannot reach an audience project at all, and one env-var name cannot carry two live values in one process. **Its scopes are a console reading and are not proven** — three of seven answered a request on 2026-11-25, the write scopes did not, and §8 is unchanged: the first delivery is the proof. A slot may be minted ahead of that proof, as `[secret.PRODUCTIONAPI_API_KEY]` already is, because a slot mints a NAME and §8 governs what may be asserted about a scope set. **Also:** the CRAF'd containers measured read-only by the operator 2026-11-25 — table `crafd` with all thirteen declared columns, three indexes, **zero rows**; its bucket exists — which is the first column count this seam has carried for it, and means views-pipeline-core's TablesDB release does not need the provisioner switch. Requested by views-postprocessing#327 via views-appwrite#211. **Additive; obliges nobody — `obliges_consumers_since` stays at 1.5.2.** 2026-11-21 — **v1.9.0**: **A serving API stops borrowing its caller's credential — for one consumer, by name.** views-crafdapi is issued `crafdapi-server`, a read-tier key of its own (`files.read`, `rows.read`; no `buckets.read`), authenticates each partner with that partner's key, and reads storage under its own. This **answers the confused-deputy half of §9 O2**, open since v1.1.0 and described there as *"a deferral, not a decision"* — **for views-crafdapi only**. views-faoapi still re-uses the caller's key; §2 now records two answers on one seam rather than implying one, and the faoapi half of O2 stays open. Two changes travel with it because they are the same change: the **read tier's scope list is corrected** to the post-1.8 vocabulary a key created today is actually offered, and **§5.8's conformance vector gains an explicit premise**, because a service that loads one copy for all callers cannot satisfy a test written for per-caller copies. **Clause-changing, not observation-driven — and obliges nobody:** no consumer must act, no existing test turns red, and `obliges_consumers_since` stays at 1.5.2. *(A different v1.9.0 was drafted and withdrawn at rýni on 2026-11-12 because it would have obliged all six consumers; it was never cut and shares nothing with this one but the number.)* 2026-11-19 — **v1.8.3**: **The new vocabulary is proven by a request, and the two API surfaces address the same rows.** With `pipeline-core-writer` — issued 2026-10-29, *before* the rename — `tablesDB.list_rows` and `databases.list_documents` were both called against `file_metadata/unfao` and `file_metadata/production_forecasts` on 2026-11-19: both answered, both totals agree (443 and 1232), and the first `$id` is identical through either surface. This is the **first request on this platform to use the TablesDB vocabulary at all**, and it closes the half of §8's rule that was unmeasured — an old key *can* call the new surface. §8 also gains the three mechanical facts the run produced (the list key is `rows`; `total` is an int on the wire and a float through the SDK model; the SDK's row model hides the user columns behind `.data`, so the obvious dict conversion silently drops every column) and **a correction of this repo's own claim** that `appwrite.services.tables_db` requires SDK ≥14 — views-pipeline-core checked the 13.4.1 wheel and the installed 13.6.1 and it is present in both. That claim was taken from a stale docstring in another repo's test, not from a check; the defect is **C-87**. **Observation-driven: no clause changes and `obliges_consumers_since` stays at 1.5.2.** 2026-11-17 — **v1.8.2**: **The scope vocabulary's third generation is not additive, and that is why an upstream rename became a platform incident.** Appwrite 1.8 renamed the Databases API to TablesDB; a key created in the console *after* that rename is offered only `tables.*`/`rows.*` and gets `401 general_unauthorized_scope` from `databases.list_documents` while `tablesDB.list_rows` succeeds (views-crafdapi, measured in the crafdapi project 2026-11-13). Every generation observed before this one was **additive** — the console ticked both vocabularies and one key could call either API — so §8's rule is restated as **the API surface you call must match the scope generation your key carries**, and v1.8.1's bullet is corrected: the *deprecated* names authorise only the keys that still carry them. **Also:** `pipeline-core-writer` reads **NINE** scopes spanning both vocabularies, not the six recorded at rotation (operator console read 2026-11-17, relayed via views-pipeline-core#598), which settles that its write scopes exist and that the producer's TablesDB migration needs no new scopes. **Observation-driven: no clause changes and `obliges_consumers_since` stays at 1.5.2.** 2026-11-12 — **v1.8.1**: **§2's observed-state table was three weeks out of date, and it is the table everything else reads.** Both platform keys were rotated on 2026-10-20 and 2026-10-29 to least-privilege successors (`pipeline-core-writer`, `faoapi-server`, `faoapi-caller-fao`) expiring in 2027; §2 still listed the predecessors and declared a total outage on 2026-11-17, and on 2026-11-12 a session read that and reported a five-day emergency to the operator — who had already answered it from the console twice (2026-11-11 þing-04 G2-1; 2026-11-12 views-faoapi C-259). **Observation-driven: no clause changes and `obliges_consumers_since` stays at 1.5.2.** §2 gains the current table beside the superseded one; §5.4's expiry note is corrected; **§8 gains a fourth measured fact** — Appwrite's *deprecated* scope names are the authorising ones on `appwrite==19.2.0`, measured by a live 401 during the rotation after two independent source traces predicted the modern namespaced scopes and both were wrong, which is independent corroboration of v1.8.0's §5.5 correction. The companion `key_inventory_and_rotation.md` is added as the seam's key inventory. The inventory defect is **C-85**. 2026-11-12 — **v1.8.0**: **þing-04 D3.** Names CRAF'd's own Appwrite project (`APPWRITE_CRAFD_PROJECT_ID`) and the non-production project, both created in the console by the operator 2026-11-11. **Additive; OBLIGES NOBODY** — `obliges_consumers_since` stays at **1.5.2**, and a proposed v1.9.0 that would have obliged all six consumers was withdrawn by this repo at rýni (þingit `9fe463a`) when the arithmetic turned against it. Corrects the three places this contract and its registry said the organisation holds exactly one project — by dated supersession, not deletion. **Also corrects §5.5's prohibition list**, which named four scopes, two of them Appwrite's retired vocabulary, so a key could satisfy the clause and still create tables, columns and indexes; it now names both generations and its acceptance test no longer bakes in a count. **Also adds three measured facts to §8:** the filterable-attribute list corroborated (`loa` was never filterable), attributes created asynchronously with Appwrite returning before one is usable, and the index-key size ceiling with its page-size precondition. Nothing here obliges a consumer: every registry name is new, and §5.5's gate has never been cleared, so no repo loses a passed test. 2026-08-13 — **v1.7.1**: **§4.2 STRUCK one day after it was added.** It had already been proposed, reviewed and **withdrawn** as §5.9 (views-appwrite#27 / PR #30, 2026-08-02) — redundant with §4 where right, wrong where new. Re-adding it was a failure to open the story's own issue. `obliges_consumers_since` returns to **1.5.2** and v1.7.0 is reclassified `obliges_consumers = false`: nobody should inherit an obligation from a withdrawn clause. 2026-08-12 — **v1.7.0**: **§4.2 added** — *exactly one writer per class of value*. Coordinates are written by the registry, the secret by the operator, and a second writer must fail loudly rather than lose quietly. **This edition OBLIGES CONSUMERS** (`obliges_consumers_since` moves to 1.7.0): every launcher assembling this seam's environment is in scope. Epic views-appwrite#26 S1 — the story the other nine were meant to hang off, undone for eleven days while seven of them shipped. **v1.6.1**: **both `[contract.*]` rows are now two-sided authorities** — the "not yet an authority" caveats are lifted (ADR-017 D5, views-appwrite#86). All four independent readers landed: views-postprocessing#239 (producer, parametrised over both partners), views-faoapi#379 and views-crafdapi#53 (consumers); views-postprocessing#248 retired the last consumer-source read. **Verification status only — no value changed, nothing to re-pin.** Each row now also states what it still does *not* prove: the label is authoritative, end-to-end visibility is not (vpp register C-92). 2026-08-11 — **v1.6.0**: **§10.1 added** — editions declare whether they oblige a consumer; **§10 gains an exception** — a tag whose name and content disagree from the moment it is pushed may be deleted and re-cut, under three recorded conditions (written the day it was first needed, and published before it was used). `coordinate_registry.toml` gains an `[edition.*]` table and `[meta] obliges_consumers_since`, so a consumer can pin against *what asks something of it* rather than against every edit. Earned by views-postprocessing's measurement (views-appwrite#76): five editions in four days, **four of them console observations that obliged nobody**, each of which would have blocked an FAO delivery release. Additive and opt-in — `[meta] version` is unchanged in meaning and strict lockstep remains a legitimate consumer choice. **v1.5.2**: `[contract.UNCRAFD_CONSUMER_DOCUMENT_NAME]` added — the second and last row #75 asked for, declaring a value **already in force in both repos** (read at views-crafdapi `d311e77`, views-postprocessing `2eb29f1`); views-crafdapi#9 was recorded as blocking it and does not — #9 is the *data* contract, not the document name. The UNFAO row's "neither side in place" caveat narrowed: **views-faoapi#379 landed**, so its consumer half is live; the producer half (vpp#238) is still open for both rows. **v1.5.1**: §9 **O3 CLOSED** by excision — views-pipeline-core deleted the email+password carrier; the registry's dangling citation removed (#24). **v1.5.0** (2026-08-10): §4.1 added — the `[contract.*]` table, widening the registry's charter to non-secret shared facts (views-appwrite#75). First substantive clause change since v1.2.0. **v1.4.4** (2026-08-05): §2's observed state read from the console; A3(h) answered (no non-production project); `crafd-caller-read` never expires (C-66). **v1.4.3**: both platform keys expire 2026-11-17, 3h35m apart (C-65). **v1.4.2**: `VIEWS Pipeline Core`'s 20 scopes read — identical to `UN FAO`'s. **v1.4.1**: CRAFD key scopes corrected. **v1.4.0**: no clause changed. Companion registry records four CRAFD coordinates as issued and the CRAFD caller key as created; §10 requires the two to version together. **v1.3.0**: renamed from `PLATFORM-001` (ADR-011); §1 points at the onboarding checklist. **v1.2.0**: §1 cites the admission test, §2's four corrections, §5.1 split, §5.3 defined, §5.5 amended twice, §5.7 struck, §10 gains tag immutability. See §11 Amendment Log. |
| Ratified by | **þing-02**, all six seats + the unstaked doubter and lawspeaker; operator sign-off Simon Polichinel von der Maase. (v1.0.0 was ratified by þing-01; **v1.1.0 was proposed and never ratified** — it is superseded here, not by a decision of its author.) |
| Operator | **Simon Polichinel von der Maase** — key issuance/rotation, Appwrite console custody, test-project decision |
| Companion | `coordinate_registry.toml` (this directory) — THE canonical coordinate source, versioned in lockstep (§10) |
| Record | þing-01: `views_platform/þingit/01_identity_secrets_config/` · **þing-02: `views_platform/þingit/02_credential_identity_key_ownership/`** (orð_00–13, sáttmál, ágreiningr, aðgát, orð_dómr, rýni_00, dómr_endurmat) |

## 1. Scope

This contract governs **how a component connects** to the shared Appwrite substrate: identities,
credentials, coordinates, their classification, sourcing, validation, and failure semantics.

> **Building a new consumer API?** [`joining_the_seam.md`](joining_the_seam.md) is a non-normative
> checklist of what to do, in order, starting with pinning this contract at a tag. It imposes
> nothing this document does not; it exists because the steps were previously readable only in the
> þing record, which consumers do not pin.

**Explicitly out of scope, by cross-reference (never by omission):**
- **Eligibility** — *which* run/artifact may be served — is views-models' ADR-017 contract. The
  `APPWRITE_UNFAO_{APPROVED,QUARANTINED}_FILE_IDS` lists are eligibility *data* wearing this
  seam's prefix; they are listed in the registry as exclusions, governed there.
- **The datafactory seam** (HTTP + `~/.netrc`) — governed by views-datafactory ADR-026 +
  `credential_setup.md` (reciprocally cross-linked). A full delivery runtime needs both seams'
  credentials in one environment; the netrc entry is the sole co-resident secret. The harvest
  tokens (`UCDP_API_TOKEN`, `ACLED_USERNAME`/`ACLED_PASSWORD`, `GDL_API_TOKEN`) are needed **only
  where harvests run** — the datafactory production server, or a developer machine deliberately
  running harvest scripts; **no model, postprocessing, or serving runtime ever needs them**
  (orð_10 §1, contributed per ledger DF3).
- The legacy views-forecasts store credentials (retire with the store) and W&B keys.
- **The wire format** crossing the seam (views-postprocessing ADR-013) and **payload
  eligibility** (ADR-017) — the data half, already contracted elsewhere.

**How to tell whether a rule belongs here at all.** Admission is decided by a three-question test —
*(Q1) does the thing it governs cross the Appwrite seam · (Q2) is it true, unchanged, for a seat
that does not exist yet · (Q3) does honouring it require importing a shared implementation* — and a
rule is platform surface only if it passes all three. **The test is stated at `orð_dómr §I` D7 in
the þing-02 record and is deliberately not reproduced here**: it governs contract admission, which
does not cross the Appwrite seam, so by its own Q1 it is not contract text. Citing it rather than
importing it is §5.8 applied to this contract itself.

## 2. The identity model

**No repo holds a secret; processes do.** Every library on this seam (pipeline-core's client,
faoapi's client, any future shared client) receives credentials as constructor parameters from
the launching process and must never source, persist, default, or log them. The contract's
identity section therefore describes **callers and processes**:

| Process | Identity on the seam | Key it runs under **today** (observed 2026-07-31) |
|---|---|---|
| model/ensemble runs (views-models launcher) | writer to `production_forecasts` | `VIEWS Pipeline Core` |
| the un_fao delivery (runs *inside* the models launcher) | reader of `production_forecasts`, sole writer of `unfao_bucket` | `VIEWS Pipeline Core` — **same key value, and the same client**: see correction (i) |
| views-faoapi serving | validates the **caller's** presented key (`X-API-Key`) and re-uses it read-only. **Provisions nothing** — correction (ii) | the caller's key |
| views-crafdapi serving | validates the **caller's** presented key, then reads storage under its **own** credential. **The two halves are separate identities** — v1.9.0 | partner's key to authenticate; `crafdapi-server` to read |
| preflights/validators | read-only | `VIEWS Pipeline Core` |

**Observed state, recorded so the contract is not read as describing reality.**

> ### The keys, as of 2026-11-17 (v1.8.2)
>
> **Every key in the 2026-08-05 table below has been retired or recounted.** The table is kept
> because the three findings under it are still load-bearing, but **do not read it as current.**
>
> | Console key | Holder | Scopes | Expires | Established |
> |---|---|---|---|---|
> | `pipeline-core-writer` | the producer (views-models, views-pipeline-core, views-postprocessing) | **9**, both vocabularies (the record said 6); the **read** half of the new vocabulary is request-proven, the write half is console-read only | **2027-10-29** | console 2026-11-17 (v1.8.2); live reads 2026-11-19 (v1.8.3) |
> | `faoapi-server` | the views-faoapi box **and** its daily monitor | 4, all reads | **2027-10-29** | console 2026-11-11 |
> | `faoapi-caller-fao` | **Partner A** | 3, not established — see below | **2027-10-20** | console 2026-11-12, **in use** |
> | `crafdapi-probe` | views-crafdapi smoke, notebooks, monitor | per views-crafdapi ADR-038 | **never** | console 2026-10-20 |
> | `crafd-caller-read` | **Partner B** | **14**, all `.read` (the record said 6) | **never** | console 2026-11-11 |
> | `VIEWS Pipeline Core` | — **retired**, **EXPIRED 2026-11-17 12:35** | 20 as read 2026-08-05 | expired | nothing authenticated with it |
> | `faoapi-legacy-shared-RETIRING` | — **retired**, was `UN FAO`, **EXPIRED 2026-11-17 16:10** | 20 as read 2026-08-02 | expired | renamed 2026-10-20 |
>
> **Three figures here are softer than they look, and saying so is the point of this table.** The
> 2027 *times* are not a console reading — each successor was created on a one-year term, so the
> date is arithmetic and the time is creation-order guesswork; **do not quote a time**.
> `faoapi-caller-fao`'s three scopes are **not established anywhere**: the runbook that nominally
> defines them is wrong, and a key built to it 401'd on every request for want of `buckets.read`
> (views-faoapi#543 / C-282), so the key demonstrably does not carry what the table says. And the
> scope *counts* disagree across repositories — 20 here, "36" in views-postprocessing's October
> record — unreconciled, which is why each row above carries who established it and when.
>
> Full inventory, including every surface that holds a key value:
> [`key_inventory_and_rotation.md`](key_inventory_and_rotation.md).

**Superseded — read from the operator console 2026-08-05** (þing-02 **A3(i)**, then closed). The
project held **three** keys:

| Console key | Scopes | Expires | Last used |
|---|---|---|---|
| `VIEWS Pipeline Core` | 20 | **2026-11-17 12:35** | a day ago |
| `UN FAO` | 20 | **2026-11-17 16:10** | 5 days ago |
| `crafd-caller-read` | 6 | **never** | never |

Three facts in that table are load-bearing and none was known before it was read:

- **The two 20-scope keys are identical, scope for scope**, both omissions included. So §5.3's
  split buys **revocability, not privilege reduction** — both already hold everything, and narrowing
  is a separate step (§5.5, D4's ordering).
- **They expire on the same afternoon, 3h35m apart.** No stagger, no fallback (**C-65**). The
  previously recorded `~2026-11-30` was **thirteen days late**. *(Acted on: both were replaced
  2026-10-20/29, ten days before the date. **C-65 is resolved**, and this finding is why.)*
- **`crafd-caller-read` never expires** (**C-66**) — the only key held by an external party is the
  only one that can never be forced to rotate. *(Still true, and now sharper: `crafdapi-probe`
  does not expire either, so the asymmetry runs between the producer keys, which do, and both
  CRAF'd-side keys, which do not. Its count was six here and is **fourteen** — console 2026-11-11.)*

Only one of these is a *platform* identity; it serves **four** of the rows above (the fourth arrived
with the CRAFD delivery — C-57). `UN FAO` is a *caller's* key serving **two holders**, a partner **and**
this platform's developers/operators, which is the §5.3 violation. The four-identity model in this
table is the **target**, not the present. §5.5 states why the gap cannot be closed by console action
alone.

> **Updated 2026-11-12 (v1.8.1) — half of that is now history and half is not.** The §5.3
> violation on the caller key is **closed**: FAO hold `faoapi-caller-fao` and the server holds
> `faoapi-server`, so no key is shared with an external party. **The four-identity problem is
> not closed.** `pipeline-core-writer` still serves all four producer rows, so the floor is met
> **per party** and not **per identity** — and C-57's warning stands unchanged: size any future
> cutover from the code, not from the registry's `serves_identities` list, which was wrong by one
> holder for months. What the split bought is **revocability**, exactly as the first finding above
> predicted; **narrowing is still owed** (views-pipeline-core#489).

> **Superseded 2026-08-05.** This paragraph previously read *"Nothing in this section has been read
> from a console by any repository… the record must keep saying so rather than letting relay harden
> into fact."* **It has now been read.** The warning is retained rather than deleted because it was
> right: the relayed figure it hedged did harden, and was wrong by thirteen days when finally
> checked. The standing rule survives its own gate closing — **anything here not carrying a console
> read-date is still testimony.** The non-production project question (§þing-02 A3(h)) was answered
> the same day: **there is none**; the organisation holds exactly one project, `Datastore`.
>
> **Superseded again 2026-11-11 (v1.8.0).** The organisation now holds **three** projects:
> `Datastore`, `crafdapi` (þing-04 D1 — a partner's own entitlement set) and a non-production
> project (views-appwrite#171, answered yes). Their ids are in the registry — `Datastore` and
> `crafdapi` under `[connection]`, the test project under `[test_environment]`, which no reader
> scans. The sentence above is kept because the warning it carries outlived its own answer
> twice: **anything here not carrying a console read-date is still testimony.**

**Four corrections, adopted 2026-07-31 (þing-02 D1).** Each was supplied by the seat it cost:

- **(i) views-postprocessing imports pipeline-core's *client*, not merely its key value.**
  `views-postprocessing:views_postprocessing/unfao/managers/unfao.py:9-10` imports `AppwriteConfig`
  **and** `DatastoreModule` from `views_pipeline_core` (þing-02 S3, read at `688e19c`, corroborated
  at `e0433b4`). Every defect in that storage module is therefore live on FAO's outbound bucket
  under another repo's name. The coupling is one level deeper than "a shared secret."
- **(ii) views-faoapi provisions never.** Every `create_*` leaf is guarded by `_require_provisioning`
  (`views-faoapi@2415991:src/views_faoapi/managers/appwrite.py:482, :635, :713, :1905`) and is dead
  on the serving path (S4). The transitive-provisioning finding in §5.5 is true of
  **views-pipeline-core alone**.
- **(iii) `views-models/.env` is canonical as a *document*, not as the *mechanism*.** No
  `load_dotenv` exists in that repo (S5); `views-faoapi@2415991:deployment/bootstrap.sh:69-70` greps
  the file and is reading it correctly as a document. Separately, that repo's liveness tool reads
  **faoapi's** `.env` by a hardcoded foreign path (S6) — two `.env` files, two formats, already
  diverged.
- **(iv) A fourth provisioning site exists one level up**, at
  `views-pipeline-core@43362f7:views_pipeline_core/modules/datastore/datastore.py:350-370`, which
  catches `storage_bucket_not_found` and creates the bucket (S15). It is the site an operator hits
  first. Carried into §5.5's table.

**One live credential kind** operates on the seam (the Appwrite API key); the session-auth
strategies in the client libraries are vestigial on the serving path (þing-01 S4) and are being
excised/quarantined (faoapi #274). **The external caller's key (FAO parties) is an OPEN design
item — O2** (§9): its issuance, scope, rotation, and the confused-deputy question are unmodeled
and assigned, not silently assumed.

## 3. Classification — declared, never inferred

Every variable on the seam's environment carries a **declared class in the registry**. The
governing rule (þing-01, D3):

> **Class is declared, never inferred — not from the prefix, and not from the carrier.**

Classes: **connection** (endpoint, project id, credentials, auth method — mixed: the credential
is secret, the rest coordinates) · **target** (bucket/collection/database ids and names —
non-secret, correctness-critical, must agree across repos) · **behavioral** (TTLs, timeouts,
cache dirs — local; **never a cross-repo agreement**) · **policy pointers** (listed as exclusions,
owned elsewhere).

**The naming rule** (adopted from views-datafactory ADR-026, all four clauses):
1. The suffix `_API_KEY` / `_PASSWORD` / `_TOKEN` marks a secret — **as a lint convention and
   signal; the declared class in the registry overrides it** (dómr_endurmat E1).
2. Resolution order: explicit argument → environment variable → **fail loud naming the exact
   variable**. No other sources.
3. **No `.env`/dotenv loading in importable/library code.** A service entry point reading its own
   process environment at startup is the legitimate boundary; a library reading whatever `.env`
   the working directory holds is the disease this contract exists to cure (þing-01 S7).
4. No silent fallback to anonymous access, defaults, or hidden sources.

**Secrets span carriers**: env var, `~/.netrc`, tool keychains, and the **`X-API-Key` request
header**. The redaction clause (§5) covers all carriers.

## 4. Coordinates — the registry is the source

`coordinate_registry.toml` (this directory) is **the** canonical source of the seam's shared
coordinates. Consumers read/validate against it and pass values in explicitly. Binding rules:

- Referenced **by pinned URL/commit**; never copied into repo-local `.env` files as a source of
  truth, never baked into code, examples, or dataclass defaults ("production coordinates
  reachable without a deliberate choice" is a named hazard class — þing-01 register work).
- The registry is **readable without holding a secret** (bootstrap invariant).
- The registry is exhaustive over the seam's environment **including what it does not govern** —
  explicit exclusions with owning contracts, so nothing reads as unaccounted-for.
- The registry stays minimal: a file, owned and versioned. No tooling (dómr_endurmat E3).

### 4.1 `[contract.*]` — shared facts that are not coordinates (added v1.5.0)

The registry also carries a small number of **non-secret facts two parties on the seam must
agree on, which are not identifiers of a container.** They live in `[contract.*]`.

- **No reader scans this table.** All canonical readers scan exactly `connection` and `target`,
  so a `[contract.*]` entry is **never emitted into any process environment**. That is the point:
  these are facts to be *agreed on*, not values a process needs at runtime.
- **Both parties verify themselves against the row; neither reads the other's source.** This is
  what lets a *private* consumer and a *public* producer check the same fact without either
  granting the other access — the registry is public, so the asymmetry never has to be crossed.
- **Changing one is an amendment**, not an edit: a version bump here, and both sides re-pin to
  the same new edition. Re-pinning together is what prevents the two of them reading different
  editions and both passing while disagreeing.
- **Admission is deliberately narrow.** A fact belongs here only if the seam's parties must
  agree on it *and* it is not a coordinate and not a secret. If it does not fit, that is
  information about the fact, not a reason to widen this table.

**This widened the registry's charter**, from *where the containers are* to *the non-secret facts
the seam's parties must agree on*. Requested by views-postprocessing (views-appwrite#75) under its
ADR-017, and accepted here rather than presumed — see the v1.5.0 amendment log entry.

### 4.2 ~~Exactly one writer per class of value~~ — **STRUCK 2026-08-13, one day after it was added**

> ~~For every value on this seam there is exactly one writer, declared rather than implied by
> execution order; a second writer must fail loudly rather than lose quietly.~~
>
> **Struck because it had already been proposed, reviewed and withdrawn — and the author of this
> edition did not check.** The clause was §5.9 in views-appwrite#27, withdrawn in PR #30 on
> 2026-08-02, on reasoning that still holds: *"the clause was redundant where it was right, and
> wrong where it was new."*

**Redundant where it was right.** §4 above has said since þing-01 that coordinates are *"never
copied into repo-local `.env` files as a source of truth"*. A file that may not be a source of truth
for coordinates may not write them; single-writer follows. §6 raises on a wrong or missing
coordinate, naming it, and §7 makes the preflight fail loud. Between them the disagreement case is
already covered.

**Wrong where it was new.** The genuinely novel part — that a launcher finding a value already set
must refuse *even when the two agree* — was rejected in 2026-08-02's review and rejected again here.
It would make a correct environment an error.

**Where the work actually went, and it is done.** #27's disposition was that *"a latent hazard with a
correct current behaviour is a test, not a clause"*, and the enforcement moved to views-models#309
— which shipped as `tools/credentials/platform_env.sh`, the declared single writer, with
`platform_env_require_registry()` FATAL when the registry is unreachable. The hazard is enforced by
a program, not by prose.

**Recorded rather than reverted silently, because the repetition is the point.** #27's closing note
ends: *"Before adding a clause, check whether the contract already says it."* This edition's author
read the epic's story table, grepped this document for "single writer", found nothing, and concluded
the story was undone — without opening the story's own issue. **The same failure that produced the
clause produced it a second time, against a note written to prevent exactly that.** The register
carries the class as C-73.

**v1.7.0 remains published and is not reissued.** §10: a published tag is never moved, and this is
supersession rather than erasure. `obliges_consumers_since` returns to **1.5.2** — nobody should
inherit an obligation from a withdrawn clause — and `[edition."1.7.0"]` is reclassified to
`obliges_consumers = false` with its summary corrected in place.

## 5. Credentials — identity, tiers, one operator

### 5.1 Three things kept separate — the identity rule

Never fuse these three:

- **The identity** — a stable name for the party or process (`un_fao`, `crafd`, `views-delivery`,
  `views-ops`). It does **not** change when a key is replaced.
- **The key** — the swappable secret presented. Revocable at any time without renaming anything.
- **Any label derived from the credential** — cache partitions, log correlation ids, per-caller
  quotas. Derived from the **identity**, never from key material.

Fusing them is what makes a key un-rotatable: once the key *is* the identity, replacing it
re-identifies the holder, and every label downstream moves with it. Both live instances of this
fusion on the seam (the shared platform key of §2; the caller key faoapi re-uses as an identity)
trace to exactly this.

**The mapping is contract surface.** A component whose only input is a presented key cannot
recover a stable identity without a **key → identity mapping**, declared in the registry as slot
metadata (which identity each slot serves).

**The fix that lands now, and needs no substrate feature.** The one live instance of the fusion is
views-faoapi's cache, which partitions on `sha256(x_api_key)[:16]`
(`views-faoapi@2415991:src/views_faoapi/managers/api.py:246` →
`.../managers/disk_cache.py:71-81`), so rotating a caller's key orphans that caller's cache. A
**server-side random salt per first-seen key**, stored beside the cache, decouples the label from
the key value — no identity store, no dual-key support (þing-02 S20, D2). Four other seats grepped
and found **zero** derived labels; this is the only one.

> **UNRATIFIED — the overlap property.** *"Two live keys may map to one identity simultaneously"*
> was asserted by a seat that has never called the substrate, and is **not** ratified. Whether
> Appwrite can express it is an **operator gate**. Without an overlap window, rotation is a
> coordinated hard cutover with downtime — the friction that has kept keys from being rotated at
> all.
>
> **Pre-commitment, accepted at þing-02 by the clause's own author:** if the substrate cannot
> express two live keys for one identity, **§5.4's "rotation is a routine chore" is struck** to
> *"rotation is a coordinated cutover until an overlap mechanism exists"* — rather than left
> standing as an aspiration the contract cannot cash.
>
> The salt (above) does **not** depend on this and does **not** wait for it. It also does not make
> rotation survivable on its own: a rotated key still gets a cold partition.

### 5.2 Tiers

Tiers: **read** · **write-object** · **provision**. Split keys per tier, named per §3,
independently rotatable. **The provision key is issued to no long-running process, ever** — it is
used by a human, deliberately, through explicit setup entrypoints.

### 5.3 The floor — no key serves two parties who could need revoking separately

**"Environment" is defined**, because on this platform it is not obvious:

> An **environment** is a **credential-holding location under one party's control** — one deployed
> host, one CI runner, one person's machine.

On this platform "production" is therefore **two** locations, not one: the deployed host and the
laptop. Undefined, the rule reads as *one key per developer*, which is not what it means.

**The binding form is a floor, not a matrix** (þing-02 D3). The (identity × environment)
cross-product **generates** candidate keys; what *binds* is:

> **No key is held by two parties who could need revoking separately.**

A key serving two parties cannot be revoked for one without revoking it for both, and its blast
radius on leak is the union of both.

**Applied to today's holders**, the floor yields exactly two obligations, and no more:

1. **The partner gets its own key, separate from dev/ops.** The `UN FAO` key currently serves both (§2).
2. By correction (i) in §2, the un_fao delivery and the model writer are **one holder today, not
   two** — they run the same client under the same value — so the floor does not split them yet.

**The floor gains two new holders at the clones, not one** (þing-02 S35): `un-crafdapi` brings a
second external party and `views-productionapi` a third holder. §5.3 is **free at creation and a
migration afterwards** — which is why the clone runbook places it at t=0.

> **Assumption not verified: that issuance is cheap and unlimited.** Nobody has asked the operator
> whether there is a cap, a cost, or a lead time on issuing N keys. Both this clause and §5.5 assume
> there is not. It is an **operator gate**, and it is the same class of unverified substrate
> assertion as §5.1's overlap property.

### 5.4 Rotation touches exactly one identity

Because no key is shared, replacing or revoking a key affects only its one identity. Every key
has a named owner and a refresh schedule. **Replacing a key is a routine chore, not an
emergency** — and a rotation mechanism that has never been exercised should not be assumed to
work. Until **O1** (§9) is designed, rotation is manual and operator-coordinated.

> **It has now been exercised, twice, and this clause is still not earned (added v1.8.1).** The
> 2026-10-20 and 2026-10-29 rotations succeeded across every surface — and were **manual
> multi-surface surgery**, with one holder (views-faoapi's daily-monitor Actions secret) forgotten
> and caught only because its own runbook had been written to name it (**C-345**: a dead key there
> leaves the job *green*, because being broken is what stops it reporting). So "routine chore"
> remains aspirational: **C-27** is open, there is still no secret store, no injection-at-launch
> and no per-process slots, and the list of surfaces is hand-maintained in
> [`key_inventory_and_rotation.md`](key_inventory_and_rotation.md) §4. What the rotations prove is
> that the procedure works when followed by the one person who holds it, which is evidence, not a
> mechanism — and **C-82** is the entry that says so.
>
> The overlap property the §5.1 blockquote above records as **UNRATIFIED** is also now **answered
> by the substrate**: Appwrite's documented rotation is *create → repoint → confirm → delete*, and
> both keys are live through the middle steps, so two live keys for one identity **is** expressible.
> Updating a key in place is expressible too, and leaves the secret unchanged — see §8.

### 5.5 Least privilege — with teeth, and with a sequencing gate

> **No key held by a long-running process carries any scope that can CREATE a container or
> alter structure. As Appwrite names them today:** `buckets.write`, `databases.write`,
> `tables.write`, `columns.write`, `indexes.write` — **and the deprecated aliases still ticked
> on every live key:** `collections.write`, `attributes.write`.

**Corrected 2026-11-12 (v1.8.0), and the correction is the interesting part.** This clause
previously read *"`buckets.write`, `databases.write`, `collections.write`, or `attributes.write`"* —
**four names, two of them Appwrite's retired vocabulary.** `collections` and `attributes` were
renamed `tables` and `columns`, and §2's scope enumeration records that **both generations are
ticked on both platform keys**. So a key could satisfy this clause word for word and still create
tables, columns and indexes. The clause claimed to make provisioning *impossible* while naming
neither current-generation scope.

Two things follow, and both are worth stating rather than quietly fixing:

- **It was never one name short; it was one AXIS short.** No amount of adding names finds a
  renamed vocabulary — the same failure shape that let this repo's own documentation validator
  skip the seam contract by matching `Accepted` against a file that says `ACCEPTED` (C-09, and
  views-pipeline-core's C-356 for the platform-wide count). Enumerating values is the defect.
- **Nothing was ever narrowed against the short list**, so no repo loses a passed gate: §5.5's
  sequencing gate has never been cleared and **no tier key has been issued**. This correction
  therefore obliges nobody. Had a key been narrowed first, this edition would have revoked a
  completion claim instead of a sentence.

Found by views-pipeline-core while making the provisioner bring up an empty project
(`indexes.*` had never been exercised because every index on the shared project was created by
hand in the console years ago), and sharpened here against the registry's own scope tables.

This is the **substrate-level enforcement of §6**. §6 binds *code* not to auto-provision — a
discipline enforceable only by review. This clause makes the phantom-bucket failure
*impossible*: a process whose key cannot create a bucket cannot create one at a typo'd
coordinate, whatever the code does. Belt and braces, and the braces do not depend on anyone
remembering.

**Sequencing — binding, and derived from observed evidence, not from principle.** This clause
cannot be satisfied by console action alone, because the incumbent client's *ordinary* write path
provisions transitively, at **four** sites (þing-02 S15, all verified by the owning seat):

| Call site, `views-pipeline-core@43362f7:views_pipeline_core/…` | Provisioning it reaches |
|---|---|
| `…/modules/datastore/datastore.py:350-370` | catches `storage_bucket_not_found` → **creates the bucket and retries** — the site an operator hits first |
| `…/modules/appwrite/file.py` `upload_file_with_metadata` → `:2205`, `:2351`, `:2395` | `create_metadata_collection_if_not_exists` |
| `…/modules/appwrite/file.py:1228` | `create_database_if_not_exists` |
| `…/modules/appwrite/file.py:1238`, `:1264` | `_create_dynamic_attributes` — attributes **inferred from the payload**, so the collection's shape is whatever the last caller sent |
| `…/modules/appwrite/file.py:2811` → `:2882` | bucket **and** database |

Narrowing that key today breaks every upload. **The order is therefore forced:**

> **fix C-231/C-227 → probe a scoped key → issue tier keys → declare schema → relocate `create_*`
> → narrow scopes.**

**Amendment 1 — the gate binds before *issuance*, not only before narrowing.** A tier key could
otherwise be cut with wrong scopes and fail only in production. Added by the seat that pays for it.

**Amendment 2 — the probe's key shape is normative.** The two reads are in different scope
families: the de-dup lookup is a **database** read and the verify step a **storage** read, and the
destructive branch is entered only when the lookup *succeeded*. A **wholly** read-restricted key
never reaches it and **passes benignly, certifying nothing**. The probe key must therefore have:

> **database read, and no bucket file read** — plus a wrong bucket id.

Without that shape the gate is theatre, and þing-02 struck one clause for being exactly that.

**Why the fix comes first, and it is not a priority ranking.** `get_file` collapses every
`AppwriteException` into one `success=False`; the de-dup path reads that as "orphan" and **deletes
the metadata document**. *File genuinely absent*, *wrong bucket id* and ***key lacks read scope***
are indistinguishable — so **a key that is correct under this contract could begin deleting valid
metadata the day it is issued.** That branch ran **108 times in production** on FAO's outbound
delivery on 2026-07-27, harmlessly, because the files were readable. This is a **precondition of
issuing scoped writer keys**, not a line in a priority list.

**Narrowing is the acceptance test.** A lineage's §6 change is declared done when its delivery
runtime completes an upload under a key lacking **every provisioning scope named in §5.5's clause
above, in both generations of Appwrite's vocabulary** — a substrate-enforced
proof that supersedes code review as evidence of completion. **Narrowing does not begin until the
20 scopes have been enumerated** (operator gate): nothing can be narrowed against a privilege set
nobody has listed.

### 5.6 Redaction — platform-wide and binding

Credentials in any carrier — env var, config field, request header, netrc entry, tool keychain —
are never logged; endpoints may be.

### 5.7 ~~Safety nets, per repo~~ — **STRUCK 2026-07-31 (þing-02 D5)**

> ~~Two mechanical checks, in every repo on the seam: a **secret scan** and a **registry check**.~~
>
> **Struck by its own author, under this contract's own admission test (§1), after both seats
> defending the clause withdrew on their own reasoning.** Secret scanning does not cross the
> Appwrite seam, so it is not this contract's to impose. The arithmetic is decisive: an
> organisation-level setting reaches **all 16 public repos**; a seam contract reaches **6**, and
> **10 of the exposed repos have no seat at this þing**. A clause covering a third of the problem
> while reading as coverage is worse than no clause.

**What survives, as a statement of fact rather than an obligation:**

> **A clean scanner run is a floor, not a proof.** Three limits are on the record and each was
> reported by the seat whose own clean result it undercut: (i) **prose** — a working password sat in
> an English sentence across three commits and no scanner flagged it; (ii) **merge-only content** —
> content existing solely as a merge resolution goes unscanned; (iii) **unreconciled coverage** — a
> seat reported 165 commits scanned against 226 reachable and declined to claim the gap.
> Scanning must additionally read **`.ipynb` cell contents**, which is exactly where the one real
> finding on this platform hid.

The replacement is an **organisation-level default**, not a clause, and it is an operator action.
Where a repo wants a mechanical check of its own, that is its own business and needs no
authorisation from this contract.

### 5.8 One definition, referenced — not one implementation, imported

The rules in this section are stated **once, here**, and referenced by pinned URL. They are
**not** a shared library, and adopting them creates **no dependency edge on views-appwrite** —
which remains parked, per þing-01 `dómr_endurmat` E6 and the constitutional argument that homing
a document is not homing code (orð_14 §4).

Whether a shared *implementation* should exist is a separate, live question: **D8**, deferred
behind its own trigger. That trigger is not this section, and this section must not be read as
firing it. Should D8 activate on its own terms — cloning `views-faoapi` into a second consumer
API is Trigger 1 — the implementation question is answered then, on the ratified route.

**What this clause buys, and what it costs — both recorded** (þing-02 Ó-7). It buys the absence of
a dependency edge on a repo that ships nothing, and it has live evidence behind it: correction (i)
in §2 is a two-repo defect that reached a third repo *because* a client was shared. It costs
**three independently written clients** once the clones exist — faoapi, `un-crafdapi`,
`views-productionapi`. The **conformance vector** (below) guards one invariant across them and
guards nothing else. The alternative — one shared implementation — has evidence against it and **no
pricing anywhere in the record**. That residual is **unresolved, not refuted**, and it is the right
question for D8's trigger rather than for first contact.

**The conformance vector.** A shared *test*, hosted beside this contract and run by each client
against its **own** copy — no import, no edge. It asserts one invariant:

> Two distinct callers never share a cache partition, and a partition label is neither the key
> value nor derivable from it.

Pass/fail: (i) two distinct keys yield two distinct partitions; (ii) the label cannot be derived
from the key value; (iii) a request bearing key A never serves content cached for key B.

**The premise the vector was written on, now made explicit (v1.9.0).** The invariant above is not
an end in itself. It exists to stop one caller being served content it is not entitled to. Where
every caller is entitled to **byte-identical** content, per-caller partitions protect nothing and
a single shared copy discloses nothing — the invariant is satisfied vacuously and the pass/fail
clauses, which test the *mechanism* rather than the *property*, fail anyway.

A consumer may therefore run the vector in one of two modes, and **must declare which, in its own
repository, with the evidence**:

- **Partitioned** (the default, and the only mode available where entitlements differ). All three
  clauses apply unchanged.
- **Uniform-entitlement.** The consumer serves one artifact, identical for every caller, and keys
  exist only so that one caller can be revoked. Clauses (i) and (iii) are replaced by: *every
  caller is served the same bytes, and that is the declared product.* Clause (ii) **still applies
  without exception** — no label, log line, metric or filename may be the key value or derivable
  from it.

**Declaring uniform entitlement is a claim about the product, not about the cache**, and the
burden is on the consumer: it must cite the document that says every caller receives the same
thing. If that ever stops being true, the mode reverts and the partitions come back. A consumer
that cannot cite such a document runs partitioned.

**First and so far only user: views-crafdapi.** Its declaration is
`docs/ADRs/active/044_the_service_loads_the_forecast_itself.md` §4, citing
`docs/SERVICE_SPECIFICATION.md:16` — *"Same data for everyone, always. Separate keys exist only so
that one partner can be switched off."* The declaration carries the revert condition, and
`tests/test_uniform_entitlement.py` is its observer: the test fails if that sentence changes, and
its message names ADR-044 and this contract. **A revert condition with no observer is a sentence,
not a guard**, and that test is what makes this mode safe to grant.

views-faoapi is partitioned and nothing here changes that.

*Those locations were read at views-crafdapi `9cb6bc0`, on branch `code/load-at-start`
(PR views-crafdapi#229), which is not yet merged there. The commit id is given because it cannot
change; the branch can.*

This amendment is **permissive and obliges nobody.** A consumer that does nothing keeps the
behaviour and the test it has today. It is
authored from the **post-salt** implementation (§5.1) — written before that, it would encode the
fused behaviour as the reference and every clone would conform to the bug.

## 6. Failure semantics — raise, never provision

- **A wrong or missing coordinate raises, naming the offending coordinate.** On any path, read or
  write. Auto-provisioning of buckets/databases/collections/attributes is **opt-in, default off**,
  reachable only from deliberate setup entrypoints — never from ordinary operations. (The
  pre-contract behavior — silently creating a phantom bucket at a typo'd address — is the
  single most dangerous property this contract removes; þing-01 S8.)
- **A half-succeeded write raises.** A file landed whose metadata write failed is a failure, not
  a logged warning (the run-0 orphan; views-appwrite C-12, observed).
- Each client lineage flips to these semantics **independently** (no synchronized window), each
  preceded by a characterization test enumerating its `create_*` call sites, each declared done
  only after **real-exception-type tests and a live drill run in this order: amend → ship the
  raise change → drill the raise path → (test project exists) → drill the provisioning path.**
  Drilling before shipping would itself provision a phantom bucket in production.

## 7. Validation — the contract is executable

Every consumer runs an **in-process preflight at startup**: the resolved environment is validated
against the registry (names resolve; values match; on the write path, before expensive work),
failing loud with the exact variable name. Donor patterns: pipeline-core's
`PredictionStoreConfig.from_environment()`, faoapi's `_validate_appwrite_env()`,
views-datafactory's preflight/recurring-verification patterns.

A central **reference validator** (runnable, never importable; read-only; recurring) is
**deferred** behind the named trigger *operator ∧ test project* (views-appwrite #8). Until a test
project exists, **integration tests against the production project are forbidden**; read-only
preflight validation is the only permitted live check (þing-01 S23).

## 8. The substrate annex — schema, behavior, versions

The shared substrate's own properties are contract surface. Authoritative sources:
- **SDK behavior:** views-faoapi **ADR-018** (response normalization; the Pydantic/`model_dump`
  hazards) and pipeline-core's **C-217/C-219** record + real-SDK CI pins (`Client.call()` returns
  a parsed dict for `application/json` despite bytes annotations — broke the first FAO delivery).
- **SDK version:** views-faoapi **ADR-019** — `appwrite==19.2.0`, pinned below the
  `list_documents` removal; a declared pin silently diverging from the deployed runtime is this
  contract's pathology in dependency clothes.
- **Schema limits:** the metadata collection's filterable attributes (`name`/`category`/`type`)
  and constraints — notably `description ≤ 255` (learned from a production ERROR, run-0).
  **Corroborated 2026-11-12:** views-crafdapi measured its own serving queries and filters on
  `{category, type}` and `{name, category, type}` — exactly this list. The useful negative is that
  `loa`, which views-pipeline-core's own docstring examples filtered on, is reached by nothing
  serving; it is a real attribute written into every delivery document, but was never a filterable
  one. An example whose parameter is passed through to a query **is** the specification a new
  consumer reads, so a wrong example is a wrong contract.
- **Attributes are created ASYNCHRONOUSLY, and Appwrite returns before one is usable**
  (views-pipeline-core, 2026-11-11, PR #586). A document referencing an attribute that is still
  building is **rejected**. Every consumer that provisions and then immediately writes is exposed.
  Nothing on this platform ever waited — invisible for years because every collection's attributes
  predated every delivery by years, and **load-bearing the moment an empty project is brought up**.
  The reference implementation polls until each declared attribute reports available, treats a
  missing `status` field as available so it cannot invent a failure, and **waits** for
  "created but not yet listed" rather than failing on it: that is the same propagation window seen
  through a listing, and a bring-up that refused during normal propagation would be worse than the
  defect it guards. **Unconfirmed against a live instance:** whether the deployed Appwrite exposes
  the `status` field at all. Testable now that a non-production project exists.
- **Index keys have a size ceiling, and three filterable attributes very nearly exhaust it.**
  These attributes are `string(255)`; at utf8mb4's four bytes per character a compound index over
  three of them is **3060 bytes against InnoDB's 3072-byte limit — it fits by twelve bytes**, before
  any column Appwrite adds to its own indexes. A fourth cannot be added at all without capping
  lengths. The reference implementation caps at 64 and pins the arithmetic in a test.
  **The limit carries a precondition, stated here because `description ≤ 255` lacked one:** 3072 is
  the ceiling for **16K InnoDB pages**. At 8K it halves to 1536, where even *two* uncapped
  attributes (2040 bytes) would exceed it. Nobody has read Appwrite Cloud's page size, so the
  reference test asserts the **conservative 1536** — a declaration that fits only on 16K pages is
  one hosting change away from a bring-up that dies while creating an index.
- **The DEPRECATED scope names are the authorising ones, and reading the code does not tell you
  that** (added v1.8.1). During the 2026-10-29 rotation, a full source trace of every SDK call site
  **and** an independent second analysis both predicted Appwrite's modern namespaced scopes
  (`documentsdb.*`). **Both were wrong.** The server answered
  `401 general_unauthorized_scope missing scopes (["collections.read"])` and `(["documents.read"])`,
  because `appwrite==19.2.0` still calls the legacy
  `/databases/{db}/collections/{col}/documents` endpoints — so the scopes the console shows at the
  bottom of the Databases group tagged *Deprecated* are the ones that grant, and the modern-looking
  ones are inert. Measured by views-faoapi (#543). **This independently corroborates v1.8.0's §5.5
  correction**, which was derived by reading a prohibition list rather than by calling anything: two
  routes, one day apart, to the same finding — *the vocabulary has generations and both are live.*
  The operational rule: **a scope set is proven by a request, never by a call-site trace.**
- **The generations STOPPED being additive at Appwrite 1.8, and the bullet above is correct only
  for keys that predate it** (added v1.8.2). Appwrite 1.8 renamed the Databases API to **TablesDB**
  (collections → tables, documents → rows). A key created in the console **after** that rename is
  offered **only** `tables.*`/`rows.*`; such a key answers `databases.list_documents` with
  `401 general_unauthorized_scope` and `tablesDB.list_rows` with success — measured by
  views-crafdapi in the crafdapi project, 2026-11-13, and the reason views-postprocessing#327's
  CRAF'd delivery is blocked. So the rule is not "the deprecated names authorise"; that was a
  property of **keys issued while both vocabularies were offered**. The rule is:

  > **The API surface you call must match the scope generation your key carries.**

  Old key + Databases API works (production today). New key + TablesDB works. **New key + Databases
  API is a 401.** Old key + TablesDB was unmeasured until `pipeline-core-writer`'s nine scopes were
  read (below), and is still unmeasured by a *request*.

  **Three consequences worth stating, because each cost somebody a day.**

  First, **the additive era hid the dependency.** This contract's own registry recorded
  `crafd-caller-read` carrying `rows.read` beside `documents.read` in **August 2026**, annotated as
  *"the TablesDB-era twin… so the key reads via either the classic documents API or the new rows
  API"*. Both vocabularies being ticked by default is what let five repositories call a renamed API
  for months without noticing which one they were calling.

  Second, **a scope count taken at issuance is probably low.** `pipeline-core-writer` was recorded
  with *six* scopes at its 2026-10-29 rotation and reads **nine** (operator console, 2026-11-17,
  via views-pipeline-core#598): `collections.read`, `documents.read`, `documents.write`,
  `tables.read`, `rows.read`, `rows.write`, `buckets.read`, `files.read`, `files.write`. The six are
  exactly **one** database vocabulary plus storage; the three missed are the TablesDB twins the
  console ticked alongside. That is the same shape as `crafd-caller-read`'s 6 → 14 correction, and
  it predicts that **every** scope count on this platform taken at rotation time is an undercount of
  one generation. A hypothesis that fits the numbers, not a proven cause.

  Third, and this is the operational one: **a console read is an instrument nobody used for three
  weeks.** `pipeline-core-writer`'s write scopes were carried as *unproven* from 2026-10-29 to
  2026-11-17 on the stated grounds that proving them required a write to the production store — so a
  retired key was retained as a fallback and allowed to expire unused. The scopes were ticked all
  along, and a console read would have shown it on any of those days. **A credential question
  answerable by reading a key's own scope list must never be queued behind a production action.**
  The rule above still holds — a reading is not a request — but *"it needs a live write"* and
  *"nobody has looked"* are different claims, and the record stated the first while meaning the
  second. Related: **C-85**.
- **A key's name, scopes and expiry can be updated in place, and the secret does not change**
  (Appwrite docs, read 2026-11-12): *"Updating a key changes its name, scopes, and expiry while
  keeping the same secret."* The secret itself is *"returned once, on creation, and never again"* —
  there is no call that reads it back. So **extending an expiry propagates nothing** and a **new
  secret must be captured at creation or it is lost**. Creating long-lived keys through the Project
  API was deprecated 2026-08-17 and Cloud now blocks a key from creating another key, which makes
  issuance a **console** action and therefore the operator's (§9, þing-01 D4). Documentary, not
  measured here — flagged as such because §8's own standard is that an unmeasured substrate claim
  says so.

- **The two API surfaces address the same rows, and an OLD key can call the NEW one** (added
  v1.8.3). Measured 2026-11-19 with `pipeline-core-writer`, issued 2026-10-29 — before the rename —
  against the Datastore project's `file_metadata` database, by an operator-run read-only script:

  | Table | `databases.list_documents` | `tablesDB.list_rows` | first `$id` |
  |---|---|---|---|
  | `unfao` | OK, total **443** | OK, total **443** | identical |
  | `production_forecasts` | OK, total **1232** | OK, total **1232** | identical |

  `tablesDB.list_columns` answered as well (16 columns on `unfao`, 13 on `production_forecasts`).
  This is the **first request on this platform to use the TablesDB vocabulary**, and it completes
  the generation matrix: old key + old API works, old key + new API works and returns the same
  rows, new key + new API works, **new key + old API is a 401** (views-crafdapi, 2026-11-13). The
  write half stayed console-read only until 2026-12-01. **It is now proven by request.** At
  **03:18 UTC on 2026-12-01**, views-pipeline-core's 3.6.0 write probe (their #609) performed
  `create_file`, `create_row`, `delete_row` and `delete_file` with `pipeline-core-writer`, and a row
  written through TablesDB was returned by `databases.list_documents`. So `files.write` and
  `rows.write` are established the way §8 requires, and the generation matrix is now closed on both
  halves: v1.8.3 proved the two surfaces address the same rows for reads, and this proves it for
  writes. **Read** — reported by the views-pipeline-core session 2026-12-01; not re-run here.

- **Three mechanical facts a TablesDB migration must handle, none of which raises an error**
  (added v1.8.3, same run):

  1. **The list reply's key is `rows`, not `documents`.** Measured on the raw wire reply:
     `{rows, total}`. A call site that keeps reading `documents` off a row reply gets `None`, not an
     exception — a refused read and an empty read and a renamed field all look alike at the call
     site unless they are distinguished deliberately (views-models C-114).
  2. **`total` is an integer on the wire and a float through the SDK's model.** The wire gives
     `443`; the model declares `total: float` and yields `443.0`. A fixture or an assertion written
     against one shape fails against the other for a reason that has nothing to do with the data.
  3. **The SDK's row model hides the user columns.** On the wire the columns are flat beside the
     `$`-prefixed system fields. In the SDK's `Row`/`Document` model (pydantic, SDK ≥14) they live
     in a private attribute reachable only through `.data` or `.to_dict()`, so
     `model_dump(by_alias=True)` returns **the seven system fields and nothing else** — measured by
     this repository making exactly that mistake on the first run. Both SDK-19 consumers already
     carry a normaliser for it (`views-faoapi/src/views_faoapi/managers/appwrite/sdk_compat.py`,
     and views-crafdapi's file of the same name), written independently. Two copies of the same
     helper is a Phase 1 surface item, not a substrate fact.

- **A correction this repo owes: `appwrite.services.tables_db` does NOT require SDK ≥14** (added
  v1.8.3). This repository told views-pipeline-core that its pin of `appwrite>=13.4.1,<14.0.0`
  blocked the migration and implied a six-major upgrade. views-pipeline-core checked the installed
  13.6.1 and the 13.4.1 wheel: `appwrite/services/tables_db.py` is present in both, and their test
  suite already imports `TablesDB` from 13.6.1. The claim came from a **stale docstring** in
  views-crafdapi's `tests/test_sdk_compat.py:235` — *"Replacement (tablesDB.list_rows) does not yet
  exist in any released SDK"* — which was true when written and is contradicted by that same
  repository's own serving code today. §8's standard is that an unmeasured claim says so; this one
  did not, and it was relayed to another repository as a dependency requirement. The defect is
  **C-87** on the seam-home register.

## 9. Open items — named, owned, not pretended solved

- **O1 — secret-value rotation/propagation** (owner: operator + a small design task): the
  registry moves coordinates; no mechanism yet distributes a rotated key *value* to process
  environments. Tier-2 on the seam-home register. Until closed: rotation is manual and
  operator-coordinated.
- **O2 — the FAO external-caller credential** (owner: views-faoapi + operator; views-faoapi
  #279). **Partially addressed at v1.1.0, and explicitly NOT closed.** §5.1–5.4 answer the
  *key-hygiene* half: issuance per identity, scope, rotation, and the separation that makes
  revocation survivable. The **confused-deputy** half remains open — whether faoapi should
  authenticate the caller and then act under its **own** read credential instead of re-using the
  caller's key to reach storage. That question is untouched by this amendment; keeping
  caller-brings-own-key is a *deferral*, not a decision, and it is the open half of O2.

  > **ANSWERED FOR views-crafdapi, 2026-11-21 (v1.9.0). STILL OPEN FOR views-faoapi.**
  > views-crafdapi is issued `crafdapi-server` and takes the other branch: authenticate the
  > caller with the caller's key, then read storage under the service's own. The registry slot
  > `APPWRITE_CRAFDAPI_SERVER_API_KEY` records it, and §2 now carries both answers.
  >
  > **This does not settle faoapi, and it should not be read as pressure on it.** Two services
  > on one seam may legitimately answer differently — but the platform should hold that position
  > deliberately rather than by inattention. What is now owed by views-faoapi and the operator is
  > one of two things: follow, or record why not. Until one of them happens, O2 is half-answered
  > and this entry stays open.
  >
  > The key-hygiene half of O2 is unaffected and remains as settled at v1.1.0.
- **O3 — credential carriers outside the tier model** (owner: views-pipeline-core + operator).
  ~~§2 records session auth as vestigial and "being excised" — that excision is views-faoapi #274
  and covers faoapi only. `views-pipeline-core/.../modules/appwrite/file.py:359–412` still ships
  `SessionAuth`, which takes **email + password**: a credential kind that appears in no registry
  slot and fits none of §5.2's three tiers. Either
  excise it on the pipeline-core lineage too, or declare it as a slot with an owner.~~

  > **CLOSED 2026-08-11 — by excision, the first of the two options.**
  >
  > views-pipeline-core deleted the class (their #344). Verified in their code rather than from the
  > issue: `class SessionAuth` returns **zero** matches in
  > `views_pipeline_core/modules/appwrite/file.py` on their `main`, and the only two files still
  > naming it are tests asserting its absence —
  > `tests/test_modules/test_session_auth_is_gone.py` (`assert "class SessionAuth" not in
  > FILE_PY.read_text()`, plus the enum member) and a falsification stub.
  >
  > **So the email+password carrier no longer exists anywhere on the seam.** §5.2's three tiers are
  > again exhaustive over what actually ships, which is what O3 asked for.
  >
  > **The open item is struck through rather than deleted.** It was correct when written, it named a
  > real gap, and the record of a gap that got closed is more useful than its absence. §10:
  > supersession, never erasure.
  >
  > **It stayed open after its condition was met**, and that is worth recording too. The class went
  > on 2026-08-08; this closed on 08-11. In between, this contract's companion registry cited a class
  > that no longer existed — and views-pipeline-core's own falsification test was **red because of
  > our file**, asserting that a citation by `file:line` and the thing it cites must agree. Nobody
  > here noticed; their test did. That is the cross-repo case of C-71, and the argument for the
  > citation being checked rather than remembered.

## 10. Change process

Supersession, never erasure; every change bumps the version; consumers reference a pinned
tag/commit and upgrade deliberately. The registry and this contract version together. Disputes
about this contract return to the þing (or its successor process) — the seam's decisions belong
to the platform, not to any one repo.

**A published version tag is never moved.** A git tag is a *movable* reference: `git tag -f` plus a
force-push repoints a name that consumers believe is frozen, which reintroduces exactly the
mutability the pinning rule exists to remove. A commit id cannot lie about its content; a tag can.
The tag is therefore the readable handle **and** this sentence is what makes it trustworthy. To
correct a published version, cut a new one — `platform-001-v1.2.1` — and supersede.

**A tag cut in error may be deleted — before it is relied on, and only then (added v1.6.0).** The
rule above protects a name consumers *believe is frozen*. A tag whose name and content disagree
**from the moment it is pushed** protects nothing and misleads everything: it is not a frozen
reference, it is a false one. Leaving it in place to honour the letter of the rule preserves a trap
rather than a guarantee. Such a tag may be deleted and re-cut, subject to **all three** of:

1. **The mismatch is between the tag's own name and its own content** — the tag names an edition it
   does not contain. This is not available for a later change of mind about an edition that was
   correct when cut; that case is what "cut a new one and supersede" is for, and it stays.
2. **No repository pins it — verified by searching every consumer, and the search recorded.** Not
   "probably nobody yet"; the actual result, written down. If anything pins it, the tag has been
   relied on and this exception is closed.
3. **The deletion and its reason go in the amendment log**, so the tag's brief existence is on
   record. A silently deleted tag is a worse defect than a wrong one, because nothing marks it.

Fail any of the three and the first rule governs: leave it, cut the next version, supersede.

**Why this is stated rather than left to judgement.** It was written the day it was first needed —
`appwrite-seam-v1.6.0` was cut against a `main` that had not yet received v1.6.0, so the tag named
one edition and carried another. §10 as it stood had no answer for that, and the honest options were
to invent an exception on the spot or to preserve a known trap. Writing the rule first, and using it
second, is the only version of this that is not a precedent set by whoever needed it.

**The pin is a rule, and rules on this platform decay unobserved unless something checks them.**
As of 2026-07-31, of five consumer repositories: one pins to a commit and that pin is **stale**
(it points at v1.0.0); one links to `/blob/main/`, which is not a pin at all and silently changed
meaning when this version landed; three cite this contract by name with no reference. **Pinning is
the consumer's obligation, and an unpinned reference is a defect in the consuming repo**, not a
licence to edit this file freely.

**Versioning is versioning of the rules.** Where this contract records observed state (§2) rather
than obligation, that state is marked as such. A version bump driven only by an observation carries
no new obligation, and a consumer diffing two versions is entitled to that distinction.

### 10.1 Editions declare whether they oblige a consumer (added v1.6.0)

The sentence above promised that distinction and delivered it as **prose in an amendment log**. A
consumer cannot pin against prose, so in practice every consumer pinned against `[meta] version` —
which moves on every edit — and each of them therefore treated an observation exactly like an
obligation.

**The measurement that made this a defect rather than an inelegance**, contributed by
views-postprocessing (views-appwrite#76): this registry moved **five times in four days**, and
**four of those recorded console facts that obliged nobody**. Their CI compares its pinned edition
against this file and blocks merges on a mismatch, and merging to their `main` *is the release to
FAO*. Four deliveries would have been blocked by changes that asked nothing of them. A gate that
fires mostly on nothing gets bumped reflexively, and that is how its one real firing goes unread.

**The rule.** `coordinate_registry.toml` carries an `[edition."<version>"]` row for every published
edition, and each row declares:

```toml
[edition."1.5.2"]
obliges_consumers = true          # does a consumer have to DO something to stay conformant?
summary = "..."                    # one line, in the consumer's terms
```

`[meta] obliges_consumers_since` names the newest obliging edition. **Consumers pin against that,
not against `[meta] version`:**

> **conformant ⟺ your_pin ≥ `obliges_consumers_since`**

An observation bump moves `version` and leaves the floor still, so a conformant consumer stays
green. A row that asks something of somebody raises the floor, and the consumer goes red **with
something to do** — which is the only state a red build should ever mean.

**What this repository guarantees, and what it does not.** Four guards hold the mechanical half:
every published edition has a row, every row states the boolean, the current `version` is
classified, and `obliges_consumers_since` matches the newest obliging row. All four were shown to
fail before being trusted.

**No guard can check the judgement itself.** Whether a change asks something of a consumer is a
fact about the consumer, and this repository is not the authority on that. `obliges_consumers` is
therefore the author's claim, stated where the affected party can read and dispute it. Before this
table it was neither stated nor disputable. **A consumer that believes a `false` is wrong should say
so on the edition's issue and we will re-cut** — that is cheaper than the alternative, which is
every consumer conservatively treating every edit as an obligation, i.e. exactly where we started.

**This does not replace `[meta] version`.** The version remains the edition's identity, tags remain
immutable (above), and a consumer wanting strict lockstep may keep comparing against `version` —
that is a legitimate, more conservative choice. §10.1 offers a floor; it does not impose one.

## 11. Amendment Log

### v1.9.0 — 2026-11-21 — a serving API stops borrowing its caller's credential, for one consumer

**What changed.** Three clauses move, and they are one change seen from three places.

**§9 O2** is answered for views-crafdapi. The confused-deputy question — whether a serving API
should authenticate the caller and then act under its own read credential rather than re-using the
caller's key — has been open since v1.1.0, where the contract recorded that keeping
caller-brings-own-key was *"a deferral, not a decision."* The operator decided on 2026-11-21, for
views-crafdapi. views-faoapi is untouched and O2 stays open for it; what is now owed there is
*follow, or record why not*, and the entry says so.

**§2** gains a row for views-crafdapi serving, carrying two identities: the partner's key to
authenticate, `crafdapi-server` to read. The table now shows two different answers on one seam,
which is the truth and was not visible before.

**§5.8's conformance vector** gains an explicit premise and two declared modes. The vector asserts
that two callers never share a cache partition. That was written for a service whose callers are
entitled to different content. views-crafdapi serves one artifact, identical for every partner,
with keys existing only for revocation — so per-caller partitions protect nothing there, while the
vector's mechanism clauses would fail a correct design. The amendment names the premise, lets a
consumer declare *uniform entitlement* with a citation to its own specification, and keeps clause
(ii) — no label derivable from a key value — binding in both modes. **Permissive: a consumer that
does nothing keeps today's behaviour and today's test.**

**In the companion registry.** A new slot, `APPWRITE_CRAFDAPI_SERVER_API_KEY`, planned and not yet
created. The read tier's scope list is corrected from `documents.read`/`databases.read` to the
post-1.8 vocabulary, because a key created in the console today is not offered the old names and a
key issued against the superseded list would have been un-issuable as written.

**Two things deliberately not done.** The key is **not created** — the operator creates it at
deployment, and the slot says so. And its two scopes are **unproven**: §8's rule is that a scope
set is proven by a request, and views-crafdapi has undertaken to exercise both before the service
goes live. Until then the slot records an intention.

**Classification.** CLAUSE-CHANGING, so not observation-driven in §10's sense. **Obliges nobody**:
no consumer must act, no existing test turns red, views-crafdapi adopts by choice, and
`obliges_consumers_since` stays at **1.5.2**.

*A different v1.9.0 was drafted and withdrawn at rýni on 2026-11-12 (þingit `9fe463a`) because its
arithmetic would have obliged all six consumers. It was never cut. This edition shares nothing with
it but the number, and the registry's amendment stack says so too.*

### v1.8.3 — 2026-11-19 — the new vocabulary is proven by a request; no clause changed

**What changed:** §2's `pipeline-core-writer` row records that the read half of the new vocabulary
is request-proven and the write half is not. §8 gains three entries: the measurement itself, the
three mechanical facts that came with it, and a correction of a claim this repository made to
views-pipeline-core from a stale docstring rather than a check. `[edition."1.8.3"]` is
observation-driven; `obliges_consumers_since` stays at **1.5.2** and nothing is owed by any
consumer.

**Why it is an edition at all.** §8 existed to hold the substrate facts that only a request can
establish, and until this run every TablesDB fact in it came from one 401 in another project. The
platform now has a positive measurement on its own producer key: both surfaces answer, and they
return the same totals and the same first row id. The three mechanical facts matter more than the
scope result, because none of them raises an error — each one turns into a silently wrong answer at
a call site, which is the failure class cluster J exists for.

**What it does not establish.** Nothing was written. `rows.write` and `files.write` remain
console-read only, and §8's standing rule stands: a scope set is proven by a request. The first
real write through the new vocabulary is views-pipeline-core's own S10.

### v1.8.2 — 2026-11-17 — the scope generations stopped being additive; no clause changed

**Status: ACCEPTED** — observation-driven per §10. No clause changed, `obliges_consumers_since`
stays at **1.5.2**.

**What happened.** Appwrite 1.8 renamed the Databases API to TablesDB. views-crafdapi measured, in
the crafdapi project on 2026-11-13, that a key created in the console after the rename is offered
only the new vocabulary and is **refused** by the old endpoints: `databases.list_documents` returned
`401 general_unauthorized_scope`, `tablesDB.list_rows` succeeded. That is a change in kind, not
degree. Every earlier generation was additive — this contract's registry recorded a key carrying
`rows.read` beside `documents.read` in August 2026 — and the additivity is precisely what allowed
five repositories to go on calling a renamed API without discovering which one they called. The
rename is now blocking the CRAF'd delivery (views-postprocessing#327) because views-pipeline-core
still calls the Databases API at 31 sites.

**What changed here.** §8's deprecated-scopes bullet is **corrected rather than replaced**: it is
true for keys issued while both vocabularies were offered, and misleading for anything issued
today, so the rule is restated as *the API surface you call must match the scope generation your key
carries*. §2's table records `pipeline-core-writer` at **nine** scopes spanning both vocabularies,
from an operator console read on 2026-11-17 (relayed via views-pipeline-core#598), correcting the
six recorded at its rotation.

**Two findings §8 now carries that are not about Appwrite.** A scope count taken at issuance is
probably an undercount of one generation — the 6 → 9 correction here has the same shape as
`crafd-caller-read`'s 6 → 14. And a credential question answerable by reading a key's own scope list
must never be queued behind a production action: these write scopes were carried as *unproven* for
nineteen days on the stated grounds that only a production write could settle them, a retired key
was retained as their fallback and expired unused, and a console read answered it on the day the
fallback died. Related: **C-85**.

**What this does not settle.** A console read is not a request, so §8's standing rule is unchanged
and views-pipeline-core's pre-merge read-only live call is still the proof. Nor does it settle that
the deprecated endpoints keep working: they are the retired half of a renamed API being called by a
pinned SDK, and the migration is the answer to that, not this key's generosity.

### v1.8.1 — 2026-11-12 — the key inventory was three weeks stale; no clause changed

**Status: ACCEPTED** — observation-driven per §10. No clause changed, `obliges_consumers_since`
stays at **1.5.2**.

**What happened.** Both platform keys were rotated on 2026-10-20 (the FAO split) and 2026-10-29
(the producer and server keys) to least-privilege successors expiring in **2027**. §2's
observed-state table and the registry's `[secret.*]` slots still described the predecessors and
declared a platform-wide outage on **2026-11-17**. On 2026-11-12 a session in this repository read
that and reported a five-day emergency to the operator — who had already answered the question from
the console **twice**: 2026-11-11 (þing-04 **G2-1**) and 2026-11-12 (views-faoapi **C-259**, which
confirms FAO are on their own key and the console shows it in use).

**Why it is worth a version of its own.** Five repositories were current; the one whose documented
purpose is to be the inventory was not, and **nothing compares a registry slot against a console.**
þing-04's `aðgát §1` had named the contradiction a day earlier and could not resolve it:
*"different names, eleven months apart, successors or a stale registry, nobody knows which."* The
answer existed and had no path back here. That is register cluster **I** — *"no inventory stays
true"* — and the new entry is **C-85**.

**Changes:** §2 gains a current table beside the superseded one, each row carrying who established
it and when; §5.4 records that rotation has now been exercised twice and is still not the "routine
chore" the clause claims, and that the **UNRATIFIED overlap property is answered** — the substrate
does express two live keys for one identity; §8 gains two facts, one measured (the *deprecated*
scope names are the authorising ones on `appwrite==19.2.0`, found by a live 401 after two
independent source traces predicted otherwise) and one documentary (a key's expiry can be updated in
place without changing its secret, and the secret is readable only once). The companion
[`key_inventory_and_rotation.md`](key_inventory_and_rotation.md) is added as the seam's key
inventory, keyed by console key because **one variable name holds four different keys**.

**What is deliberately not claimed.** The 2027 expiry *times* are arithmetic, not a console reading.
`faoapi-caller-fao`'s three scopes are recorded as **unknown**, because the runbook that defines
them is wrong and a key built to it 401'd on every request (views-faoapi#543 / C-282). The scope
*counts* disagree across repositories and are unreconciled. **C-65 is resolved; C-27, C-57, C-66,
C-82 and the §5.5 narrowing are untouched.**

**v1.8.0 has no entry in this log** — it was recorded in the header's Amended row only. Noted rather
than back-filled: the gap is small, and inventing a retrospective entry is the shape of edit §10
forbids.

### v1.7.1 — 2026-08-13 — §4.2 struck; it had already been withdrawn once

**Status: ACCEPTED. This edition removes an obligation rather than adding one** —
`obliges_consumers_since` returns to **1.5.2**, and v1.7.0 is reclassified
`obliges_consumers = false`.

**What happened.** v1.7.0 added §4.2, "exactly one writer per class of value", as epic #26's story
S1. **S1 had been closed as unnecessary on 2026-08-02.** The clause was §5.9 in views-appwrite#27,
its pull request #30 was withdrawn, and the closing note gives the reasoning that still holds:
*"the clause was redundant where it was right, and wrong where it was new."*

- **Redundant where right** — §4 has said since þing-01 that coordinates are never copied into
  repo-local `.env` files as a source of truth; §6 raises on a wrong or missing coordinate; §7 makes
  the preflight fail loud. The disagreement case was already covered.
- **Wrong where new** — the novel part, that a launcher must refuse *even when the two writers
  agree*, was rejected then and is rejected now. It would make a correct environment an error.
- **The work went somewhere and is done** — #27's disposition was *"a latent hazard with a correct
  current behaviour is a test, not a clause"*, and enforcement moved to views-models#309, which
  shipped as `platform_env.sh`. Enforced by a program, not by prose.

**How it was re-added.** The author read epic #26's story table, grepped this document for "single
writer", found nothing, and concluded S1 was undone — **without opening S1's issue.** #27's closing
note ends: *"Before adding a clause, check whether the contract already says it."* The same failure
that produced the clause produced it again, against a note written to prevent exactly that.

**Two smaller errors from the same audit, corrected alongside.** A duplicate issue was filed on
`views-platform/docs` when #82 had covered it since 2026-08-01 — named in the very checklist being
audited. And epic #26 was reported as 8 of 10 rather than 9 of 10, because S1's closure was never
read. All three share one cause: **a summary table was read where the linked issues were the
evidence.** Register C-73.

**v1.7.0's tag is not reissued.** §10: a published tag is never moved, and this is supersession, not
erasure. A consumer pinned at v1.7.0 reads a struck clause and loses nothing. The §10 exception for
a tag cut in error does not apply — v1.7.0 was cut correctly and says exactly what it said.

**What this does not undo.** §10.1 and the `[edition.*]` table (v1.6.0) stand; the two `[contract.*]`
rows and their lifted caveats (v1.6.1) stand. Only §4.2 is struck.


### v1.7.0 — 2026-08-12 — exactly one writer per class of value (§4.2)

**Status: ACCEPTED. This edition obliges consumers** — the first since v1.5.2, and
`obliges_consumers_since` moves to 1.7.0 accordingly. Every launcher that assembles this seam's
environment is in scope.

**The defect, stated as what it is.** The platform resolved Appwrite configuration through two
mechanisms that both wrote the process environment, with nothing saying which won.
`views-models/postprocessors/un_fao/run.sh` sourced `.env`, then exported registry values over the
top. **The registry won because it ran second.** Reorder the two blocks and the semantics invert
silently, every test still green.

That satisfies the definition of a data race literally rather than by analogy — two paths to the
same data, both writing, nothing synchronising them. Statement order was the only discipline and it
was implicit.

**Why the rule belongs in the contract rather than in the launcher.** §2 already requires libraries
to receive credentials as parameters and never source or persist them. **Shell cannot express
that** — no parameter passing to child processes, only the global environment — so the layer where
the defect lives cannot comply by construction. A rule its implementing layer cannot state is a
rule that recurs, which is exactly what this class did.

**Conformance was read, not assumed.** `views-models/tools/credentials/platform_env.sh` declares
itself the only writer and is FATAL when the registry is unreachable; views-faoapi's and
views-crafdapi's `deployment/bootstrap.sh` build the service environment from the registry and abort
rather than falling back to a hand-written file. **The rule describes what the platform already
does** — which is the argument for stating it now, while compliance is free, rather than after
someone diverges.

**Why this was late, recorded because the lateness is the lesson.** S1 has no dependencies and lives
in this repository. It sat undone for eleven days while seven of the epic's ten stories shipped
elsewhere, and the epic was filed under "blocked on other repos" the whole time — including in
summaries written from this seat. **Nobody was blocking us. We had not looked.** The register carries
the class as C-73: this repository can see its own file perfectly and cannot see its relationship to
anyone reading it.

**What it does not require**, since the epic was twice misread as proposing it: not one `.env` for
the platform — impossible, views-faoapi deploys standalone. Not the removal of `.env` files, which
remain the right carrier for the secret. The end state is one secret and zero coordinates per
machine, which makes the file count stop mattering.


### v1.6.1 — 2026-08-12 — both contract rows become two-sided authorities (ADR-017 D5)

**Status: ACCEPTED.** No clause changed, no value changed, **nothing to re-pin**. Recorded as
`[edition."1.6.1"].obliges_consumers = false`.

**What the caveats said, and why they are now false.** Both `[contract.*]` rows carried a warning
that they were "a string a human typed" — deliberately self-deprecating, because when written
neither party checked itself against them. That was accurate for four days and stopped being
accurate on 2026-08-12.

**All four readers, verified in their code rather than read off their issues:**

| Row | Producer | Consumer |
|---|---|---|
| `UNFAO_CONSUMER_DOCUMENT_NAME` | views-postprocessing#239 — on their `main` | views-faoapi#379 — on their `development` |
| `UNCRAFD_CONSUMER_DOCUMENT_NAME` | the same assertion, parametrised over both partners | views-crafdapi#53 — on their `development` |

Two facts about those readers are worth naming rather than assuming. **Each fails under CI rather
than skipping** when it cannot reach the registry — three repositories independently arriving at
the rule this platform spent a week learning. And **views-postprocessing#248 retired the last
consumer-source read**, so "neither reads the other" is the present state rather than the end
state; ADR-017 §5's ordering held, the source-read went only once the row was checkable.

**What was NOT written into the rows, on purpose.** Both now state what they still do not prove. A
row is an authority for *what the label is*; it is not proof that a delivery is visible end to end.
views-faoapi binds its served-name constant to its row, but **nothing binds its query to that
constant** — `managers/prediction/manager.py:116-117` applies the name filter conditionally, so a
falsy name drops it silently, while `:435` applies it unconditionally. views-crafdapi has the same
gap. views-postprocessing carries the class as their register **C-92**.

That paragraph exists because the moment a row earns "both sides check" is precisely when someone
reads it as a guarantee it does not make. The caveat was **narrowed to what is still true**, not
deleted.

**One correction to the record.** The views-postprocessing seat's own note on #86 said neither check
was on its repository's default branch. By the time D5 was actioned that was half stale: their PR
#240 merged at 20:31 and their check **is** on `main`, with `main` level with `development`.
views-faoapi's remains on `development` only, their `main` 29 commits behind — which is stated here
rather than glossed, though it does not block: the caveat was about whether checks exist and bite,
and theirs runs on every pull request.


### v1.6.0 — 2026-08-11 — editions declare whether they oblige a consumer (§10.1)

**Status: ACCEPTED.** One new clause, one new registry table, four new guards. **Obliges nobody** —
and that claim is itself recorded as `[edition."1.6.0"].obliges_consumers = false`.

**The defect it fixes was in this document, not in any consumer.** §10 has always said *"a consumer
diffing two versions is entitled to that distinction"* — and then delivered the distinction as prose
in an amendment log. Nothing can pin against prose. So every consumer pinned against `[meta]
version`, which moves on every edit, and each of them treated an observation exactly like an
obligation. **The rule was right and unusable, which is indistinguishable from wrong.**

**What it costs a consumer today**, measured by views-postprocessing rather than by us: five
editions in four days, four of them console observations, each of which would have reddened their
build and blocked a merge — and their merge to `main` is the release to FAO.

**Shape.** `[edition."<version>"]` rows with `obliges_consumers` and a one-line `summary`;
`[meta] obliges_consumers_since` names the newest obliging edition. Consumers compare
`your_pin >= obliges_consumers_since`.

**Classification of every published edition, done here rather than left for later.** Three oblige:
**v1.3.0** (the ADR-011 rename), **v1.5.0** (the `[contract.*]` table and its first row), **v1.5.2**
(the CRAF'd row). Seven do not, including **v1.5.1**, which *unblocked* views-pipeline-core rather
than asking anything of them.

**Proven, not asserted.** Four guards, each shown to fail for its own reason before being trusted:
bumping the version without classifying it; a row missing its boolean; the floor disagreeing with
the table; and a newer obliging edition landing without the floor rising. Each failed the correct
distinct test and each was reverted.

**A process note worth keeping.** The first mutation run was *vacuous* and said so only because the
baseline was checked afterwards: the edition table was still uncommitted, so `git checkout --` on
the first revert deleted the work rather than the mutation, and the remaining three mutations
"passed" against a registry with no edition table at all. Redone with the table committed first.
This is the failure mode the whole of cluster G is about, produced while building a guard against
it.

**§10 also gains "a tag cut in error may be deleted", and this edition is why.**

`appwrite-seam-v1.6.0` was first pushed against a `main` that had **not yet received v1.6.0**. The
tag named this edition and contained the previous one. The cause was reading a *summary* instead of
the thing: a polling loop deduplicated the CI check list, collapsing a still-pending check against a
passing one, so a `BLOCKED` pull request was read as merged and the tag went onto v1.5.2's commit.

Before deleting it, condition (2) was verified rather than assumed — every consumer repository was
searched for `appwrite-seam-v1.6.0` and **nothing pinned it**. What consumers actually pin today is
`v1.4.1` (views-pipeline-core), `v1.4.4` (views-crafdapi) and `v1.5.0` (views-faoapi, read through
`git show` at the tag). The rule was published on `main` **before** the deletion, not written
afterwards to excuse it.

The bad tag existed for roughly twenty minutes. It is recorded here rather than erased, which is
condition (3) and the reason this paragraph exists.

**The limit, stated plainly.** `obliges_consumers` is a judgement, and no guard can check it —
whether a change asks something of a consumer is a fact about the consumer, and this repository is
not the authority on that. A consumer that thinks a `false` is wrong should say so and we re-cut.
That is cheaper than every consumer conservatively treating every edit as an obligation, which is
where we started.


### v1.5.2 — 2026-08-11 — the CRAF'd consumer document name; the FAO row's caveat narrowed

**Status: ACCEPTED.** No clause changed. One new `[contract.*]` row under the charter §4.1 already
grants, plus a correction to a caveat that had gone stale.

**The row.** `[contract.UNCRAFD_CONSUMER_DOCUMENT_NAME] = "un_crafd"` — the second and last row
views-appwrite#75 asked for. It **declares a value already in force**, it does not decide a new one.
Read in both repositories rather than taken from the issue: views-postprocessing writes it at
`views_postprocessing/crafd/product.py:40`, and views-crafdapi filters on it via
`APIPathManager("un_crafd")` at `src/views_crafdapi/managers/api.py:1273`, reaching the query at
`managers/prediction/manager.py:117`. Nothing changes behaviour; the agreement moves into the one
place both parties can read without reading each other.

**This row was believed blocked, and was not.** views-crafdapi#9 was recorded as the blocker. #9
defines CRAF'd's *data* contract — targets, geography, summary statistic, bucket. The document name
is a different fact, decided long ago. The block was inferred from an issue title rather than read
in the code, and the row waited days for a question that was never in front of it. Recorded because
this is the second time a cross-repo block has dissolved on inspection (§9 O3 was the first).

**Why declare it at all, when views-crafdapi is public and readable?** Uniformity. The FAO case
*needs* the registry because views-faoapi is private and cannot be read from CI. If only the private
partner's name lives here, the platform runs two mechanisms for one job — and the one exercised less
often is the one that rots. One mechanism is the point (#75).

**The FAO row's caveat is now wrong and has been narrowed.** It read "⚠ NEITHER IS IN PLACE YET".
**views-faoapi#379 landed on 2026-08-11**: `tests/test_seam_contract_binding.py` reads the registry
through `git show appwrite-seam-v1.5.0:<path>` — an immutable tag, so the edition cannot shift under
it — and **fails under CI rather than skipping** when the sibling or tag is absent. That is the
correct shape, and it is the same rule this platform wrote down the same day
(`views-appwrite/docs/contributor_protocols/carbon_based_agents.md`).

**The consumer half for CRAF'd is filed as views-crafdapi#53**, pointing at views-faoapi's
implementation as the reference rather than asking them to re-derive it.

**The producer side of both rows is still open** (views-postprocessing#238). Until it lands,
views-postprocessing verifies its mirror by reading the consumer's source — the mechanism these rows
exist to retire — and ADR-017 §5 rightly forbids removing that check first. **One side landing makes
a row look finished when it is half finished**, so both rows say so in their own `verified_by`.

**Consumers pinned at earlier tags are unaffected.** Tags are immutable (§10); `appwrite-seam-v1.5.0`
still resolves to the edition views-faoapi grades against. This is additive.

### v1.5.1 — 2026-08-11 — §9 O3 closed; a dangling cross-repo citation removed

**Status: ACCEPTED.** No new obligation — an open item closes and a stale reference goes.

**O3 asked for one of two things:** excise the email+password carrier on the pipeline-core lineage,
or declare it as a slot with an owner. **views-pipeline-core excised it** (their #344). Verified in
their code rather than from the issue: `class SessionAuth` returns zero matches in
`views_pipeline_core/modules/appwrite/file.py` on their `main`, and the only files still naming it
are tests asserting its absence. So the carrier is gone from the seam and §5.2's three tiers are
again exhaustive over what ships.

**The companion registry's entry is removed rather than struck through**, which is a departure from
§10's supersession habit and is deliberate. views-pipeline-core runs a cross-repo check —
`xfail(strict=True)` — asserting that a citation of that class in the registry and the existence of
the class must **agree**. It is built to turn red the moment the registry stops citing it: that XPASS
is their signal to convert the stub into a plain assertion. A struck-through entry would have kept
the substring alive, and their ratchet would never have fired — the citation gone in substance, their
detector unable to tell. **The history therefore lives here, in the contract, where it belongs; the
registry records what is.**

**Confirmed after the change:** their test now reports `XPASS(strict)`, which is the intended outcome.

**The lesson, which is why this is written up rather than just done.** Their class went on
2026-08-08. This contract's registry went on citing it, by `file:line`, until 08-11 — **so their
build was red because of our file for three days and nobody here noticed. Their test did.** A
`file:line` pointing into another repository is a claim that decays on someone else's schedule. Name
the thing; do not pin its address. Same family as C-71.

### v1.5.0 — 2026-08-10 — §4.1 added; the registry's charter widens

**Status: ACCEPTED.** The first substantive clause change since v1.2.0 — every bump between was
observation-driven. §4.1 admits a `[contract.*]` table to `coordinate_registry.toml`, for
**non-secret facts two parties on the seam must agree on which are not identifiers of a container.**

**What prompted it.** views-postprocessing uploads each delivery with a store-document `name`, and
the consuming API filters every query on that name. If the two drift apart the upload **succeeds**,
the file is stored and paid for, the consumer's endpoint returns **empty**, and nothing anywhere
raises. Their ADR-013 §4.1a: *"invisible to the consumer, not merely degraded."*

Verifying it required one side to read the other's source — impossible in CI when the consumer is
private, so the check ran on a laptop and skipped where it mattered. Their **ADR-017** answers it
with a rule worth adopting platform-wide:

> A fact shared across a public/private boundary is declared in the public contract surface. Each
> side verifies itself against that declaration. **Neither side reads the other's source code.**

**Why this registry, and what it costs.** It is public, versioned, has a change process, and is
already read by both parties — so a private consumer and a public producer can check the same fact
without either granting the other access. The cost is honest: this file was *"NON-SECRET
identifiers"*, and a document name is a term in a contract, not a container's address. **That is a
widening, and it is stated as one** rather than folded in quietly.

**Admission stays narrow** (§4.1): the parties must have to agree on it, and it must be neither a
coordinate nor a secret. A fact that does not fit is information about the fact, not a reason to
widen the table again.

**Two properties that make it safe.** No reader scans `[contract.*]` — all three scan exactly
`connection` and `target` — so an entry here **never reaches any process environment**; verified
against all three readers, which emit 16 lines before and after. And changing a row is an
**amendment**: both sides re-pin to the same new edition, which is what stops them reading different
editions and both passing while disagreeing.

**First and only row: `UNFAO_CONSUMER_DOCUMENT_NAME = "un_fao"`.** CRAF'd's label is deliberately
**not** included — that partner's data contract is still open on the consumer side, and bundling it
would stall the ready half behind the blocked one (views-crafdapi#39).

**The row is not yet an authority, and says so.** Neither the producer-side nor the consumer-side
check exists (views-faoapi#379). Until the consumer-side one lands, a producer check against this row
would prove only that two values this platform authored agree with each other — so ADR-017 §5
forbids removing the existing source-reading check until then. That constraint came out of this
repo's review of ADR-017 (views-postprocessing#232, Finding 1) and is written into their ADR.

**Requested, not presumed.** views-appwrite#75 asked; ADR-017 §5 now says the home is *"subject to
views-appwrite accepting"* rather than asserting it. Recorded because a ratified ADR in one repo
asserting a fact about another is how prose hardens on this platform — twice in the preceding week.

### v1.4.4 — 2026-08-05 — companion registry + §2 observed state; no clause changed

**Status: ACCEPTED** — observation-driven per §10. No clause changed.

§2's observed-state paragraph is rewritten against a console read rather than relayed testimony, and
its standing "nothing here has been read from a console" warning is **superseded rather than
deleted** — it was right, and the figure it hedged proved thirteen days wrong.

**Three things newly known:**

| | |
|---|---|
**Supersession names its citers. Added 2026-12-01 (v1.9.4).** When a fact here is superseded in
place, the superseding note states which downstream repositories are known to cite the superseded
fact. The A3(h) row below is the worked example and the reason the rule exists: it was superseded on
2026-11-11, and `views-postprocessing`'s two `product.py` declarations went on citing the question it
answered for twenty days, because nothing told them. That session has now measured four such gaps —
37, 14, 27 and 20 days — and found that the 2026-08-26 fix for the first two re-created the mechanism
by re-pointing the citations at another external gate. Naming the citers costs a line, and a relay
between sessions is otherwise the only mechanism either side has.

| **A3(h) answered** | **There is no non-production Appwrite project.** The `VIEWS Platform` organisation holds exactly one project, `Datastore`. This blocks views-postprocessing#18 and the þing-01 provisioning drill outright — not "pending", *absent*. **SUPERSEDED 2026-11-11 (v1.8.0): the operator created one** (views-appwrite#171 answered yes at þing-04 G2). #18 and the drill are unblocked; neither has been run |
| **C-66** | `crafd-caller-read` **never expires**. The only key held by an external party is the only one that cannot be forced to rotate — while both keys under this platform's sole control expire on 2026-11-17 |
| **C-56 closed at source** | the console shows `6 Scopes` on that key, confirming the correction rather than relaying it |

**A3(b) also answered, by observation:** the project holds three independent keys, each with its own
scopes and expiry, and new ones are self-service. So **two live keys for one identity is
expressible**, and §5.1's overlap-rotation story is mechanically possible — it was not obvious that
it was, and it is the precondition for rotating anything before 2026-11-17 without an outage.

### v1.4.3 — 2026-08-05 — companion registry only; no clause changed

**Status: ACCEPTED** — observation-driven per §10. Byte-identical to v1.4.2 in every clause.

The `VIEWS Pipeline Core` key's exact expiry is read: **2026-11-17 12:35**. þing-02 **A3(i)** is now
closed on both counts for every key on the seam, and §2's standing warning that its figures were
*"operator testimony relayed by a seat"* no longer applies to any of them.

**The finding is the coincidence.** Both platform keys expire on the same afternoon:

| Key | Expires |
|---|---|
| `VIEWS Pipeline Core` | 2026-11-17 **12:35** |
| `UN FAO` | 2026-11-17 **16:10** |

Three hours thirty-five minutes apart. **There is no stagger and no fallback** — at 16:10 that day
every identity on this seam is dead: every model and ensemble write, the un_fao delivery, the CRAFD
delivery, all preflights, and FAO's own read access.

**Both were previously recorded as `~2026-11-30`.** That relayed approximation stood for four months
and was **thirteen days late**. Anyone sizing the rotation against it believed in slack that does not
exist — and the FAO half needs external coordination, the one part that cannot be compressed at the
end. Registered as **C-65**.

This changes no obligation, which is why it is a patch rather than a minor bump. It changes the
*deadline* for work §5 already requires.

### v1.4.2 — 2026-08-05 — companion registry only; no clause changed

**Status: ACCEPTED** — observation-driven per §10. Byte-identical to v1.4.1 in every clause.

The `VIEWS Pipeline Core` key's twenty scopes are read from the console and recorded — the last
unenumerated key on the seam, and the þing-02 **A3(i)** gate, open since 2026-07-31. §2 has carried
a standing warning that its scope counts were *"operator testimony relayed by a seat"* and that
enumerating them was an operator gate. **That gate is now closed for scopes.** It remains open for
this key's exact expiry, still recorded as the unconfirmed `~2026-11-30`.

**The finding, which §2 asserted but nobody had checked: this key and `UN FAO` carry identical
permissions** — scope for scope, including both omissions. That does not weaken §5.3, whose floor is
about *revocability*, not privilege. It does mean **the key split alone buys no privilege reduction**:
both keys already hold everything, so separating them changes who can be cut off, not what a
compromised key can do. Narrowing is a distinct step from issuing tier keys, and D4's ordering
already says so.

### v1.4.1 — 2026-08-03 — companion registry only; no clause changed

**Status: ACCEPTED** — observation-driven, per §10. Byte-identical to v1.4.0 in every clause.

The CRAFD caller key's recorded scopes gain `buckets.read` and `tables.read`, ticked by the operator
in the console. As first issued the key held four read scopes and **could not authenticate a single
request** — views-crafdapi proves a key is real by listing buckets, so `buckets.read` is an
*authentication* requirement rather than a data-access one, and nothing about the key's purpose
suggests ticking it (C-56).

**Remediated at source; not yet verified end-to-end.** The console is authoritative for what a key
carries, and the operator confirms both boxes. Whether CRAFD's requests actually succeed is a
different question, answered by S11's smoke test (views-crafdapi#12) once the API is deployed — which
it is not yet.

**A probe was drafted and discarded**, recorded here because the reasoning generalises. It would have
had the operator paste a live secret into a shell to re-read something the console already displays.
The platform has spent real effort removing credential-handling steps; adding a ceremonial one back
for a test that answers nothing new is a bad trade, even when it is technically harmless. The console
shows the scopes — that is the check.

### v1.4.0 — 2026-08-02 — companion registry only; no clause changed

**Status: ACCEPTED** — an **observation-driven** bump in the sense §10 defines. Every clause is
byte-identical to v1.3.0. No consumer acquires an obligation by upgrading, and a consumer diffing
v1.3.0 against v1.4.0 is entitled to see exactly that.

**What changed** — all of it in `coordinate_registry.toml`:

| | |
|---|---|
| **CRAFD coordinates** | The four `APPWRITE_CRAFD_*` slots graduate `[planned]` → `[target]` with values. The operator created the bucket and metadata collection on 2026-08-02 — the shape the reservation inferred |
| **CRAFD caller key** | Recorded as issued (`crafd-caller-read`), with its console scopes enumerated — **and with the two missing scopes that stop it authenticating recorded alongside them** (C-56) |
| **Standing reservation rule** | Rewritten as a rule about the file rather than a note about four particular entries, after it inverted against its own data (C-54) |
| **Fourth identity** | `APPWRITE_DATASTORE_API_KEY.serves_identities` gains the CRAFD delivery — the graduation is what made that writer reachable (C-57) |

**Why this needed a version at all, given nothing normative moved.** §10 says *"every change bumps
the version"* and the registry's own header says changes come *"by PR to this file + a seam-contract
version bump."* Four coordinates became canonical under v1.3.0's number. Three consumers
(`views-pipeline-core`, `views-postprocessing`, `views-datafactory`) resolve this contract through
`/blob/main/` rather than a pin, and `views-postprocessing` runs a drift test that compares the
registry's `meta.version` against its own pinned `"1.3.0"` — so the merge would have changed what
they read while every check stayed green. **A version that can stand still through a content change
carries no information**, which is the whole property consumers pin for.

`docs/validate_docs.sh` gains a check for this: the previous one compared the two version numbers to
each other and to nothing else, so *bumping neither* satisfied it.

**Nothing downstream breaks.** `platform-001-v1.2.0` and the v1.3.0 tag are not moved, per §10.

### v1.3.0 — 2026-07-31 — renamed; no clause changed

**Status: RATIFIED** — this version changes the document's *identity*, not its obligations. Every
clause is byte-identical to v1.2.0 apart from §1's pointer to the onboarding checklist.

**What changed**

| | |
|---|---|
| **Name** | `PLATFORM-001` → **The Appwrite Seam Contract**. File moves to `appwrite_seam_contract.md`. Recorded by [ADR-011](../011_naming_of_cross_repo_contracts.md) |
| **Alias** | `PLATFORM-001` retained as a `Former name` header row. Historical text, this log, and þing records keep the old name deliberately |
| **§1** | Gains a five-line pointer to [`joining_the_seam.md`](joining_the_seam.md), a **non-normative** onboarding checklist. Imposes nothing new |

**Why.** The identifier carried no information at the point of use, and on this platform that has a
measured cost: unreadable identifiers **hide staleness**. Two consumer repos are pinned at commit
`60674b2` — v1.0.0 — and neither noticed through two subsequent versions, because nothing about that
string can be compared by eye. `PLATFORM-001` fails the same way. The number also indexed a set of
size one. The maintainer reported being unable to remember what it referred to on three separate
occasions.

**Nothing downstream breaks.** Correctly-pinned URLs resolve against commits where the old filename
still exists. The alias catches readers arriving with the old identifier. The 76 prose citations in
the five consumer repos are tracked per-repo (views-faoapi#340, views-models#304,
views-pipeline-core#335, views-postprocessing#158, views-datafactory#395) and are explicitly
**cosmetic and non-blocking** — no consumer is asked to repoint a pin as part of a rename.

**`platform-001-v1.2.0` is not moved**, per §10. Anyone pinned to it continues to resolve to the
pre-rename file, correctly, indefinitely. That is the pinning rule working as designed, and it is
what makes a rename safe to perform at all.

---

### v1.2.0 — 2026-07-31 — ratified by þing-02; §5.7 struck

**Status: RATIFIED.** This is the first ratified version since v1.0.0 — **v1.1.0 was proposed and
never ratified**, and is superseded here by the assembly rather than by its author.

**Cause.** þing-02, *"Credential identity, key ownership and least privilege on the Appwrite
seam"* (`views_platform/þingit/02_credential_identity_key_ownership/`). Six seats plus an unstaked
doubter and lawspeaker; `orð_dómr.md` as amended by `dómr_endurmat.md` (E1–E11); operator sign-off.
v1.1.0's clauses were disposed of individually rather than accepted as a block.

| § | Disposition |
|---|---|
| 1 | **New**: cites the admission test by reference (A2′). The test is *not* contract text — it fails its own Q1, and a meta-rule exemption would have reopened §5.7's strike, which rested on that same question. Found by the reviewer against its own ledger row |
| 2 | **Ratified**, with four corrections owed to it — each supplied by the seat it cost (D1) |
| 5.1 | **Split** (D2): the cache salt lands now; the two-live-keys property is unratified and goes to the operator |
| 5.3 | **Ratified as amended** (D3): "environment" defined; the binding form is the floor, not the matrix |
| 5.5 | **Ratified**, amended twice (D4): the gate binds before *issuance*; the probe's key shape is normative |
| 5.7 | **STRUCK** (D5) — see below |
| 5.8 | **Ratified** (D6), the most attacked clause in the matter; plus the conformance vector, and its residual recorded |
| 10 | tag immutability, the pin-decay finding, and the observation-vs-obligation distinction |

**§5.7's strike is the finding of this version, and the clause count goes *down*.** Struck by its
own author under this contract's own admission test, after **both** seats defending it withdrew on
their own reasoning. Secret scanning does not cross the Appwrite seam. The replacement is an
organisation-level setting reaching 16 repositories where a clause reaches 6 — and ten of the
exposed repositories have no seat at any þing, so no clause here could ever have reached them.

**What this version deliberately does not do.** No identity store. No shared client library. No
platform-wide branch-retirement programme. No new secret-scanning clause. views-appwrite remains
**parked**: no repository imports it, and þing-01 D8's trigger is untouched.

**Corrections this version makes to its own predecessor.** v1.1.0's §2 was wrong in two ways that
mattered: it claimed `views-models/.env` was the credential *mechanism* (it is a document — there is
no `load_dotenv` in that repo), and its transitive-provisioning finding was written as though it
applied to views-faoapi (it does not — faoapi provisions never). Both were corrected by the seats
whose testimony they had made load-bearing.

**Known and unresolved, carried rather than papered over.** Three independently written clients
will exist once the clones are cut; the conformance vector guards one invariant and nothing else;
the alternative has no pricing in the record (§5.8). Whether the substrate can express two live
keys for one identity is unverified (§5.1). Whether key issuance is cheap and unlimited is
unverified (§5.3). Nobody has read the 20 scopes on either key (§2).

---

### v1.1.0 — 2026-07-31 — credential identity, least privilege with teeth, observed state

**Status: SUPERSEDED by v1.2.0, never ratified.** Proposed by views-appwrite and put to þing-02,
which disposed of its clauses individually — five ratified (three with amendments), one struck.
Consumers pinned to v1.0.0 were unaffected throughout.

**Cause.** Two inputs. (1) A draft platform ADR from the views-faoapi seat
(*"How VIEWS APIs Handle Keys and Who Owns Them"*, 2026-07-31) proposing general key-ownership
rules and nominating this contract's home as their host. (2) First direct observation of the
Appwrite console by the operator, plus a trace of the incumbent client's provisioning call sites
— evidence no seat held at þing-01, when key scopes were recorded as *"unknowable from evidence"*
(S22).

**What changed.**

| § | Change |
|---|---|
| 2 | Identity table gains an observed-state column and a correction note: one platform key serves three of four identities; two keys exist, 20 scopes each, expiring ~2026-11-30 |
| 5.1 | **New** — identity / key / derived-label separation, and the key→identity mapping with its two-live-keys overlap property |
| 5.3–5.4 | **New** — one key per (identity × environment); rotation touches one identity |
| 5.5 | **New** — least privilege made enforceable (`no long-running process holds provisioning scopes`), plus the sequencing gate and the narrowing-as-acceptance-test rule |
| 5.7 | **New** — per-repo secret scan + registry check |
| 5.8 | **New** — one definition referenced, not one implementation imported; D8 explicitly not fired |
| 9 | O2 restated as half-addressed; **O3 added** (SessionAuth email+password carrier) |

**What was rejected from the source draft, and why.**

- *"`views-appwrite` has to be a real, working dependency before we clone anything"* and *"use
  views-appwrite for the key model, the private-box rule, and the no-cross-serve check — don't
  copy them."* **Rejected.** These make this repo an importable runtime dependency, reversing
  `dómr_endurmat` E6 (scaffold deferred; repo parked) and pre-empting **D8**, which is
  trigger-gated. §5.8 states the distinction that preserves both: the *rule* is shared, the
  *implementation* is not. Nothing here prevents D8 activating on its own trigger.
- *"Decide the rules first, then fix the key."* **Rejected as a platform clause** — a live
  compromised credential is an incident, not an input to a design process, and the two are not
  coupled: a like-for-like reissuance requires no rules. Recorded here because the reasoning
  would otherwise propagate to the next incident. The operator has decided to sequence
  remediation behind governance; that is the operator's call to make and it is noted, not
  contested. The clause does not enter this contract.
- *Caller-authentication policy* (the draft's Rule 6 and §5 adoption runbook). **Not adopted
  here** — this contract governs how a process authenticates **to Appwrite**, not how a web API
  authenticates its own HTTP callers. That is views-faoapi ADR-027's subject. Generality alone
  does not make a rule this contract's: the test is *general* **and** *about the Appwrite seam*.

**Factual corrections to the source draft, from evidence.**

- The draft states the leaked key's replacement would cut off *"FAO, the developers, and
  operations."* Operations runs under a separate key (`VIEWS Pipeline Core`), so the blast radius
  is FAO plus developers. The wound is real; its stated extent was not.
- The draft locates key-sharing only in the `UN FAO` key. A **second** three-identity sharing
  exists and is arguably more consequential — the platform key that writes into FAO's outbound
  bucket (§2).
- Least privilege is not achievable by console action for the platform key: the incumbent
  client's ordinary upload path provisions transitively (§5.5 table). The draft's Rule 3 assumes
  otherwise.

**Register effect (views-appwrite, the seam-home register).** C-27 (O1 rotation) gains a date:
both live keys expire ~2026-11-30, so an unexercised rotation mechanism meets a forced deadline.
C-28 (O2) narrows to the confused-deputy half. New material for C-21's hazard class: a key whose
scopes exceed its process's need is "production power reachable without a deliberate choice."

**Companion registry.** `coordinate_registry.toml` moves to 1.1.0 with this amendment: the
*"Legacy single key"* entry is replaced by the two observed keys with their console names, served
identities, and scope/expiry observations; `FAO_CALLER_API_KEY` is listed as a caller slot with
its owning contract; the planned tier slots gain §5.1 identity metadata; and an `[unmodelled]`
section records the O3 carrier. The registry and this contract version together (§10).

---
*Ratified 2026-07-28 (þing-01, as amended by dómr_endurmat E1–E9). Implementation lands via the
27-issue ledger recorded in the þing's `issues.gh`; this repo's rows: #2–#9. Amended 2026-07-31
to v1.1.0 (§11) — **proposed, pending seat acceptance**.*
