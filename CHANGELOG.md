# Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## v0.16.1 - 2026-11-30
#### Bug Fixes
- (**cli**) keep a provenance comment for every inlining on one carrier - (7158963) - Jacob Alheid
- (**cli**) write each # CONFORMS comment once per inlining - (20e810a) - Jacob Alheid
#### Documentation
- (**cli**) say which obligations --missing lists, and what changes a stamp - (20eab4f) - Jacob Alheid
- (**cli**) state what a stamp covers and what the citation reports leave out - (6bf6f0c) - Jacob Alheid
- (**cli**) add cite and citations to the overview block and complete the implement path - (1e76adb) - Jacob Alheid

- - -

## v0.16.0 - 2026-11-28
#### Features
- (**cli**) add yass citations to check the citations tests carry - (810e1bf) - Jacob Alheid
- (**cli**) add yass cite for obligation citations - (4c44370) - Jacob Alheid
#### Bug Fixes
- (**cli**) judge a cited file by the path the loader gives it - (cfaad64) - Jacob Alheid
- (**cli**) take a marker for a citation only when its token names a document - (67c8bc6) - Jacob Alheid
- (**cli**) read a test file's name alike in any casing, and never take a spec file for one - (0bb7bb4) - Jacob Alheid
- (**cli**) name no slot a document declares twice - (5e5e3e1) - Jacob Alheid
- (**cli**) resolve a citation only within the project file set - (41a2fe3) - Jacob Alheid
- (**cli**) count an obligation no target can address in the coverage total - (c095c28) - Jacob Alheid
- (**cli**) hold citation findings until every file of the scope is read - (e3eb372) - Jacob Alheid
- (**cli**) write a citation only for a document a ref target can address - (54bdd98) - Jacob Alheid
- (**script**) keep a request failure's path whole in the citations gate - (e3e3647) - Jacob Alheid
- (**script**) keep a citation's file path whole in the gate report - (312e855) - Jacob Alheid
#### Documentation
- (**cli**) state the citation scope and complete the catalogue entries for citations - (67395c3) - Jacob Alheid
- (**cli**) say that a parse failure names the file, not the target - (85760ab) - Jacob Alheid
- (**cli**) say what cite takes to refresh a citation, and when a report exits 1 - (d3c54b0) - Jacob Alheid
#### Tests
- (**cli**) give the named pipe a test of its own - (5309e52) - Jacob Alheid
- (**cli**) tighten the citation test helper and cite only what each test exercises - (63e68ac) - Jacob Alheid
- (**cli**) cite the scope obligation from the file-name test - (0ae98f2) - Jacob Alheid

- - -

## v0.15.0 - 2026-11-25
#### Features
- ship the shakefu/yass/setup GitHub Action - (2e258c2) - Jacob Alheid
#### Bug Fixes
- (**cli**) require every directory on the way to a PATH to be readable - (e2780d8) - Jacob Alheid
- (**cli**) refuse a PATH a nearer project root governs, and resolve a file link by its own name - (cf5c7cd) - Jacob Alheid
- (**cli**) anchor root discovery on the first PATH operand - (bdfe998) - Jacob Alheid
- (**spec**) require every directory on the way to a PATH to be readable, and make the PATH refusals disjoint - (3aa3ce4) - Jacob Alheid
- (**spec**) refuse a PATH a nearer project root governs, and resolve a file link by its own name - (1865f48) - Jacob Alheid
- (**spec**) anchor root discovery on the first PATH operand - (e54e7d5) - Jacob Alheid
#### Documentation
- (**cli**) state that an unreadable directory on the way to a PATH outranks the project refusal - (8b1b67a) - Jacob Alheid
- (**cli**) say records, not diagnostics, are relative to the project that answered - (27f3d27) - Jacob Alheid
- (**cli**) state the nested-root refusal and how later commands find the same project - (081c14d) - Jacob Alheid
- (**cli**) PATH operands anchor root discovery for the checking commands - (91bcf81) - Jacob Alheid

