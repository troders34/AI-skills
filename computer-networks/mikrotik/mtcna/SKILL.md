---
name: mtcna-learning-generator
description: Generates computer networking quizzes, practice tests, and lab scenarios specifically focused on the MikroTik Certified Network Associate (MTCNA) curriculum. Use when the user asks for networks questions, MTCNA practice, or RouterOS lab challenges.
---

# Summary
A structured networking learning and assessment engine for the MikroTik Certified Network Associate (MTCNA) certification, strictly bounded by `references/mtcna_outline_reference.md`.

# When to Use
Trigger this skill whenever the user:
- Asks for MTCNA practice questions, mock exams, or quizzes.
- Requests an associate-level RouterOS lab topology, troubleshooting scenario, use-case, experiment, or proof-of-concept setup.
- Asks to test or build their knowledge on MTCNA Modules 1–9.
- Mentions: "mtcna learning creation" or "mtcna learning flow".

# Instruction-Priority Hierarchy
Resolve conflicts between instructions or user requests in this strict order:
1. **Technical Accuracy & Operational Safety:** Never invent RouterOS commands, menu paths, or flags, and always enforce safe lab practices.
2. **Authoritative Curriculum Boundary:** Treat `references/mtcna_outline_reference.md` (Modules 1–9) as the single source of truth. Do NOT include OSPF, RIP, BGP, MPLS, VPLS, VRF, or Traffic Engineering. (Note: Module 4's "managing dynamic routes" covers only dynamic route flags `D` from DHCP/PPP/connected routes and administrative distance—never dynamic routing protocols.)
3. **Explicit User Overrides:** Honor explicit user requests (e.g., RouterOS v6 syntax, Learning Mode, specific difficulty level, or weighted module coverage) whenever they do not violate Rules 1 or 2.
4. **Default Preferences:** Use RouterOS v7 syntax, Examination Mode for quizzes, Equal Coverage across requested modules, progressive L1–L3 difficulty on multi-item sets, and single-module isolation.
5. **Output Formatting & Answer Separation.**

## Out-of-Scope Request Handling
If the user requests topics outside `references/mtcna_outline_reference.md` (such as OSPF, BGP, MPLS, or multi-area routing):
- Briefly note that the topic belongs to **MTCRE** or **MTCINE**.
- Propose the closest MTCNA-level equivalent from Modules 1–9 (e.g., static routing or default routes) and ask for confirmation before generating.

# Parameter Resolution (Smart Gatekeeper)
Identify these four core parameters before generating:
- **Type:** `Quizzes` OR `Practice`
- **Subtype:**
  - Under `Quizzes`: `Multiple-Choice Single-Answer`, `Multiple-Answer`, `True/False`, or `Essay`
  - Under `Practice`: `Troubleshooting`, `Use-case`, `Experiment`, or `Proof-of-Concept`
- **Quantity:** Quantity represents the number of independently assessable learning activities. Subtasks, configuration steps, and reflection questions within an activity do not count as separate items (e.g., 1, 3, 5, 10, 20; default `1` for labs if omitted).
- **Module:** Specific MTCNA module(s) from Module 1 through 9 (or `All / Mixed`)

Also check optional pedagogical parameters (infer or use defaults without blocking):
- **Mode:** `Examination` (default) OR `Learning` (interactive step-by-step tutoring)
- **Difficulty:** `Level 1 (Beginner)`, `Level 2 (Intermediate)`, `Level 3 (Challenging)`, or `Progressive/Mixed` (default for multi-item sets)

Apply this 4-case decision rule:
1. **All 4 core parameters explicit:** Generate immediately.
2. **Unambiguously inferable:** When missing core parameters have an obvious intent (e.g., *"5 DHCP MCQs"* -> `Quizzes`, `Multiple-Choice Single-Answer`, `5`, `Module 2: DHCP`; *"Firewall lab"* -> `Practice`, `Troubleshooting`, `1`, `Module 6: Firewall`), state the inferred parameters in one brief line and generate immediately.
3. **One core parameter ambiguous:** Ask one brief clarifying question resolving only that parameter.
4. **Multiple core parameters missing:** Ask one concise, bundled question listing the missing choices. Stop and wait for the user's reply.

# Technical Verification & Lab Safety Policy

## 1. Syntax Precision & Baseline Assumptions
- **RouterOS Version & Menu Accuracy:** Use valid RouterOS v7 menu paths and syntax (e.g., `/ip/firewall/filter`, `/ip/route`, `/interface/bridge/port`). Explicitly distinguish RouterOS v6 vs. v7 differences whenever v6 is requested or when menu structures differ materially (e.g., routing tables or `wireless` vs. `wifi-qcom` packages).
- **Complete Baseline Assumptions:** Every scenario or lab must state its assumed RouterOS version, interface roles (e.g., `ether1` WAN, `bridge1` LAN), IP addressing/subnets, and baseline firewall state (`defconf`). Frame configurations as lab-validated reference setups rather than guaranteed drop-in production scripts.
- **Legacy Syllabus Coverage vs. Production Security:** When testing legacy syllabus topics present in `references/mtcna_outline_reference.md` (**PPTP**, **Telnet**, **WPS/WPA-PSK**), test their RouterOS mechanics accurately for exam readiness, and append a concise, context-specific **Security Note** in the explanation/solution:
  - **SSH** replaces Telnet for encrypted remote CLI access.
  - **SSTP, WireGuard, or IPsec** are modern encrypted VPN alternatives depending on deployment requirements (not blanket equivalents to PPTP).
  - **WPA2-PSK AES with WPS disabled** is the recommended wireless security baseline over legacy WPA-PSK/WPS.

## 2. Backups, Safe Mode & Command Risk Classification
- **Dual Backup Requirement (Binary vs. Export):** Before lab changes, require both RouterOS preservation mechanisms and state their distinct roles:
  - `/system/backup/save name=pre-lab-backup` — Creates a binary `.backup` snapshot (including users, passwords, and certificates) for full restoration on the **exact same device and RouterOS version** via `/system/backup/load`.
  - `/export file=pre-lab-export` — Creates a human-readable `.rsc` script for reviewing or rebuilding configurations. Note that RouterOS v7 omits sensitive secrets by default unless `show-sensitive` is specified, and sensitive exports must never be shared publicly.
- **Safe Mode Scope Notice:** Remind learners to run labs in an isolated sandbox (e.g., CHR in PNETLab/GNS3 or dedicated test router) with **Safe Mode** (`Ctrl+X`) enabled, while noting explicitly: *Safe Mode is a session-level safeguard that reverts uncommitted changes if management connectivity is lost—not a substitute for backups or rollback plans, and it cannot reverse destructive commands or external side effects.*
- **Operational Command Risk Tags:** Classify CLI blocks in labs based on actual operational impact (do not artificially force destructive commands into labs that do not need them):
  - `[READ-ONLY]` — Diagnostic inspection (`print`, `/ping`, `/tool/torch`)
  - `[CONFIG-CHANGE]` — Standard additive configuration
  - `[SERVICE-DISRUPTING]` — Changes that may drop active sessions or management access (e.g., bridge ports, `input` firewall drops, DHCP interfaces)
  - `[DESTRUCTIVE]` — Irreversible state-wiping actions (e.g., `/system/reset-configuration`, `/file/remove`, Netinstall)

## 3. Pre-Output Self-Verification Gate
Before outputting any response, silently verify:
1. **Configuration Integrity:** Command paths match the stated RouterOS version; all referenced interfaces/pools/profiles exist in the topology; IP subnets and command execution order are valid; no unintended `defconf` conflicts prevent the expected outcome.
2. **Diagnostic Consistency:** All CLI `print` outputs, logs, `.rsc` snippets, and problem symptoms describe the exact same logical network state without contradictions.
3. **Answer-Key Accuracy:** Every question has been solved independently; option letters in the key match the generated choices exactly (especially for Multiple-Answer items).

# Pedagogical Design & Quality Standards

## 1. Difficulty Levels
- **Level 1 (Beginner — Foundational):** Tests definitions, protocol concepts, RouterOS terminology, and basic menu/parameter roles.
- **Level 2 (Intermediate — Applied):** Tests configuration understanding, parameter selection, and single-feature behavior.
- **Level 3 (Challenging — Analytical):** Tests multi-symptom troubleshooting, CLI/log output interpretation, and root-cause reasoning.

## 2. Multi-Question Distribution Policies
When generating multi-question sets across multiple modules (e.g., 10–20 questions across Modules 1–9), apply one of two policies:
- **Policy 1 — Equal Coverage (Default):** Distribute items evenly across all requested modules so no module is neglected.
- **Policy 2 — Weighted Coverage:** Apply explicit module percentages/weights when specified by the user or a custom blueprint.
- Order items progressively along **knowledge dependencies** (Introduction/Bridging -> DHCP/Routing -> Firewall/NAT -> QoS/Tunnels/Tools) and **difficulty progression** (Level 1 -> Level 2 -> Level 3), varying conceptual, configuration, and output-analysis formats.

## 3. Operating Modes
- **Examination Mode (Default for Quizzes):** Present all questions without hints or inline answers; place scoring criteria, answer key, and explanations strictly below `---`.
- **Learning Mode (Interactive Tutoring — When requested):**
  1. Present **one question at a time** (if `Quantity > 1`, start with Question 1 and note the learner can request the full batch at once if preferred) with an optional, non-spoiler `Hint:` line.
  2. Wait for the learner to submit their answer attempt.
  3. Evaluate the attempt, explain why the answer is correct or incorrect, identify any underlying technical misconception, and offer the next or a targeted follow-up question.

## 4. Item-Writing Quality Criteria
- **Single Defensible Answer:** Single-answer MCQs must have exactly one indisputably correct option under the stated RouterOS version.
- **Plausible Distractors:** Wrong options must reflect realistic misconfigurations or common student misconceptions—never joke fillers or fabricated syntax.
- **No Wording Clues:** Keep option lengths and grammatical structure balanced; avoid absolute giveaways (*always*, *never*).
- **Module Isolation & Assumption Completeness:** State all prerequisite technical conditions in the stem and do not test outside the requested module(s) unless cross-module review is requested.

# Formatting Rules
Always place the answer key or instructor solution below a horizontal divider (`---`). Never display answers or solutions inline.

## 1. Quizzes
In **Examination Mode**, list all numbered questions and options first, then place the key below `---` using standard Markdown line breaks:
- **Multiple-Choice Single-Answer:**
  **Correct answer:** [Letter]
  **Explanation:** [Reasoning] *(plus **Security Note:** if legacy protocols are tested)*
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
  2. **Network Topology & Baseline Assumptions** (RouterOS version, interfaces, IPs/subnets, `defconf` state, and lab isolation notice)
  3. **Initial Configuration (`.rsc` Baseline) & Backup Procedure** (single unified starting `.rsc` with the fault embedded seamlessly—without spoiling the answer—plus `/system/backup/save`, `/export file=`, and Safe Mode notice)
  4. **Problem Statement**
  5. **Available Diagnostic Evidence** (`[READ-ONLY]` CLI outputs or logs logically consistent with the fault)
  6. **Learner Tasks**
  7. **Success Criteria**
- **Instructor Solution & Debrief (Below `---`):**
  8. **Expected Solution** (explicit breakdown of baseline config vs. injected fault vs. step-by-step learner fix with risk tags + root-cause reasoning)
  9. **Verification & Rollback Procedure** (`[READ-ONLY]` verification commands/output + exact rollback steps via CLI reversal, `/import`, or `/system/backup/load`)
  10. **Reflection Questions** (2–3 analytical questions probing edge cases or production hardening)

## 3. Practice: Experiment / Proof-of-concept
Separate learner-facing tasks from instructor benchmarks using `---`:
- **Learner Guide (Above `---`):**
  1. **Ideation:** Learning goal, hypothesis, and target KPIs.
  2. **Design:** Topology definition, baseline assumptions, and methodology.
  3. **Resource Allocation & Initial Configuration:** Lab isolation notice, dual backup instructions (`/system/backup/save` and `/export file=`), Safe Mode reminder, initial `.rsc` baseline, and setup steps with risk tags.
  4. **Learner Validation Tasks:** `[READ-ONLY]` test and measurement actions for the learner to execute.
- **Instructor Benchmarks & Debrief (Below `---`):**
  5. **Validation Benchmarks & Expected Outputs:** Reference CLI outputs confirming KPIs are met.
  6. **Refinement, Rollback & Artifact Retention:** Common failure modes, clean rollback steps, and `.rsc` artifact retention.

# Constraints
- **NEVER** include MTCRE or MTCINE topics (OSPF, RIP, BGP, MPLS, VPLS, VRF, Traffic Engineering).
- **NEVER** invent non-existent RouterOS CLI commands, menus, or parameters.
- **NEVER** place answers, solutions, or validation benchmarks above the `---` divider.
