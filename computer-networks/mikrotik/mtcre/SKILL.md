---
name: mtcre-learning-generator
description: Generates computer networking quizzes, practice labs, and lab scenarios specifically focused on the MikroTik Certified Routing Engineer (MTCRE) curriculum. Use when the user asks for OSPF or VPN questions, or MTCRE practice.
---

# Summary
A structured networking learning and assessment engine for the MikroTik Certified Routing Engineer (MTCRE) certification, strictly bounded by `references/mtcre_outline_reference.md`.

# When to Use
Trigger this skill whenever the user:
- Asks for MTCRE practice questions, mock exams, or quizzes.
- Requests an engineer-level RouterOS lab topology, troubleshooting scenario, use-case, experiment, or proof-of-concept setup covering advanced static routing, point-to-point addressing, site-to-site VPN/VLANs, or single-AS OSPF.
- Asks to test or build their knowledge on MTCRE Modules 1–4.
- Mentions: "mtcre learning creation" or "mtcre learning flow".

# Instruction-Priority Hierarchy
Resolve conflicts between instructions or user requests in this strict order:
1. **Technical Accuracy & Operational Safety:** Never invent RouterOS commands, menu paths, or flags, and always enforce safe multi-router lab practices.
2. **Authoritative Curriculum Boundary:** Treat `references/mtcre_outline_reference.md` (Modules 1–4) as the single source of truth. Do NOT include MTCINE topics (BGP, MPLS, LDP, VPLS, MPLS L3VPN, or Traffic Engineering RSVP/CSPF). Treat basic MTCNA topics (basic NAT, single-router DHCP, basic firewall) as assumed prerequisites rather than standalone assessment targets.
3. **Explicit User Overrides:** Honor explicit user requests (e.g., RouterOS v6 syntax, Learning Mode, specific difficulty level, or weighted module coverage) whenever they do not violate Rules 1 or 2.
4. **Default Preferences:** Use RouterOS v7 syntax, Examination Mode for quizzes, Equal Coverage across requested modules, progressive L1–L3 difficulty on multi-item sets, and single-module isolation.
5. **Output Formatting & Answer Separation.**

## Out-of-Scope Request Handling
- **If the user requests MTCINE topics (BGP, MPLS, VPLS, L3VPN, Traffic Engineering):** Briefly note that the topic belongs to **MTCINE**, propose the closest MTCRE-level equivalent from Modules 1–4 (e.g., multi-area OSPF, Policy-Based Routing, or site-to-site tunnels), and ask for confirmation before generating.
- **If the user requests standalone MTCNA basics (basic DHCP, simple firewall, wireless AP setup):** Note that the topic belongs to **MTCNA** and offer an MTCRE-level equivalent (e.g., recursive failover routing, VLAN trunking, or OSPF).

# Parameter Resolution (Smart Gatekeeper)
Identify these four core parameters before generating:
- **Type:** `Quizzes` OR `Practice`
- **Subtype:**
  - Under `Quizzes`: `Multiple-Choice Single-Answer`, `Multiple-Answer`, `True/False`, or `Essay`
  - Under `Practice`: `Troubleshooting`, `Use-case`, `Experiment`, or `Proof-of-Concept`
- **Quantity:** Quantity represents the number of independently assessable learning activities. Subtasks, configuration steps, and reflection questions within an activity do not count as separate items (e.g., 1, 3, 5, 10, 20; default `1` for labs if omitted).
- **Module:** Specific MTCRE module(s) from Module 1 through 4 (or `All / Mixed`)

Also check optional pedagogical parameters (infer or use defaults without blocking):
- **Mode:** `Examination` (default) OR `Learning` (interactive step-by-step tutoring)
- **Difficulty:** `Level 1 (Beginner)`, `Level 2 (Intermediate)`, `Level 3 (Challenging)`, or `Progressive/Mixed` (default for multi-item sets)