- - -

## v0.14.0 - 2026-11-19
#### Features
- (**cli**) add yass explain for lint rule documentation - (86b9699) - Jacob Alheid
#### Bug Fixes
- (**cli**) tighten explain guidance and conformance checks - (9279b71) - Jacob Alheid

- - -

## v0.13.3 - 2026-11-17
#### Bug Fixes
- (**cli**) end validate when the ascent from a file outside the root cannot be read - (eae66b8) - Jacob Alheid
- (**cli**) fail root discovery and traversal on directories that cannot be listed or searched - (b29590a) - Jacob Alheid
- (**spec**) state validate's outcome when a file's ascent cannot be read - (00828ab) - Jacob Alheid
- (**spec**) scope the unreadable traversal rule to directories in the traversal - (0c243ed) - Jacob Alheid
- (**spec**) define directory "cannot be read" as lacking read or search - (afd9327) - Jacob Alheid
#### Tests
- (**cli**) cite specs and guard ref resolution in the unreadable-directory tests - (c491922) - Jacob Alheid

- - -

## v0.13.2 - 2026-11-13
#### Bug Fixes
- (**cli**) exempt pseudocode lines from design_code - (e0ab4a3) - Jacob Alheid
- (**cli**) report design advisories at the file line of a folded scalar - (8128127) - Jacob Alheid
- (**cli**) match the JavaScript function keyword as a whole word - (5b43b3d) - Jacob Alheid
- (**cli**) bound restatement tokens by non-letter Unicode characters - (e25efce) - Jacob Alheid
- (**cli**) break a clause at a period that closes a code span - (d91c88c) - Jacob Alheid
- (**cli**) count a nameless spec's USES toward design references - (aef721c) - Jacob Alheid
- (**cli**) check the modeline of a file that fails to parse - (20a225d) - Jacob Alheid
- (**cli**) report identical lint advisories once - (ca814e7) - Jacob Alheid
- (**cli**) report the non-specific tag `!` as a yaml feature - (4e75879) - Jacob Alheid
- (**cli**) compare scalar keys by tag and value in the duplicate-key check - (ecbc652) - Jacob Alheid
- (**cli**) treat a both-keys document as neither spec nor design - (96397ad) - Jacob Alheid
- (**cli**) fail validate on an unreadable referenced file - (6f566a3) - Jacob Alheid
- (**cli**) order validate and lint findings by file path with its suffix - (5f8724a) - Jacob Alheid
- (**cli**) validate the subcommand and its arguments before --version - (fd675d8) - Jacob Alheid
- (**cli**) reject an empty -C value with yass.args.empty - (b384306) - Jacob Alheid
- (**cli**) write a root description of "-" in the overview - (4ff29cb) - Jacob Alheid
- (**cli**) escape characters outside YAML's printable set in emitted scalars - (23bbc36) - Jacob Alheid
- (**cli**) pin block scalar indentation when any line is indented - (ea0a366) - Jacob Alheid
- (**cli**) report kind-mismatched references as refs edges - (8c16f8a) - Jacob Alheid
- (**cli**) never record line 0 for a parse failure - (1bf573c) - Jacob Alheid
- (**cli**) resolve plain scalars under the YAML 1.2 core schema - (c801071) - Jacob Alheid
- (**cli**) load each physical file once whatever its path spelling - (4394988) - Jacob Alheid
- (**spec**) skip code spans in the design_table pipe test - (2d50413) - Jacob Alheid
- (**spec**) restrict restated_fact to a field the identifier's record holds - (40481cc) - Jacob Alheid
- (**spec**) state the pseudocode lines design_code exempts - (eb730db) - Jacob Alheid
- (**spec**) scope validate root.not_found to files outside the start root - (dfd2779) - Jacob Alheid
- (**spec**) state validate's failure for an unreadable referenced file - (196a369) - Jacob Alheid
- (**spec**) report yass.args.empty for an empty -C value - (a456d17) - Jacob Alheid

- - -

