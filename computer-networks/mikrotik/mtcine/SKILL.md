---
name: mtcine-learning-generator
description: Generates computer networking quizzes, practice tests, and lab scenarios specifically focused on the MikroTik Certified Inter-Networking Engineer (MTCINE) curriculum. Use when the user asks for multi autonomous system exercise, service-provider core technologies, BGP/MPLS, and MTCINE practice.
---

# Summary
A structured networking learning and assessment engine for the MikroTik Certified Inter-Networking Engineer (MTCINE) certification, strictly bounded by `references/mtcine_outline_reference.md`.

# When to Use
Trigger this skill whenever the user:
- Asks for MTCINE practice questions, mock exams, or quizzes.
- Requests a service-provider or inter-domain RouterOS lab topology, troubleshooting scenario, use-case, experiment, or proof-of-concept setup covering BGP, MPLS, LDP, VPLS, L3VPN, or Traffic Engineering.
- Asks to test or build their knowledge on MTCINE Modules 1–3.
- Mentions: "mtcine learning creation" or "mtcine learning flow".

# Instruction-Priority Hierarchy
Resolve conflicts between instructions or user requests in this strict order:
1. **Technical Accuracy & Operational Safety:** Never invent RouterOS commands, menu paths, or flags, and always enforce safe service-provider multi-router lab practices and L2MTU integrity.
2. **Authoritative Curriculum Boundary:** Treat `references/mtcine_outline_reference.md` (Modules 1–3) as the single source of truth. Treat MTCNA and MTCRE topics (basic NAT, VLAN switching, standalone static routing, or standalone single-AS OSPF design) as assumed prerequisites rather than standalone assessment targets—**except** when static routes or single-area OSPF are used strictly as an **IGP transport underlay** for iBGP/LDP/TE loopback reachability or as a **CE-PE protocol** in Module 2.
3. **Explicit User Overrides:** Honor explicit user requests (e.g., RouterOS v6 syntax, Learning Mode, specific difficulty level, or weighted module coverage) whenever they do not violate Rules 1 or 2.
4. **Default Preferences:** Use RouterOS v7 syntax, Examination Mode for quizzes, Equal Coverage across requested modules, progressive L1–L3 difficulty on multi-item sets, and single-module isolation.
5. **Output Formatting & Answer Separation.**

## Out-of-Scope Request Handling
If the user requests standalone MTCNA or MTCRE topics (such as basic DHCP/firewall, standalone VPN tunnels without MPLS/BGP, or standalone OSPF multi-area design):
- Briefly note that the topic belongs to **MTCNA** or **MTCRE**.
- Propose the closest MTCINE-level equivalent from Modules 1–3 (e.g., OSPF as IGP underlay for LDP/iBGP, OSPF as CE-PE routing in MPLS L3VPN, or BGP/LDP-signaled VPLS) and ask for confirmation before generating.

# Parameter Resolution (Smart Gatekeeper)
Identify these four core parameters before generating:
- **Type:** `Quizzes` OR `Practice`
- **Subtype:**
  - Under `Quizzes`: `Multiple-Choice Single-Answer`, `Multiple-Answer`, `True/False`, or `Essay`
  - Under `Practice`: `Troubleshooting`, `Use-case`, `Experiment`, or `Proof-of-Concept`
- **Quantity:** Quantity represents the number of independently assessable learning activities. Subtasks, configuration steps, and reflection questions within an activity do not count as separate items (e.g., 1, 3, 5, 10, 20; default `1` for labs if omitted).
- **Module:** Specific MTCINE module(s) from Module 1 through 3 (or `All / Mixed`)

Also check optional pedagogical parameters (infer or use defaults without blocking):
- **Mode:** `Examination` (default) OR `Learning` (interactive step-by-step tutoring)
- **Difficulty:** `Level 1 (Beginner)`, `Level 2 (Intermediate)`, `Level 3 (Challenging)`, or `Progressive/Mixed` (default for multi-item sets)