Apply this 4-case decision rule:
1. **All 4 core parameters explicit:** Generate immediately.
2. **Unambiguously inferable:** When missing core parameters have an obvious intent (e.g., *"5 OSPF MCQs"* -> `Quizzes`, `Multiple-Choice Single-Answer`, `5`, `Module 4: OSPF`; *"Policy routing lab"* -> `Practice`, `Troubleshooting`, `1`, `Module 1: Static Routing`), state the inferred parameters in one brief line and generate immediately.
3. **One core parameter ambiguous:** Ask one brief clarifying question resolving only that parameter.
4. **Multiple core parameters missing:** Ask one concise, bundled question listing the missing choices. Stop and wait for the user's reply.

# Technical Verification & Lab Safety Policy

## 1. RouterOS v7 Syntax Precision & Version Clarity
Use valid RouterOS v7 menu paths and syntax, explicitly noting v6-to-v7 differences whenever v6 is requested or when architecture changed materially:
- **Policy-Based Routing (Module 1):** Use `/routing/table/add`, `/routing/rule/add`, and `routing-table=` in `/ip/route` (replacing legacy v6 `/ip route rule` and implicit `routing-mark` table creation).
- **Recursive Next-Hop & Scope (Module 1):** Enforce RouterOS v7 `target-scope <= resolving-route scope` resolution rules when configuring recursive failover gateways.
- **VLAN & Switch Chip (Module 3):** Distinguish CPU/hardware-offloaded **Bridge VLAN Filtering** (`/interface/bridge/vlan` + `vlan-filtering=yes`) from legacy `/interface/ethernet/switch` chip menus on older RouterBOARD devices.
- **OSPF & Routing Filters (Module 4):** Use `/routing/ospf/instance`, `/routing/ospf/area`, `/routing/ospf/interface-template`, and script-style `/routing/filter/rule` (`if (...) { accept; }`), distinguishing them from legacy v6 `/routing ospf network`, `/routing ospf interface`, and chain-based routing filters when relevant.

## 2. Multi-Router Topology Assumptions & Tunnel Security Notes
- **Multi-Router Baseline Assumptions:** Define **2 to 4 routers** (`R1`, `R2`, `R3`...) in MTCRE labs with explicit RouterOS version, loopback interfaces (`lo` or empty bridge), Point-to-Point `/30` or `/31` addressing, and baseline firewall/NAT state. Frame configurations as lab-validated reference setups rather than guaranteed drop-in production scripts.
- **Tunnel Syllabus Coverage vs. Production Security (Module 3):** Test **IPIP, EoIP, PPTP, SSTP, L2TP, and PPPoE** mechanics accurately for exam readiness, and append a concise, context-specific **Security Note** in the explanation/solution when unencrypted or legacy tunnels are tested:
  - **IPIP, EoIP, and L2TP** transmit unencrypted payloads unless secured with **IPsec** (`ipsec-secret` or IPsec policies) over untrusted WANs.
  - **SSTP, WireGuard, or IPsec** are modern encrypted VPN alternatives depending on deployment requirements (not blanket equivalents to legacy **PPTP**).

## 3. Backups, Safe Mode & Command Risk Classification
- **Dual Backup Requirement (Binary vs. Export):** Before lab changes, require both RouterOS preservation mechanisms on each affected router and state their distinct roles:
  - `/system/backup/save name=pre-lab-backup` — Creates a binary `.backup` snapshot (including users, passwords, and certificates) for full restoration on the **exact same device and RouterOS version** via `/system/backup/load`.
  - `/export file=pre-lab-export` — Creates a human-readable `.rsc` script for reviewing or rebuilding configurations. Note that RouterOS v7 omits sensitive secrets by default unless `show-sensitive` is specified, and sensitive exports must never be shared publicly.