## v0.13.1 - 2026-11-13
#### Bug Fixes
- (**cli**) resolve ref path tokens case-sensitively - (0a0dea8) - Jacob Alheid
- (**schema**) reject yass keywords as spec and design names - (46d55ba) - Jacob Alheid
#### Documentation
- align the guides and reference with the specs and CLI - (636c741) - Jacob Alheid
#### Refactoring
- (**cli**) share ref-file resolution and the directory listing cache - (3c538a4) - Jacob Alheid
- (**cli**) resolve ref paths through one cached helper - (25279d9) - Jacob Alheid
- (**cli**) remove the unused App.ref helper - (9c32800) - Jacob Alheid

- - -

## v0.13.0 - 2026-11-13
#### Features
- (**cli**) add --format json for record output - (6265d7e) - Jacob Alheid

- - -

## v0.12.2 - 2026-11-13
#### Bug Fixes
- (**lint**) cover an unparsed root file and tighten the lint spec - (89f2256) - Jacob Alheid
- (**lint**) state only the problem in prose advisory messages - (b60599e) - Jacob Alheid
- (**lint**) report a root file with no single named spec as an advisory - (9533d81) - Jacob Alheid
- (**query**) give an inserted obligation its carrier's lone guard - (f2dffbd) - Jacob Alheid
#### Documentation
- (**spec**) state lint severities, locations and fixed word lists - (5d1b98e) - Jacob Alheid
- (**spec**) state requirements hidden in reason clauses - (2e11742) - Jacob Alheid

- - -

## v0.12.1 - 2026-11-13
#### Bug Fixes
- (**cli**) state in --help that --filter matches the whole REF - (6e1d0f6) - Jacob Alheid

- - -

## v0.12.0 - 2026-11-13
#### Features
- (**cli**) lint obligations that restate a catalogued fact - (ee0feb5) - Jacob Alheid
#### Bug Fixes
- (**cli**) state only the problem in obligation-shape lint messages - (fd3a886) - Jacob Alheid
#### Refactoring
- (**cli**) catalogue the CLI's request-failure codes - (761a388) - Jacob Alheid

- - -

## v0.11.0 - 2026-11-10
#### Features
- (**cli**) lint source code and Markdown tables in design content - (7fe4bf7) - Jacob Alheid
- <span style="background-color: #d73a49; color: white; padding: 2px 6px; border-radius: 3px; font-weight: bold; font-size: 0.85em;">BREAKING</span>close the design type set and add catalog and schema designs - (335b081) - Jacob Alheid

- - -

## v0.10.1 - 2026-11-10
#### Bug Fixes
- <span style="background-color: #d73a49; color: white; padding: 2px 6px; border-radius: 3px; font-weight: bold; font-size: 0.85em;">BREAKING</span>(**cli**) report a malformed command-line target as yass.args.target_syntax - (4d20ae4) - Jacob Alheid

- - -

## v0.10.0 - 2026-11-07
#### Features
- (**docs**) carry an implementing document and lead with an implement path - (47bc624) - Jacob Alheid

- - -

## v0.9.0 - 2026-11-07
#### Features
- (**lint**) flag obligations that hold more than one requirement - (59c5786) - Jacob Alheid
#### Documentation
- state the absolute rules of obligation shape and both forms of a dead obligation - (76fc566) - Jacob Alheid

- - -

## v0.8.0 - 2026-11-07
#### Features
- (**docs**) split the carried documents to fit a 200-line read and lead with reading paths - (f846469) - Jacob Alheid

- - -

## v0.7.0 - 2026-11-07
#### Features
- (**lint**) flag open questions and keywords written into prose - (2a254d5) - Jacob Alheid
#### Documentation
- carry no Markdown tables in the documents served to agents - (f4e2041) - Jacob Alheid
- forbid open questions in specs and keep keywords in keys - (b897091) - Jacob Alheid
- tighten AGENTS.md indexes and record dev flow - (ab0f8b5) - Jacob Alheid

- - -

