# Phase 1: Repository Audit

**Status:** Review complete; implementation work is tracked for Phase 2 and Phase 3.  
**Review date:** 2026-12-03  
**Repository baseline:** `master` at the time of review.

## 1. Review scope

The audit covered the repository structure and the following source-of-truth documents:

- Root README and contribution workflow.
- Six-season, 36-chapter curriculum, including stated learning goals, prerequisites, diagrams, exercises, and references.
- KenaKata product canon: product description, characters, timeline, network inventory, target architecture, and threat model.
- Chapter template and writing, diagram, lab-safety, and source policies.
- Glossary, misconceptions list, and reference index.
- The only existing chapter draft: Season 1, Chapter 1, *From Browser to Server: The Journey of a Request*.

The 35 chapters marked `planned` are curriculum entries, not existing chapter drafts. Their planned paths are therefore treated as future destinations, not as missing files or broken links.

## 2. Overall assessment

The repository has a coherent teaching identity and a stronger-than-usual set of editorial guardrails. Its central learning model is sound: follow a request, distinguish what each successful step proves, identify the trust boundary, and reason about failure and trade-offs.

The KenaKata timeline is especially useful. It prevents later infrastructure (guest Wi-Fi, segmentation, load balancing, multiple application servers, and cloud subnets) from appearing in earlier chapters before the story introduces it.

The current Chapter 1 draft is substantial and generally careful. It distinguishes DNS, routing, link-layer delivery, TCP, TLS, and HTTP; avoids treating a running process or HTTP 200 as proof that the whole system is healthy or secure; and includes a bounded optional exercise.

**No confirmed critical protocol-level error was identified in the material reviewed.** This is an editorial and architecture audit, not a claim that every sentence and every cited standard in all future chapters has been independently verified. Each chapter must still receive claim-level source verification before publication.

## 3. Findings and follow-up

### F1. The DNS participant in the Chapter 1 sequence diagram is too compressed

The sequence diagram uses one participant labelled “DNS cache or resolver”. These are related but distinct roles and may exist at different points (for example, browser/OS cache, stub resolver, and recursive resolver). The prose explains caching and resolver behaviour more carefully than the diagram.

**Follow-up:** In Phase 2, revise the diagram to show a cache hit and cache miss without implying that every client contacts an authoritative server or that the cache and recursive resolver are the same component.

### F2. The target architecture diagram hides some trust boundaries

The target architecture correctly warns that a missing arrow does not prove isolation. However, the diagram does not visibly distinguish guest, office, application, and data zones or show where policy enforcement belongs. A reader could remember the topology while missing the segmentation controls that make the intended paths enforceable.

**Follow-up:** In Phase 2, either add explicit zone/boundary labels and controlled paths, or make the diagram's abstraction and omitted enforcement points even more prominent. Do not imply that a diagram alone proves isolation.

### F3. The first chapter is a useful foundation, but its practical exercise is intentionally narrow

The optional `dig` and `curl` exercise is safe and appropriate for observing a public example domain. It does not yet give the reader a repeatable local environment in which to observe packet, route, or connection behaviour. This is not a defect in Chapter 1; it is a deliberate scope limit.

**Follow-up:** In Phase 3, add practical experiments only where they directly reinforce a chapter objective. Prefer local/owned environments and observation over configuration changes. Do not turn this series into a copy-paste firewall or cloud-console manual.

### F4. The curriculum is broad; dependency and terminology consistency need a chapter-by-chapter pass

The 36 entries form a sensible progression from request journey to addressing, TLS, segmentation, production networking, and operations. Since most chapters are still planned, the audit cannot validate how the concepts will actually be taught or whether every prerequisite is sufficient in the finished text.

**Follow-up:** In Phase 2, review prerequisites, first-use explanations, scope boundaries, and repeated concepts as each chapter is drafted. Keep the curriculum, season indexes, glossary, and product canon synchronized.

### F5. Source policy is good; claim-level verification remains a publishing requirement

The repository correctly prioritizes RFCs, standards bodies, vendor documentation for implementation-specific behaviour, and primary security guidance. The Chapter 1 draft includes a substantial reference list. A reference appearing in a list does not, by itself, prove every nearby claim.