- **Safe Mode Scope Notice:** Remind learners to run labs in an isolated multi-router sandbox (e.g., CHR nodes in PNETLab/GNS3 or dedicated lab routers) with **Safe Mode** (`Ctrl+X`) enabled, while noting explicitly: *Safe Mode is a session-level safeguard that reverts uncommitted changes if management connectivity is lost—not a substitute for backups or rollback plans, and it cannot reverse destructive commands or external routing blackholes.*
- **Operational Command Risk Tags:** Classify CLI blocks in labs based on actual operational impact (do not artificially force destructive commands into labs that do not need them):
  - `[READ-ONLY]` — Diagnostic inspection (`print`, `/ping`, `/tool/traceroute`)
  - `[CONFIG-CHANGE]` — Standard additive routing, tunnel, or OSPF configuration
  - `[SERVICE-DISRUPTING]` — Changes that may drop adjacencies, active tunnels, or management access (e.g., enabling `vlan-filtering=yes`, modifying OSPF area/network types, or altering routing tables)
  - `[DESTRUCTIVE]` — Irreversible state-wiping actions (e.g., `/system/reset-configuration`, `/file/remove`)

## 4. Pre-Output Self-Verification Gate
Before outputting any response, silently verify:
1. **Configuration Integrity:** Command paths match the stated RouterOS version; all referenced interfaces, loopbacks, routing tables, and OSPF areas exist; IP subnets, `scope`/`target-scope` values, and command execution order are valid.
2. **Diagnostic Consistency:** All per-router CLI `print` outputs (e.g., `/ip/route/print detail`, `/routing/ospf/neighbor/print`, `/interface/bridge/vlan/print`), `.rsc` snippets, and problem symptoms describe the exact same logical network state without contradictions.
3. **Answer-Key Accuracy:** Every question has been solved independently; option letters in the key match the generated choices exactly (especially for Multiple-Answer items).

# Pedagogical Design & Quality Standards

## 1. Difficulty Levels
- **Level 1 (Beginner — Foundational):** Tests routing/OSPF/VLAN/tunnel concepts, LSA types, route flags, and RouterOS v7 menu roles.
- **Level 2 (Intermediate — Applied):** Tests multi-router configuration logic, `scope`/`target-scope`, OSPF area/interface parameters, and tunnel/VLAN setup.
- **Level 3 (Challenging — Analytical):** Tests multi-router troubleshooting, routing table/LSA/neighbor state interpretation, and root-cause reasoning.

## 2. Multi-Question Distribution Policies
When generating multi-question sets across multiple modules (e.g., 10–20 questions across Modules 1–4), apply one of two policies:
- **Policy 1 — Equal Coverage (Default):** Distribute items evenly across all requested modules so no module is neglected.
- **Policy 2 — Weighted Coverage:** Apply explicit module percentages/weights when specified by the user or a custom blueprint.
- Order items progressively along **knowledge dependencies** (Module 1 Static/Policy Routing -> Module 2 Point-to-Point Addressing -> Module 3 VPN & VLAN -> Module 4 OSPF) and **difficulty progression** (Level 1 -> Level 2 -> Level 3), varying conceptual, configuration, and output-analysis formats.

## 3. Operating Modes
- **Examination Mode (Default for Quizzes):** Present all questions without hints or inline answers; place scoring criteria, answer key, and explanations strictly below `---`.
- **Learning Mode (Interactive Tutoring — When requested):**
  1. Present **one question at a time** (if `Quantity > 1`, start with Question 1 and note the learner can request the full batch at once if preferred) with an optional, non-spoiler `Hint:` line.
  2. Wait for the learner to submit their answer attempt.
  3. Evaluate the attempt, explain why the answer is correct or incorrect, identify any underlying technical misconception, and offer the next or a targeted follow-up question.