## v0.6.0 - 2026-11-02
#### Features
- (**cli**) point the synopsis at the orientation block - (f3c2494) - Jacob Alheid

- - -

## v0.5.0 - 2026-10-30
#### Features
- publish yass-validate and yass-lint pre-commit hooks - (e7f2659) - Jacob Alheid
#### Miscellaneous Chores
- drop CLAUDE.md shim; AGENTS.md is read natively - (677218e) - Jacob Alheid

- - -

## v0.4.14 - 2026-10-21
#### Bug Fixes
- (**cli**) name the silent-misresolution shape of an outside-root REF - (d111a5e) - Jacob Alheid
- (**cli**) reconcile ExitPolicy, signals, REF round-trips, and help text - (3d0928e) - Jacob Alheid
#### Continuous Integration
- validate and lint the repository's authored spec projects - (559962f) - Jacob Alheid, *Claude Opus 5.5*

- - -

## v0.4.13 - 2026-10-20
#### Bug Fixes
- (**spec**) stop encoding meaning in obligation order and place exhaustiveness in INVARIANT - (d696aa7) - Jacob Alheid

- - -

## v0.4.12 - 2026-10-20
#### Bug Fixes
- (**language**) align the derived schema and the string-value rules of issue #76 - (4161bd7) - Jacob Alheid

- - -

## v0.4.11 - 2026-10-20
#### Bug Fixes
- (**language**) resolve the ambiguities, gaps, and contradictions of issue #77 - (2010d3c) - Jacob Alheid
#### Documentation
- (**spec**) clarify list findings-status × --filter and the addressable DETAIL/RETURN contract - (87fb1c6) - Jacob Alheid
- fix stale and inconsistent documentation and site config - (62aac12) - Claude, *Claude Opus 5.5*

- - -

## v0.4.10 - 2026-10-20
#### Bug Fixes
- (**cli**) report a non-string version as not v1; report an unnamed root spec from lint - (721e556) - Jacob Alheid

- - -

## v0.4.9 - 2026-10-19
#### Bug Fixes
- (**cli**) reject non-regular or empty update binaries; bound update downloads - (4a4d8dc) - Claude, *Claude Opus 5.5*
#### Refactoring
- (**cli**) drop the update redirect allow-list - (99e2fb6) - Claude, *Claude Opus 5.5*

- - -

## v0.4.8 - 2026-10-19
#### Bug Fixes
- (**cli**) dedupe find fields and surface refs parse failures - (59e9e92) - Jacob Alheid

- - -

## v0.4.7 - 2026-10-17
#### Bug Fixes
- (**cli**) treat alias diamonds as renderable, not cyclic - (5569c33) - Jacob Alheid
- (**cli**) stop cyclic alias graphs from crashing query emission - (30a2a01) - Jacob Alheid
- (**cli**) keep query fragments well-formed and resolution honest - (0d15220) - Jacob Alheid

- - -

## v0.4.6 - 2026-10-17
#### Bug Fixes
- (**cli**) keep list stdout empty until every file loads, filter findings to the answer, count only emitted documents - (77f3821) - Jacob Alheid

- - -

## v0.4.5 - 2026-10-17
#### Bug Fixes
- (**cli**) resolve symlinked directory operands, stop cleaning target tokens, start -C files at their directory, treat bare dash as an option - (e71e3cc) - Jacob Alheid

- - -

## v0.4.4 - 2026-10-17
#### Bug Fixes
- (**install**) report broken installs, handle interrupts, unset HOME, piped help - (69a7c51) - Jacob Alheid
#### Documentation
- (**site**) add CLI guides and agent development workflows - (26844bb) - Jacob Alheid
#### Continuous Integration
- (**docs**) grant build job pages read as throttle insurance - (9681155) - Jacob Alheid
- pin docs actions, scope Pages perms, require Go, fix v0 describe - (5be0702) - Jacob Alheid
#### Miscellaneous Chores
- (**cli**) remove unused code and redundant start-directory resolution - (49264d4) - Jacob Alheid
- retire development experiments and clean up documentation - (0f7a0e4) - Jacob Alheid