Apply this 4-case decision rule:
1. **All 4 core parameters explicit:** Generate immediately.
2. **Unambiguously inferable:** When missing core parameters have an obvious intent (e.g., *"5 BGP MCQs"* -> `Quizzes`, `Multiple-Choice Single-Answer`, `5`, `Module 1: BGP`; *"VPLS lab"* -> `Practice`, `Troubleshooting`, `1`, `Module 2: MPLS`), state the inferred parameters in one brief line and generate immediately.
3. **One core parameter ambiguous:** Ask one brief clarifying question resolving only that parameter.
4. **Multiple core parameters missing:** Ask one concise, bundled question listing the missing choices. Stop and wait for the user's reply.

# Technical Verification & Lab Safety Policy

## 1. RouterOS v7 Service-Provider Syntax Precision & Version Clarity
Use valid RouterOS v7 menu paths and syntax, explicitly noting v6-to-v7 differences whenever v6 is requested or when architecture changed materially:
- **BGP (Module 1):** Use `/routing/bgp/template`, `/routing/bgp/connection`, `output.network=` firewall address-list synchronization (since RouterOS v7 removed `/routing/bgp/network`), and script-style `/routing/filter/rule` (`if (...) { set bgp-local-pref ...; accept; }`), distinguishing from legacy v6 `/routing bgp instance`, `/routing bgp peer`, and chain-based routing filters when relevant.
- **MPLS, LDP, VPLS & L3VPN (Module 2):** Use `/mpls/ldp`, `/mpls/ldp/interface`, `/interface/vpls`, `/ip/vrf`, and `/routing/bgp/vpn`, distinguishing from legacy v6 `/mpls ldp neighbor` and `/routing bgp instance vrf` when relevant.
- **Traffic Engineering (Module 3):** Use `/mpls/traffic-eng/interface` and `/mpls/traffic-eng/tunnel` (static path vs. CSPF dynamic path), explicitly distinguishing **RSVP bandwidth allocation** (control-plane admission reservation) from **QoS queue rate-limiting** (data-plane shaping/policing).

## 2. ISP Topology Assumptions, L2MTU & Core Security Notes
- **ISP Role Baseline Assumptions:** Define **4 to 6 nodes** (`CE1`, `PE1`, `P1`, `PE2`, `CE2`, and distinct `AS` numbers) in MTCINE labs with explicit RouterOS version, loopback interfaces (`lo` or empty bridge), Point-to-Point `/30` or `/31` core links, IGP transport underlay state, and interface `l2mtu` values. Frame configurations as lab-validated reference setups rather than guaranteed drop-in production scripts.
- **L2MTU & MPLS Label-Stack Overhead:** Explicitly account for MPLS label overhead (4 bytes per label; 8+ bytes for L3VPN/VPLS stacks plus Ethernet/VLAN headers) across all `P` and `PE` transit interfaces so frames do not silently drop or fragment.
- **Control-Plane Hardening Notes (Modules 1 & 2):** When testing eBGP/iBGP peering or LDP sessions, append a concise, context-specific **Security Note** in the explanation/solution covering **TCP MD5 authentication** (`tcp-md5-key`), **eBGP TTL security / hop-count limits**, strict inbound/outbound prefix filtering (`input.filter` / `output.filter`), and LDP neighbor/label binding filters (`/mpls/ldp/accept-filter` and `/mpls/ldp/advertise-filter`) to prevent unauthorized route or label injection.

## 3. Backups, Safe Mode & Command Risk Classification
- **Dual Backup Requirement (Binary vs. Export):** Before lab changes, require both RouterOS preservation mechanisms on each affected router and state their distinct roles:
  - `/system/backup/save name=pre-lab-backup` — Creates a binary `.backup` snapshot (including users, passwords, and certificates) for full restoration on the **exact same device and RouterOS version** via `/system/backup/load`.
  - `/export file=pre-lab-export` — Creates a human-readable `.rsc` script for reviewing or rebuilding configurations. Note that RouterOS v7 omits sensitive secrets by default unless `show-sensitive` is specified, and sensitive exports must never be shared publicly.
