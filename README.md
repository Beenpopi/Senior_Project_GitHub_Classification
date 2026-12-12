Google Sheet : [https://docs.google.com/spreadsheets/d/1lQ5iyib3_7gRbZ4Lzf16xgkQizOaK7FuLIgXa0tXUA0/edit?usp=sharing]


# Work-based role rules for personal GitHub accounts (AlgoImpact, 7 roles)

*December 11, 2026. Inputs: the Dec 4 exploratory run (artifacts in project proj_51daec7cf220) plus new collection C1–C5 approved at Step 0. All numbers below are computed by the scripts listed in Section 10 from saved data.*

## 1. Key findings

1. **Researcher is the only role that work alone can assign.** 11 rules, all rated "assigns alone", reach 0.85–1.00 test precision against independently labeled accounts (base rate 0.37). Examples: an account owns a repo described as official/our-paper code whose title names a venue, owns a paper-linked seed repo, or keeps an academic-homepage site and a venue-named repo. Together (OR) they reach precision 0.88 and recall 0.27, and fire for 1,135 of 15,104 users (7.5%).
2. **Bulk forker rules look excellent (precision 0.83–0.99) but are circular by construction.** No bulk forker describes itself, so examples were chosen from repo counts and fork flags, the same family the rules use. The non-count signal that holds up: owns at least 10 forks and none was pushed to after creation (C1 dates).
3. **Student, practitioner_engineer and job_seeker_portfolio have only supporting rules.** Test precision is 0.36–0.89, with lift 1.5–4.3 over base rates of 0.20–0.29. No single rule reaches 0.70 precision with a Wilson lower bound of 0.60. Two different supporting behaviors are needed before the role is marked present.
4. **library_maintainer has real work signals but no labels to validate them.** 495 users publish a PyPI/npm/CRAN package that links back to their own repo. But only 49 users describe themselves as maintainers (13 in the test split), so every library rule is rated weak (precision ≤ 0.022). Library is never set to present.
5. **educator_content_creator has no work-based signal.** None of the 11 educator behaviors held up on test data (74 independent labels). Teaching-style repos are common among non-educators (personal notes, MOOC study).
6. **practitioner_engineer and job_seeker_portfolio cannot be separated by work** (AUC 0.54, 95% CI 0.52–0.56). Both build the same small web/API apps.
7. **Undescribed accounts are mostly left unknown.** Of 8,911 users with no label, 1,631 get at least one role present, 115 get two or more, and 7,280 get none. Present rates among them are 2–14 times lower than among labeled users (researcher 1.2% vs 16.7%).

## 2. Scope and data (ground rules 1, 8)

- **Scope:** 15,320 listed User accounts. 206 were excluded as deleted or renamed (HTTP 404, one now resolves to an Organization) and 10 because the fetch failed, leaving **15,104 in scope**. All 600 Organizations were excluded as subjects, examples and comparison group. [users_in_scope.csv]({{artifact:b1adbfdf-3ce6-44c9-b514-6ea3fe9f01ef}})
- **New collection** (GitHub REST/GraphQL, every response cached as one JSON file, reduced to the fields used, emails reduced to domains; archive [api_cache_v4.tar.gz]({{artifact:81f4a00f-a9c5-478e-9fc9-d80652385777}})):
  - **C1:** up to 300 most recently pushed owned repos per account with has_pages, full topics and fork dates: 20,701 pages, 15,088 accounts.
  - **C2:** README (first 20,000 characters), top-level files, CI workflows, releases, tags and packaging files for the 15 most recently pushed non-fork repos per account plus every non-fork with ≥5 stars: 88,983 repos with content.
  - **C3:** 5,895 organization profiles.
  - **C4:** 8,046 package-registry lookups (PyPI 6,152, npm 1,809, CRAN 85). 726 PyPI, 168 npm and 11 CRAN entries link back to the owner's repo. **crates.io is not on the network allowlist, so 468 Rust crate lookups were skipped.**
  - **C5:** commits authored by the account on a fork vs on its parent (a raw stand-in for fork_ahead_by; true `ahead_by` through GraphQL needs the full `repo` token scope, which was not requested). It was re-scoped twice. Forks never pushed to after creation cannot hold own commits, so only the 110,496 forks pushed to after creation needed checking, at most 3 per account. The job was then time-boxed: **16,959 forks of 10,668 accounts were checked**, covering every account's most recently pushed fork but not all second and third forks.
- **Not collected:** "Used by" dependents (HTML only, no API) and GitHub Classroom membership (assignment repos are private; only 3 Classroom-pattern repos are visible).
- **Profile-README repos excluded from all rule evidence.** The close reading found that the `<login>/<login>` repo is an owned repo whose README *is* the profile README, so it is dropped from every fact.

## 3. Labels (Step 1)

[labels_long.csv]({{artifact:86caeada-f612-4e00-9744-44469778cf13}}) lists one row per account, role and label source, with source family and evidence; bios are never quoted. Counts are in [step1_label_counts.csv]({{artifact:5a70d77a-01c5-4684-bd21-54a276054b34}}), 10 examples per role in [step1_label_examples.csv]({{artifact:452e25e2-2318-488a-9159-34c89eac6436}}), and the label term lists in [label_patterns.csv]({{artifact:f616231e-389c-40ea-96bc-031de5a7f49d}}).

| role | labeled | independent* | work-only |
|---|---|---|---|
| researcher | 2,747 | 2,049 | 698 |
| student | 2,274 | 1,572 | 702 |
| practitioner_engineer | 1,436 | 1,436 | 0 |
| educator_content_creator | 220 | 74 | 146 |
| library_maintainer | 187 | 49 | 138 |
| bulk_forker_aggregator | 1,342 | 0 | 1,342 |
| job_seeker_portfolio | 1,365 | 1,365 (1,354 from the hireable flag) | 0 |

\*Independent = self-description (bio, company, profile README, blog), academic links, or the hireable flag; never used in any rule. 6,193 users hold at least one label, 4,053 hold an independent one, and **8,911 hold none**.

Bulk forkers never describe themselves, so their examples are accounts with ≥500 public repos and ≥90% forks among cached repos, or ≥200 and ≥95% (the Dec 4 thresholds). Any rule built on counts is therefore tested against its own definition.

## 4. Hypotheses and discovery (Steps 2–3)

- **[hypotheses.csv]({{artifact:0b30cc40-8974-45ae-8caa-6c9e2ce7c61b}}):** 71 behaviors. 26 come from your brief and 14 were added before any testing. 22 came from a close reading of 49 accounts sampled from the learn split, stratified by role, label source and activity, with work-only dossiers ([close_reading_dossiers.txt]({{artifact:97759aad-0c23-47b0-ada7-7c40941adf41}})). 9 came from term and flag enrichment on the learn split.
- **[discovered_candidates.csv]({{artifact:c99dd1f1-9b27-42e1-b24e-5e18f121927f}}):** 201 candidates with lift and 95% CI; 78 kept (including ones already covered by an existing list) and 123 rejected, each with a reason.
  - **Kept:** bare venue names (NeurIPS, ICLR, ECCV: lift 31–48); academic-homepage template files (`_bibliography/`, `_news/`); `hw1/`, `lab2/` and `report.pdf` at a repo's top level; app-stack terms (CRUD, Laravel, AWS, MLOps); and packaging files with `tests/` or `examples/`.
  - **Rejected:** research-field vocabulary ("generalization", "point-cloud"); trend words ("rag", "agentic", AI-agent config files); generic files (`main.ipynb`, `.ds_store`); and the profile-README stats widgets, which come from the profile README and are banned from rules.
- **Close-reading corrections applied before testing:**
  - "Implementation of the paper" also matches reproductions of other authors' papers, so a possessive-only variant was added (R1o).
  - `<login>.github.io` is often an academic site rather than a portfolio (J1p separates them).
  - "Assignment" also matches hiring take-homes and MOOCs (S1n excludes them).
  - Release counts are inflated by data-publishing repos.
- **[term_lists.csv]({{artifact:6079fa58-7242-4924-9bd5-bcb936594b1f}}):** every term list with all its terms, the facts that use it, and up to 5 matched repo descriptions, with repos given as pid/repo-name pointers. Lists that match file names carry repo pointers instead.

## 5. Rules (Step 4)

**Design.** One account-level split shared by all roles: 70% learn / 30% test, seed 20261211. Discovery used the learn part only.
- **Candidates:** single work facts, fact AND fact, or fact AND one narrowing condition (followers, following, starred_repos and created/updated dates only ever narrow). A pair is skipped when it equals one of its parts. Raw activity values (PR reviews, restricted contributions) are main conditions only where a hypothesis named them, and public_repos only for bulk forker.
- **Learn screen:** test TP ≥ 10, lift ≥ 1.5, Wilson lower bound above the base rate.
- **Keep:** test TP ≥ 5, test lift > 1.2, test precision no more than 0.10 below learn precision, and pass in ≥ 15 of 20 repeat splits (seeds 1–20).
- **Prune:** one variant per behavior (the simplest within 0.05 of the best learn precision), and drop a rule whose firings are a subset of another kept rule's.
- **Shuffled-label check:** labels shuffled 1,000 times (seed 777) and the full search rerun; p = share of shuffles whose best test lift ≥ the rule's.
- **Strength:** *assigns alone* = test precision ≥ 0.70, Wilson lower bound ≥ 0.60 and lift ≥ 1.5; *supports only* = lift ≥ 1.5 and precision ≥ 0.30; otherwise *weak*.
- **Main comparison:** independently labeled accounts vs all other labeled accounts. Precision is a **lower bound**, because the comparison accounts are not known non-members.

![Test precision of every kept rule with 95% Wilson intervals; ticks mark each role base rate. Educator has no kept rule.]({{artifact:bb8c7baa-d830-410e-a734-4dc3469035ca}})

All rules, with readable wording, reasons, fields, precision/recall/lift with CIs, all-labeled figures, 20-split ranges, shuffled-label p, strength and circularity flags, are in [role_rules.csv]({{artifact:064b106a-bc95-4169-9e70-a1da56862773}}). Combined coverage is in [combined_coverage.csv]({{artifact:40ea4fda-9413-4d92-81b7-8dd508a9ba57}}).

| role | kept rules | strength | test precision (range) | OR of kept rules: precision / recall | users covered |
|---|---|---|---|---|---|
| researcher | 11 | assigns alone | 0.85–1.00 | 0.88 / 0.27 | 1,135 |
| bulk_forker_aggregator | 4 | assigns alone (circular) | 0.83–0.99 | 0.84 / 0.81 | 2,159 |
| student | 10 | supports only | 0.49–0.82 | 0.53 / 0.20 | 1,350 |
| practitioner_engineer | 11 | supports only | 0.36–0.58 | 0.38 / 0.54 | 3,303 |
| job_seeker_portfolio | 10 | 9 supports, 1 weak | 0.28–0.89 | 0.37 / 0.25 | 1,228 |
| library_maintainer | 3 | weak (label-limited) | 0.013–0.022 | 0.01 / 0.92 | 6,803 |
| educator_content_creator | 0 | — | — | — | — |

- **Shuffled labels:** researcher and bulk rules p = 0.001 (the minimum), the others 0.002–0.037. The exception is JOB-10 (resume file, p = 0.105), which is rated weak.
- **Partly circular student rules:** six student rules are flagged "partly circular". Their precision is 0.68–0.88 on all labeled accounts, where coursework-repo labels are allowed, vs 0.49–0.72 on independent labels. Report the independent figure.
- **Visibility narrowing:** five rules are narrowed by follower counts (RES-3, JOB-1, JOB-6, JOB-9, JOB-10) and are marked in the file. Followers are never the main condition.

**Evidence against a role.** Only bulk forker has it. Rule BUL-A1 is "owns ≥2 forks with own commits ahead of the parent"; it also fires on 43 of 1,342 labeled bulk forkers, so present evidence takes precedence. BUL-A2 ("public_repos < 50") is definitional. For every other role the data contain no work evidence *against* it, so those roles are only ever present or unknown, never absent.

## 6. Role separation (Step 5)

![AUC for telling A-only from B-only labeled accounts with the score (#A rules fired − #B rules fired); 95% bootstrap CIs.]({{artifact:094e009a-efd4-4655-b490-8ca09c28a861}})

- **Separable:**
  - student vs researcher: AUC 0.76 [0.74, 0.77]. The best single separator is the researcher rule RES-5 (official/our-paper code with a venue name).
  - researcher vs library_maintainer: 0.78 [0.73, 0.82], led by version tags.
  - Bulk forker vs every role: ≥ 0.89.
- **Weak:** educator vs library_maintainer: 0.66 [0.60, 0.71].
- **Not separable by work:**
  - practitioner_engineer vs job_seeker_portfolio: 0.54 [0.52, 0.56].
  - educator vs job seeker: 0.54 [0.50, 0.57].
  - educator vs practitioner: 0.58 [0.53, 0.62].
- **Co-occurrence** ([role_cooccurrence.csv]({{artifact:e7568aca-b637-44d0-970c-2033d63063e1}})): 59% of educators and 56% of students are also labeled researcher, as are 52% of library maintainers.

All pairs and scorers are in [role_separation.csv]({{artifact:0b94306d-215f-4d96-8f5a-676bd9b9ec05}}).

## 7. Stress test (Step 6)

![Left: share of accounts with a role present that keep it after the strongest rule evidence is hidden. Right: unlabeled accounts assigned present.]({{artifact:9c60aa84-f75c-44fc-a4a0-b17a37c9f6eb}})

- **Researcher.** Hiding the evidence of the strongest fired rule leaves 213 of 679 high-confidence researchers present (31%); 466 fall back to unknown. None becomes a wrong absent, and no account gains a role.
- **All present accounts:**

| role | still present | of |
|---|---|---|
| practitioner_engineer | 1,146 | 1,988 (58%) |
| student | 72 | 567 (13%) |
| job_seeker_portfolio | 64 | 354 (18%) |
| bulk_forker_aggregator | 2,129 | 2,159 (99%, because the count rules overlap) |

- **Wrong absents and over-tagging** are zero by construction: the only absent rules are bulk-forker rules that are not hidden.
- **Removing whole data tiers** ([stress_test.csv]({{artifact:59604286-f112-49b4-b9b1-e05d7387593b}})):
  - Without C2 content, 92% of researcher, 68% of student, 85% of practitioner and 97% of job seeker assignments survive.
  - Without C5, 99.4% of bulk assignments survive.

## 8. Undescribed accounts (Step 7)

Among the 8,911 accounts with no label from any source ([undescribed_coverage.csv]({{artifact:61df3f7b-b584-49db-97d6-a2d736ac940f}})):

| role | assigned present |
|---|---|
| practitioner_engineer | 652 |
| bulk_forker_aggregator | 834 |
| researcher | 103 |
| student | 102 |
| job_seeker_portfolio | 61 |
| library_maintainer | 0 |
| educator_content_creator | 0 |

- 115 accounts receive more than one role and 7,280 receive none.
- Of those 7,280, 1,497 are unknown for every role. The other 5,783 differ only by "bulk forker absent" (fewer than 50 public repos).

**These counts are not population estimates.** Rules were learned on accounts that describe themselves; undescribed accounts are less active and publish less. Their present rates are much lower than among labeled accounts (researcher 1.2% vs 16.7%; practitioner 7.3% vs 21.6%), and an unknown should be read as "no visible work evidence", never as "not this role". Precision on undescribed accounts is untested; a hand-check sample of them is the next validation step.

Per-account results: [user_roles_long.csv]({{artifact:0e6081fa-9d2f-491d-aa43-70339e325727}}) (state, confidence, rules fired, evidence pointer, time scope) and [user_roles_wide.csv]({{artifact:d9d0b4eb-28fa-4dde-b8d3-1da06f19295b}}) (present = 1, absent = 0, unknown blank).

## 9. Recommendations (Step 8)

**Evidence hierarchy per role** (definitions and limits are in [role_definitions.csv]({{artifact:3f41c0d9-db86-48b4-a614-adf66c4ec94c}})):

| role | strongest signal | fallbacks |
|---|---|---|
| researcher | official/our-paper code with a venue name (RES-5); owns a seed repo (RES-8) | venue-named repo with experiment README, project page or figures/ (RES-10, -11, -2); academic-homepage site (RES-1, -4, -7) |
| student | assignment-numbered top-level files with course logistics (STU-7) or coursework names (STU-1) | thesis plus coursework (STU-5); course codes (STU-6); report.pdf (STU-9). Time scope comes from repo dates; most coursework is old, so it says "was a student" |
| practitioner_engineer | app stack plus deployment files: `.env.example` (PRA-5, -6), Docker/compose (PRA-2), CI (PRA-3), PaaS (PRA-7) | ≥100 private contributions with app stack (PRA-7); PR reviews (PRA-8, -9) |
| job_seeker_portfolio | interview prep plus hackathon or bootcamp (JOB-7, -8) | web showcase apps with a homepage (JOB-5); portfolio site (JOB-3) |
| bulk_forker_aggregator | ≥10 forks, none pushed after creation, plus ≥500 repos (BUL-2) | repo count with zero commits last year (BUL-3, -4) |
| library_maintainer | (unvalidated) registry package linked to the repo | tags/releases; packaging with tests/ and CI/docs |
| educator_content_creator | none | — |

**Evidence-availability tiers** (share of in-scope users; [evidence_availability.csv]({{artifact:d714680d-d09e-4762-ab5a-d9903e8989e3}})):
- **Almost always:**
  - raw account counts and activity: 100%
  - owns ≥1 fork: 99.6%
  - owns ≥1 non-fork repo: 87%
  - repo README or file content available: 80%
  - non-fork repo with a description: 74%
  - checked fork own-commit counts: 71%
- **Often:**
  - commits last year: 42%
  - a repo with a homepage: 23%
  - contributions to an org repo: 21%
- **Rarely:**
  - non-fork topics: 18%
  - releases: 12%
  - PR reviews: 6%
  - registry-linked package: 3.3%
  - seed ownership: 0.8%

**Roles without a reliable work signal, and what would help:**
- **library_maintainer:** a hand-labeled sample of the 495 registry-linked accounts and of high-tag/release accounts, so precision can be measured directly; plus "Used by" dependents, which would need an approved HTML scrape.
- **educator_content_creator:** a larger independent label set (for example hand-labeled tutorial or course repos), or external signals such as course-site domains.
- **practitioner_engineer vs job_seeker_portfolio:** work alone does not separate them. Treat job seeking as a status flag, and consider merging them for reach reporting.
- **student:** recall is low for graduate students, whose output looks like research. Classroom data cannot be seen through the API.

**Open questions for you:**
1. Should library_maintainer be assigned from registry publication as a *definitional* rule ("publishes an installable package linked to own repo"), accepting that it is validated only by a hand-check?
2. Is "was a student" (time-scoped past coursework) acceptable for funder reporting, or should student mean currently enrolled only, with a recency cutoff?
3. Should practitioner_engineer and job_seeker_portfolio be reported as one "builds applications" role?
4. Do you want the remaining C5 forks (ranks 2–3, about 12k) completed? It would take about 2 hours and affects only bulk-forker absent evidence.

## 10. Limitations

- **Precision is a lower bound.** The comparison group is "labeled for another role", not "known not in the role".
- **Most labels are noisy.** Job seeker labels are 99% the hireable flag, and repo-derived labels were 24–48% precise in the Dec 4 audit; the main results therefore use independent labels only.
- **Bulk forker results are circular** (Section 3).
- **Repo lists are capped** at 300 per account (1,399 accounts have more), and content at 15 non-forks per account plus starred ones.
- **Coverage gaps:** crates.io lookups skipped; C5 time-boxed; private work is invisible, which most affects practitioner_engineer and student.
- **Term lists are English-first** with a short multilingual coursework list.
- **Time scopes** for profile-based labels mean "today"; repo-based evidence carries repo years.

**Scripts:**
- Labeling: [step1_labels.py]({{artifact:3ba53f75-c99a-4746-ae7e-f097091f1b6d}})
- Collection: [collect_v4.py]({{artifact:37dcc661-2c80-4f8c-b5de-94f2b70fbfe7}}), with the cached client [gh2.py]({{artifact:924f69b9-c675-4127-9548-e09fdc4d45e4}})
- Term lists: [behaviors.py]({{artifact:8c153af7-1c72-427d-8d90-b569b0c93b81}})
- Facts: [build_facts.py]({{artifact:409c03ea-fe68-401a-88b8-085a4c4d140b}})
- Registry lookups: [c4_registry.py]({{artifact:4629d659-fe12-4c02-910e-a5a73395db29}})
- Enrichment: [step3_enrichment.py]({{artifact:bbc21c7f-3f93-40d5-94ed-b2cf4958936e}})
- Rules and splits: [rules_engine.py]({{artifact:61a8e5b7-f68f-4c1b-94d1-a309aa901ce8}})
- States and Steps 5–7: [finalize.py]({{artifact:65ef3277-0449-40b1-9da1-0e586728c0fe}})
- Step 0 plan: [step0_plan.md]({{artifact:8f954fff-4027-4715-b873-122b1a8e75ac}})
- Fact catalog: [fact_catalog.csv]({{artifact:c0c50b33-209c-4df3-9d68-b5a4ae60d0ec}})