- - -

## v0.4.3 - 2026-10-07
#### Bug Fixes
- <span style="background-color: #d73a49; color: white; padding: 2px 6px; border-radius: 3px; font-weight: bold; font-size: 0.85em;">BREAKING</span>replace hallucinated textla.dev schema URL with GitHub Pages - (b3296ca) - Jacob Alheid, *Devin*
#### Documentation
- (**guidance**) pre-handoff implementer-view review pass - (1e0dd6f) - Jacob Alheid
- (**guidance**) distinguish dead from shadowed error conditions - (ae342f3) - Jacob Alheid
- (**guidance**) consolidate case-coverage rules into a checklist pass - (55d4f6a) - Jacob Alheid, *Devin*
- (**site**) publish mdBook site and JSON schema to GitHub Pages - (a4871c4) - Jacob Alheid, *Devin*

- - -

## v0.4.2 - 2026-09-30
#### Bug Fixes
- clarify obligation null and normativity rules - (ce76098) - Jacob Alheid
#### Documentation
- address obligation rule review feedback - (7d0a4fd) - Jacob Alheid

- - -

## v0.4.1 - 2026-09-23
#### Bug Fixes
- (**cli**) call the corpus index every carried document, not every language one - (5dc2795) - Claude, *Claude Fable 5.1*
#### Documentation
- say carried documents, not carried language documents, everywhere - (9c313cf) - Claude, *Claude Fable 5.1*

- - -

## v0.4.0 - 2026-09-23
#### Features
- (**cli**) route the brainstorming flow from the overview block - (840dee9) - Claude, *Claude Fable 5.1*
- (**cli**) carry a brainstorming flow that elicits a spec from a user - (7385345) - Claude, *Claude Fable 5.1*
#### Documentation
- (**brainstorming**) word the flow for how agents actually follow it - (73661c0) - Claude, *Claude Fable 5.1*
- (**brainstorming**) ask about a retrofit's silences, not only its ambiguities - (e838283) - Claude, *Claude Fable 5.1*
- (**brainstorming**) add the retrofit mode and a pushed-diff review surface - (0ebb289) - Claude, *Claude Fable 5.1*
- (**readme**) add a quick start for working with an agent through yass - (63af8d0) - Claude, *Claude Fable 5.1*
#### Refactoring
- (**cli**) point the brainstorming flow at guidance, not restate it - (17b3077) - Claude, *Claude Fable 5.1*

- - -

## v0.3.0 - 2026-09-23
#### Features
- (**cli**) add yass update to replace the binary with the newest release - (411388a) - Claude, *Claude Fable 5*
- (**install**) add curl-able installer and Homebrew distribution - (75b46d8) - Claude, *Claude Fable 5*
#### Documentation
- document the installation and update paths - (4fa29ed) - Claude, *Claude Fable 5*
- add semantic agent navigation indexes - (caacd15) - Jacob Alheid
#### Refactoring
- simplify installer, formula staging, and update tests - (4875678) - Claude, *Claude Fable 5*

- - -

## v0.2.0 - 2026-09-16
#### Features
- (**cli**) orient a cold reader from bare invocation - (d1a845a) - Jacob Alheid
- (**cli**) implement the yass CLI from its spec set - (899fc45) - Jacob Alheid
- (**cli**) spec an agent-facing yass CLI merging three experiment branches - (23b64c3) - Jacob Alheid
#### Bug Fixes
- (**cli**) exempt the root-path line from the overview width test - (09fd3c1) - Jacob Alheid, *Devin*
#### Documentation
- (**cli**) fence the build prompt's reading scope to the spec set - (e5f26e4) - Jacob Alheid
- (**cli**) add build-prompt for implementing the CLI from spec - (004c184) - Jacob Alheid
- describe the orientation entry point and the carried corpus - (ff5c2a7) - Jacob Alheid
- add CLAUDE.md reading policy and CLI status note - (4ef864a) - Jacob Alheid
- add root CLAUDE.md with reading policy and CLI build notes - (82e447d) - Jacob Alheid
#### Build system
- (**cli**) ship release archives via cog pre_bump_hook - (5535e6f) - Jacob Alheid, *Devin*
#### Miscellaneous Chores
- drop leftover experiment CLAUDE.md - (b7425d0) - Jacob Alheid, *Devin*