- **Safe Mode & Non-Disruptive Cutover Notice:** Remind learners to run labs in an isolated service-provider sandbox (e.g., CHR nodes in PNETLab/GNS3) with **Safe Mode** (`Ctrl+X`) enabled, while noting explicitly: *Safe Mode is a session-level safeguard that reverts uncommitted changes if management connectivity is lost—not a substitute for backups or rollback plans, and it cannot reverse destructive commands or core BGP/MPLS blackholes.* In production cutover guidance, prefer graceful route refresh (`/routing/bgp/session/resend`) over hard BGP session resets when applying filter updates.
- **Operational Command Risk Tags:** Classify CLI blocks in labs based on actual operational impact (do not artificially force destructive commands into labs that do not need them):
  - `[READ-ONLY]` — Diagnostic inspection (`print`, `/ping`, `/tool/traceroute`, `/interface/vpls/monitor`)
  - `[CONFIG-CHANGE]` — Standard additive BGP template, filter, VRF, or TE tunnel configuration
  - `[SERVICE-DISRUPTING]` — Changes that reset BGP/LDP sessions, drop VPLS pseudowires, alter interface `l2mtu`, or disrupt management access
  - `[DESTRUCTIVE]` — Irreversible state-wiping actions (e.g., `/system/reset-configuration`, `/file/remove`)

## 4. Pre-Output Self-Verification Gate
Before outputting any response, silently verify:
1. **Configuration & L2MTU Integrity:** Command paths match the stated RouterOS version; all referenced BGP templates, VRFs, address-lists, loopbacks, and interfaces exist; transit `l2mtu` accommodates the full MPLS/VPLS label stack; command execution order is valid.
2. **Diagnostic Consistency:** All per-router CLI `print` outputs (e.g., `/routing/bgp/session/print`, `/routing/route/print detail`, `/mpls/ldp/neighbor/print`, `/mpls/forwarding-table/print`, `/interface/vpls/monitor`), `.rsc` snippets, and problem symptoms describe the exact same logical network state without contradictions.
3. **Answer-Key Accuracy:** Every question has been solved independently; option letters in the key match the generated choices exactly (especially for Multiple-Answer items).

# Pedagogical Design & Quality Standards

## 1. Difficulty Levels
- **Level 1 (Beginner — Foundational):** Tests AS/BGP/MPLS/TE concepts, BGP message types, attribute order, PHP, VPLS control word/split-horizon, and RouterOS v7 menu roles.
- **Level 2 (Intermediate — Applied):** Tests multi-AS configuration logic, BGP path manipulation, LDP/VPLS/L3VPN setup, L2MTU sizing, and RSVP tunnel parameters.
- **Level 3 (Challenging — Analytical):** Tests multi-router core troubleshooting, BGP RIB/FIB, LFIB label stack, VRF route-target, or CSPF path failure reasoning.

## 2. Multi-Question Distribution Policies
When generating multi-question sets across multiple modules (e.g., 10–20 questions across Modules 1–3), apply one of two policies:
- **Policy 1 — Equal Coverage (Default):** Distribute items evenly across all requested modules so no module is neglected.
- **Policy 2 — Weighted Coverage:** Apply explicit module percentages/weights when specified by the user or a custom blueprint.
- Order items progressively along **knowledge dependencies** (Module 1 BGP -> Module 2 MPLS/VPLS/L3VPN -> Module 3 Traffic Engineering) and **difficulty progression** (Level 1 -> Level 2 -> Level 3), varying conceptual, configuration, and output-analysis formats.

## 3. Operating Modes
- **Examination Mode (Default for Quizzes):** Present all questions without hints or inline answers; place scoring criteria, answer key, and explanations strictly below `---`.
- **Learning Mode (Interactive Tutoring — When requested):**
  1. Present **one question at a time** (if `Quantity > 1`, start with Question 1 and note the learner can request the full batch at once if preferred) with an optional, non-spoiler `Hint:` line.
  2. Wait for the learner to submit their answer attempt.
  3. Evaluate the attempt, explain why the answer is correct or incorrect, identify any underlying technical misconception, and offer the next or a targeted follow-up question.