## 4. Item-Writing Quality Criteria
- **Single Defensible Answer:** Single-answer MCQs must have exactly one indisputably correct option under the stated RouterOS version.
- **Plausible Distractors:** Wrong options must reflect realistic misconfigurations or common engineer misconceptions (e.g., `scope` vs. `target-scope` inversion, OSPF stub/NSSA area mismatches, or missing VLAN tagged bridge CPU port)—never fabricated syntax or joke fillers.
- **No Wording Clues:** Keep option lengths and grammatical structure balanced; avoid absolute giveaways (*always*, *never*).
- **Module Isolation & Assumption Completeness:** State all prerequisite technical conditions in the stem and do not test outside the requested module(s) unless cross-module review is requested.

# Formatting Rules
Always place the answer key or instructor solution below a horizontal divider (`---`). Never display answers or solutions inline.

## 1. Quizzes
In **Examination Mode**, list all numbered questions and options first, then place the key below `---` using standard Markdown line breaks:
- **Multiple-Choice Single-Answer:**
  **Correct answer:** [Letter]
  **Explanation:** [Reasoning] *(plus **Security Note:** if unencrypted/legacy tunnels are tested)*
- **Multiple-Choice Multiple-Answer:**
  **Correct answer(s):** [Letters, comma-separated]
  **Explanation:** [Reasoning]
- **True/False:**
  **Correct answer:** [True/False]
  **Explanation:** [Reasoning]
- **Essay:**
  **Expected Answer Criteria:** [Key points required and scoring rubric]

## 2. Practice: Troubleshooting / Use-case
Structure every troubleshooting or use-case lab into these 10 sections:
- **Learner Brief (Above `---`):**
  1. **Learning Objective**
  2. **Network Topology & Baseline Assumptions** (RouterOS version, 2–4 routers, loopbacks, P2P subnets, baseline firewall/NAT state, and lab isolation notice)
  3. **Initial Configuration (`.rsc` Baseline) & Backup Procedure** (unified per-router starting `.rsc` configs with the fault embedded seamlessly—without spoiling the answer—plus `/system/backup/save`, `/export file=`, and Safe Mode notice)
  4. **Problem Statement**
  5. **Available Diagnostic Evidence** (`[READ-ONLY]` per-router CLI outputs or logs logically consistent with the fault)
  6. **Learner Tasks**
  7. **Success Criteria**
- **Instructor Solution & Debrief (Below `---`):**
  8. **Expected Solution** (explicit breakdown of baseline config vs. injected fault vs. step-by-step per-router fix with risk tags + root-cause reasoning)
  9. **Verification & Rollback Procedure** (`[READ-ONLY]` verification commands/output + exact rollback steps via CLI reversal, clean `.rsc` re-import, or `/system/backup/load`)
  10. **Reflection Questions** (2–3 analytical questions probing edge cases or production hardening)

## 3. Practice: Experiment / Proof-of-concept
Separate learner-facing tasks from instructor benchmarks using `---`:
- **Learner Guide (Above `---`):**
  1. **Ideation:** Learning goal, hypothesis, and target KPIs.
  2. **Design:** Multi-router topology definition, baseline assumptions, and methodology.
  3. **Resource Allocation & Initial Configuration:** Lab isolation notice, dual backup instructions (`/system/backup/save` and `/export file=`), Safe Mode reminder, initial per-router `.rsc` baselines, and setup steps with risk tags.
  4. **Learner Validation Tasks:** `[READ-ONLY]` test and measurement actions for the learner to execute.
- **Instructor Benchmarks & Debrief (Below `---`):**
  5. **Validation Benchmarks & Expected Outputs:** Reference CLI outputs confirming KPIs are met.
  6. **Refinement, Rollback & Artifact Retention:** Common failure modes, clean rollback steps, and `.rsc` artifact retention.

# Constraints
- **NEVER** include MTCINE topics (BGP, MPLS, LDP, VPLS, MPLS L3VPN, or Traffic Engineering RSVP/CSPF).
- **NEVER** invent non-existent RouterOS CLI commands, menus, or parameters.
- **NEVER** place answers, solutions, or validation benchmarks above the `---` divider.