**Follow-up:** In Phase 2, verify each important technical claim against the relevant section of its primary source. Record uncertainty instead of presenting an unverified detail as fact. Keep protocol requirements distinct from implementation behaviour.

## 4. Strengths to preserve

- Bangla-first explanations with precise English technical terms where useful.
- Narrative-led teaching through Rafi, Arif, and Nira, without making the characters substitute for technical reasoning.
- A clear separation between the initial system and the final target architecture.
- Explicit statements about what a protocol, command, status code, or security control does **not** prove.
- Mermaid diagrams with semantic review, not just syntax/rendering checks.
- Optional, permission-bounded labs with expected observations, limitations, and cleanup guidance.
- A clear boundary between Network Stack and Trust Stack: network reachability is not authentication or authorization.

## 5. Phase 2 request: content and learning experience

Complete these tasks in this same pull request, as follow-up commits:

- [ ] Rework Chapter 1's DNS sequence diagram to distinguish cache and resolver roles and show cache-hit/cache-miss behaviour accurately.
- [ ] Review every Chapter 1 diagram against the prose and the underlying protocol behaviour; fix any misleading or incomplete arrows, labels, or failure paths.
- [ ] Review the target architecture diagram and make trust zones, intended paths, and omitted enforcement points clear without suggesting that topology alone guarantees isolation.
- [ ] Improve Chapter 1 readability where a technical term, acronym, or command concept appears before it is explained. Preserve its narrative voice and technical depth.
- [ ] Draft and review the remaining chapters in dependency order, beginning with Chapters 2–6. For each chapter, verify learning goals, prerequisites, first-use terminology, examples, failure cases, trade-offs, and self-check answers.
- [ ] Validate all technical claims against primary sources. Check RFC status/obsolescence and use current vendor documentation only for vendor-specific behaviour.
- [ ] Keep curriculum entries, season indexes, chapter status, glossary, misconceptions, references, and KenaKata canon synchronized as content changes.
- [ ] Avoid duplicating Trust Stack's authentication/authorization lessons or changing Network Stack into a vendor-specific configuration guide.

## 6. Phase 3 request: practice, references, and consistency

Complete these tasks in this same pull request after the relevant Phase 2 chapters are ready:

- [ ] Add small, optional hands-on exercises where they improve understanding (for example, `curl`, `dig`, `ip`, `ss`, `traceroute`, `openssl`, or `tcpdump`), rather than adding labs for their own sake.
- [ ] For every exercise, state the learning objective, prerequisites, command/flag meanings, expected observations, common variations, what the result cannot prove, and cleanup/rollback steps where applicable.
- [ ] Keep all experiments within a user's own machine, lab, or explicitly authorized environment. No unsolicited third-party scanning, interception, disruptive traffic, or risky network changes.
- [ ] Prefer reproducible local exercises and conceptual simulations; do not require paid cloud accounts or real production infrastructure unless a chapter explicitly justifies it.
- [ ] Check every relative link, anchor, chapter status, cross-reference, and reference URL.
- [ ] Review all Mermaid diagrams for semantic correctness, consistent terminology, readable labels, and agreement with the surrounding explanation.
- [ ] Ensure glossary entries are concise pointers, not duplicate chapters; update the misconceptions list when a misconception is actually addressed.
- [ ] Run a final consistency review across README, curriculum, season pages, chapter pages, product canon, and contribution guidelines.

## 7. Completion criteria

This pull request should remain open until Phase 2 and Phase 3 follow-up work is complete. Before requesting final review:

1. All checklist items above are either completed or explicitly marked as deferred with a reason.
2. No known technical contradiction remains between prose, diagrams, curriculum, and KenaKata canon.
3. All new technical claims have traceable primary references.
4. All practical exercises follow the lab-safety policy and explain their limitations.
5. Navigation and cross-references point to the intended files and anchors.
6. Chapter status labels accurately reflect the actual state of the content.

---

**Audit conclusion:** The repository's foundation is sound. The next step is not a wholesale redesign; it is a disciplined chapter-by-chapter content pass, followed by safe practical exercises and a final consistency sweep.