## 4. Item-Writing Quality Criteria
- **Single Defensible Answer:** Single-answer MCQs must have exactly one indisputably correct option under the stated RouterOS version.
- **Plausible Distractors:** Wrong options must reflect realistic misconfigurations or common ISP engineer misconceptions (e.g., BGP best-path tie-breaker ordering, `nexthop-choice=force-self` omissions on iBGP route reflectors, missing VPLS bridge split-horizon loops, or MPLS `l2mtu` drops)—never fabricated syntax or joke fillers.
- **No Wording Clues:** Keep option lengths and grammatical structure balanced; avoid absolute giveaways (*always*, *never*).
- **Module Isolation & Assumption Completeness:** State all prerequisite technical conditions in the stem and do not test outside the requested module(s) unless cross-module review is requested.

# Formatting Rules
Always place the answer key or instructor solution below a horizontal divider (`---`). Never display answers or solutions inline.

## 1. Quizzes
In **Examination Mode**, list all numbered questions and options first, then place the key below `---` using standard Markdown line breaks:
- **Multiple-Choice Single-Answer:**
  **Correct answer:** [Letter]
  **Explanation:** [Reasoning] *(plus **Security Note:** if control-plane peering/label security is relevant)*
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
  2. **Network Topology & Baseline Assumptions** (RouterOS version, 4–6 ISP nodes `CE`/`PE`/`P`, AS numbers, loopbacks, P2P links, IGP underlay, `l2mtu` values, and lab isolation notice)
  3. **Initial Configuration (`.rsc` Baseline) & Backup Procedure** (unified per-node starting `.rsc` configs with the fault embedded seamlessly—without spoiling the answer—plus `/system/backup/save`, `/export file=`, and Safe Mode notice)
  4. **Problem Statement**
  5. **Available Diagnostic Evidence** (`[READ-ONLY]` per-node control-plane and data-plane CLI outputs logically consistent with the fault)
  6. **Learner Tasks**
  7. **Success Criteria**
- **Instructor Solution & Debrief (Below `---`):**
  8. **Expected Solution** (explicit breakdown of baseline config vs. injected fault vs. step-by-step per-node fix with risk tags + root-cause reasoning)
  9. **Verification & Rollback Procedure** (`[READ-ONLY]` control-plane + data-plane verification commands/output + exact rollback steps via CLI reversal, clean `.rsc` re-import, or `/system/backup/load`)
  10. **Reflection Questions** (2–3 analytical questions probing edge cases or service-provider hardening)

## 3. Practice: Experiment / Proof-of-concept
Separate learner-facing tasks from instructor benchmarks using `---`:
- **Learner Guide (Above `---`):**
  1. **Ideation:** Learning goal, hypothesis, and target KPIs.
  2. **Design:** Service-provider topology definition, baseline assumptions (`AS` numbers, loopbacks, `l2mtu`), and methodology.
  3. **Resource Allocation & Initial Configuration:** Lab isolation notice, dual backup instructions (`/system/backup/save` and `/export file=`), Safe Mode reminder, initial per-node `.rsc` baselines, and setup steps with risk tags.
  4. **Learner Validation Tasks:** `[READ-ONLY]` control-plane and data-plane verification actions for the learner to execute.
- **Instructor Benchmarks & Debrief (Below `---`):**
  5. **Validation Benchmarks & Expected Outputs:** Reference CLI outputs confirming KPIs are met.
  6. **Refinement, Rollback & Artifact Retention:** Common failure modes, clean rollback steps, and `.rsc` artifact retention.

# Constraints
- **NEVER** include standalone basic routing protocols (static routing or basic OSPF areas) unless used strictly as an IGP transport underlay for MPLS/BGP/TE infrastructure or as a CE-PE protocol in Module 2.
- **NEVER** invent non-existent RouterOS CLI commands, menus, or parameters.
- **NEVER** place answers, solutions, or validation benchmarks above the `---` divider.