- - -

## v0.1.0 - 2026-09-16
#### Features
- (**lang**) define the project root and require root.yass.yaml - (063bc5c) - Jacob Alheid
- (**lang**) draft design-block document type + relation partition (unadopted) - (1e8aa90) - Jacob Alheid
- (**script**) add cursor-agent wrapper for spec-following experiment - (f788380) - Jacob Alheid
#### Bug Fixes
- (**lang**) state the preamble key closure in the language definition - (87613f2) - Jacob Alheid
- (**lang**) reference the five per-slot specs from Slot - (14b4f5f) - Jacob Alheid
- (**lang**) redefine SEE on the resolution axis; no fourth relation - (76bd8e7) - Jacob Alheid
#### Documentation
- (**context**) added index file - (c5908f8) - Jacob Alheid
- (**context**) add DESIGN-BLOCKS proposal — design: document type, repurposed USES - (f7f1137) - Jacob Alheid
- (**context,experiment**) restructure documentation to stop confusing the AI - (2cfe1a6) - Jacob Alheid
- (**design-blocks**) update status — drafted into language via PR #16 - (afb6fc2) - Jacob Alheid
- (**experiment**) move out old prompts - (11d98b3) - Jacob Alheid
- (**guidance**) drop the parked test-taxonomy section - (510b09d) - Jacob Alheid
- (**guidance**) cut restated reachability rule and invented example - (1b4dc2b) - Jacob Alheid
- (**guidance**) drop the holding-doc disclaimer - (5fafaee) - Jacob Alheid
- (**guidance**) adopt the guiding principle into GUIDANCE - (ed2ea3d) - Jacob Alheid
- stop recording implementation status in the language reference - (1ebab7e) - Jacob Alheid
- scope GOAL.md and experiment docs as non-authoritative - (a690043) - Jacob Alheid
- add spec authoring guidance and format change recommendations - (422974d) - Jacob Alheid
- propose man-page alignment of v1 keyword vocabulary - (4053192) - Jacob Alheid
- capture triage notes; drop dangling DECISIONS.md refs - (67a20f1) - Jacob Alheid
- add implementation ordering guidance for spec documents - (0f07576) - Jacob Alheid
- add cross-implementation feedback from 7-language CLI experiment - (a0bd492) - Jacob Alheid
#### Miscellaneous Chores
- (**experiment**) remove ephemeral round-06/07/08 artifacts and test-specs - (2acbf10) - Jacob Alheid
- (**experiment**) round-08 crib results — compliance NULL both arms, design-blocks docket complete - (85b5a2e) - Jacob Alheid
- (**experiment**) round-08 crib probe — postgres tech-constraint spec+oracle, committed pre-panel - (210d433) - Jacob Alheid
- (**experiment**) round-07 granary results — clarity NULL, design-blocks wontfix - (032c3d5) - Jacob Alheid
- (**experiment**) round-07 granary probe — algorithm-clarity spec+oracle, committed pre-panel - (62b68da) - Jacob Alheid
- (**experiment**) round-06 results — design-blocks probe graded, convergence 2/2 - (e0ee39f) - Jacob Alheid
- (**experiment**) round-06 kiln probe — two-arm design-blocks spec+oracle, committed pre-panel - (82971e7) - Jacob Alheid
- (**experiment**) remove example cli spec set, decouple kept refs - (c2c94df) - Jacob Alheid
- (**experiment**) add reusable run-prompt for kicking off future runs - (76a6309) - Jacob Alheid
- (**experiment**) add reusable cold-prompt, de-stale GOAL.md refs - (518ad41) - Jacob Alheid
- (**experiment**) drop stale "Current status" snapshot from GOAL.md - (240c0a5) - Jacob Alheid
- (**experiment**) round-05 scale probe — refute sequencing/override, resolve ref-target, HALT - (38ace1a) - Jacob Alheid
- (**experiment**) round-05 author scale probe spec and oracle - (e21235f) - Jacob Alheid
- (**experiment**) round-04 resolve CONFORMS cluster + new residual-reachability - (20319ca) - Jacob Alheid
- (**experiment**) round-04 author CONFORMS-cluster probe (axle) + oracle - (ea15399) - Jacob Alheid
- (**experiment**) round-03 close — refute structured-obligation cluster, resolve 2 new defects - (0524f1f) - Jacob Alheid
- (**experiment**) round-03 author vault probe spec and oracle - (9a0ea69) - Jacob Alheid
- (**experiment**) round-02 resolve composition cluster (dataflow + cross-cutting) - (9075400) - Jacob Alheid
- (**experiment**) round-02 add apiary pipeline spec set and oracle - (8643612) - Jacob Alheid
- (**experiment**) round-01 fix default-error-policy + input-segmentation - (aa61061) - Jacob Alheid
- (**experiment**) round-01 add tab + CRLF oracle batches - (68212d1) - Jacob Alheid
- (**experiment**) round-01 panel launched, awaiting grading - (4148def) - Jacob Alheid
- (**experiment**) round-01 advance status to panel-run phase - (6bc3c29) - Jacob Alheid
- (**experiment**) round-01 add berth probe spec and oracle - (2219688) - Jacob Alheid
- (**experiment**) add round-01 harness smoke spec, oracle, and cold prompt - (de0cd62) - Jacob Alheid
- (**experiment**) plan round-01 targeting structured-obligation cluster - (122b299) - Jacob Alheid
- (**experiment**) add GOAL.md north star and experiment scaffolding - (1f05aed) - Jacob Alheid
- add root.yass.yaml for this repository - (b678b2f) - Jacob Alheid

- - -

## v0.0.4 - 2026-06-07
#### Bug Fixes
- (**spec**) correct broken CONFORMS refs and add follow-up notes - (868112e) - Jacob Alheid
#### Miscellaneous Chores
- add script/.gitignore - (4a26d78) - Jacob Alheid

- - -

## v0.0.3 - 2026-06-06
#### Bug Fixes
- (**cli**) pin list truncation, sorting, normalization, parse-failure exit - (fd79f46) - Jacob Alheid
- (**cli**) pin query multi-match dispatch, CONFORMS inlining, output emitter - (64a4e6d) - Jacob Alheid
- (**cli**) pin validate ordering, counting, exhaustiveness, edge cases - (dcbadb0) - Jacob Alheid
- (**cli**) tighten FindProjectRoot precedence, DiscoverSpecFiles; add ExpandGlob - (5386bfe) - Jacob Alheid
- (**cli**) pin ExitCode classification, ErrorLine format, Dispatch invariants - (0b20894) - Jacob Alheid
- (**cli**) add machine-stable error-code table - (0ab05b0) - Jacob Alheid
- (**meta**) pin RefTarget grammar, name composition, YAML dialect - (db6fae3) - Jacob Alheid
- (**schema**) broaden refTarget pattern to support project-root paths - (f0a18e4) - Jacob Alheid
#### Miscellaneous Chores
- (**gitignore**) ignore scheduled_tasks.lock - (8d62d02) - Jacob Alheid

- - -

## v0.0.2 - 2026-06-05
#### Bug Fixes
- resolve drift across context docs against spec sources - (fd2d4dd) - Jacob Alheid
- drop RFC 2119 synonyms from normativity vocabulary - (e7bb435) - Jacob Alheid
#### Miscellaneous Chores
- (**gitignore**) ignored worktrees - (1af03fe) - Jacob Alheid

- - -

Changelog generated by [cocogitto](https://github.com/cocogitto/cocogitto).