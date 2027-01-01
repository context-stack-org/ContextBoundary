# Boundary Policy Schema (D1)

**ContextBoundary — machine-checkable policy vocabulary.**
Version: 1.4.0 (2027-01-01) · Optional session rules (§3.10), approvals (§3.11), subject rules (§3.12) and step approvals (§3.13) · License: Apache 2.0 · For ContextBoundary 1.6.0

Version: 1.0.0 (2026-12-03) · Status: **released as ContextBoundary 1.0.0** 2026-12-03; §8 ratified 07-08; egress-tier direction corrected to canon 07-09; decision vocabulary §3.9 added 09-20; detectors defined (§3.7) 12-01; R4 ceiling bound to the identity's endpoint (G2.3) 12-01; BCP 14 keywords throughout (G2.8) 12-02; **canonical `step_up`, R5 codes (G3) 12-02** · License: Apache 2.0

Supersedes v0.5.0. G3 aligns the canonical decision vocabulary, default handling and R5 denial codes with the ratified A-04 rulings.

This is the compilable form of the framework: it expresses agent-authority (A1–A4), enforcement (E1–E3), vendor-continuity (V1–V3), and egress tiers as one declarative document a gateway can evaluate. It defines meaning and shape only — not the engine. Engine (D-03): OPA/Rego; the schema stays engine-neutral and a compiler emits Rego from boundary-policy.yaml.

---

## 0. CANON ALIGNMENT — egress tier direction (read first)

Per the locked framework (context-stack GLOSSARY, restated in ContextBoundary CLAUDE.md/FRAMEWORK.md/README.md):

| Tier | Rule | Protection |
|---|---|---|
| **I** | The implementation MUST NOT permit Tier-I data to leave the system by default (sovereign data, PII, secrets) | **most** restrictive |
| **II** | The implementation MAY permit Tier-II data to cross only if anonymised or aggregated, with consent or contractual basis (derived insights) | mid |
| **III** | The implementation MUST require explicit per-call escalation (public / sanctioned lookups) | **least** restrictive |

**Lower number = higher protection. The compiler MUST NOT invert this order.** v0.1/v0.2 had this backwards (I=freely-crossable). Corrected throughout v0.2.1.

To remove all direction ambiguity in compilation, the compiler MUST define the **protection ordinal** p as p(I)=3, p(II)=2, p(III)=1 (higher p = more protected). The implementation MUST express all egress comparisons in p.

---

## 1. Design constraints

- Deterministic: the implementation MUST return the same decision for the same policy and request. The implementation MUST NOT use a model in the decision path.
- Deploy-time compilable: the compiler MUST compile policy to lookup structures at deploy time. The implementation MUST NOT interpret the policy per request (edge CPU-ms limit).
- Closed by default: the implementation MUST NOT allow anything not permitted (Least Agency, A3). For an unmatched action, `default_decision: deny` returns `deny`; `default_decision: step_up` returns `step_up`, rule R3, reason `closed_by_default`, with an approval obligation whose `approver_role` is `metadata.default_approver_role`. For `step_up`, the implementation MUST hold the unmatched action for approval without executing it (§3.8).
- Explainable: the implementation MUST name the deciding rule in every decision (feeds audit, D4).
- Fail-safe classification: a content detector MAY raise protection toward Tier I. A content detector MUST NOT lower protection. The implementation MUST escalate uncertainty (§3.7).

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, worked examples (§5, §6), notes and the changelog are informative.

## 2. Top-level shape

```yaml
apiVersion: contextboundary/v0
kind: BoundaryPolicy
metadata:
  name: <string>
  description: <string>
  default_decision: deny        # deny | step_up  (never "allow"; A3 least agency)
  default_approver_role: <role id> # required when default_decision is step_up

tiers:             # autonomy tiers, ordered least->most (A2)
egress_tiers:      # data sensitivity zones, CANON: I most protected .. III least (§0)
egress_detectors:  # escalate-only content detectors (§3.7)
identities:        # agents + their grants (A1, A2, A4)
capabilities:      # tools/MCP surfaces + their requirements (E2, E3, egress)
session_rules:     # optional ordered capability pairs (§3.10)
subjects:          # optional subjects read from signed arguments (§3.12)
subject_rules:     # optional capability pairs on one subject (§3.12)
approval_rules:    # optional step and target holds (§3.13)
endpoints:         # upstream model/compute endpoints for continuity (V1-V3)
audit:             # what each crossing must emit (D4)
```

The policy author MUST set `default_decision` to `deny` or `step_up`. It MUST NOT be `allow`. When the default is `step_up`, the policy author MUST set `metadata.default_approver_role`; the validator MUST reject the policy otherwise.

The compiler MUST accept `approve` in source as a deprecated alias for `step_up` through policy-spec v1.x, normalize it to `step_up` in the compiled artifact before hashing, and retire the alias at policy-spec 2.0. The compiled policy hash MUST be identical for otherwise identical policies using the alias or canonical value.

## 3. Blocks

### 3.1 tiers (A2, A3)
The policy author MUST order tiers by index as authority levels. The implementation MUST compare discovery and invocation against these ordinals.
```yaml
tiers:
  - id: T0            # narrate-only: no tool action
  - id: T1            # bounded read/act on trusted, low-egress tools
  - id: T2            # act on tier-II data, still within approved set
  - id: T3            # bounded autonomous within an approved envelope
```
The implementation MUST treat a grant of Tn as including Tn and below. The implementation MUST require an explicit grant for escalation.
Q1 ratified: the implementation MUST use a single global ordinal ladder (T0<T1<T2<T3). `domain` is **reserved for v1**. The validator MUST reject `domain` under contextboundary/v0.
NB: autonomy tiers (T-series) and egress tiers (roman) are independent axes with opposite intuitions — T higher = more authority; egress lower number = more protection. The policy author MUST keep them lexically distinct (T0..T3 vs I/II/III) to avoid the collision that caused the v0.2 error.

### 3.2 egress_tiers (CANON direction — §0)
```yaml
egress_tiers:
  - id: I             # never leaves the system            (protection p=3, MOST restrictive)
  - id: II            # anonymised or aggregated, consent or contract (p=2)
  - id: III           # explicit per-call escalation        (p=1, LEAST restrictive)
```
The policy author MUST set a capability's `egress_tier` to the **sensitivity of the data it can surface** (a tool that can surface secrets/PII is Tier I). The crossing's **ceiling** is the most-protected tier permitted to cross. The implementation MUST derive it from the calling identity's policy-bound endpoint `zone` (§3.3, §3.5). A Tier-II ceiling permits Tier II and Tier III before any action-level tightening under R4.

### 3.3 identities (A1 accountable owner, A2 tier, A4 supply)
```yaml
identities:
  - id: agent:example-runbot
    accountable_owner: role:run-lead        # A1 — REQUIRED; policy invalid without it
    autonomy_tier: T1                        # A2
    trusted_sources: [mcp:self, mcp:vendor-x]# A4 — sources this agent may consume (exact IDs)
    endpoint: endpoint:primary               # REQUIRED — declared receiving endpoint (§3.5)
```
Validation:
- The validator MUST reject an identity without `accountable_owner` (E1 has nothing to bind).
- The compiler MUST reject an identity whose `endpoint` is missing, is empty, or names no declared endpoint.
- Q2 ratified: the policy author MUST use exact source IDs in `trusted_sources`. The policy author MUST NOT use wildcards or patterns. Silent trust expansion is the failure A4 exists to prevent.
- The validator MUST accept empty `trusted_sources` and issue a warning. The implementation MUST return no discoverable capabilities for an identity with empty `trusted_sources`. This configuration is legal but almost certainly a mistake.

### 3.4 capabilities (E2 tier gate, E3 source filter, egress sensitivity)
```yaml
capabilities:
  - id: tool:close-ticket
    source: mcp:self                         # A4 — which supply it comes from
    required_tier: T1                        # E2 — min autonomy tier to invoke
    discover_min_tier: T1                    # E3 — min autonomy tier to even see it
    egress_tier: II                          # sensitivity FLOOR of data it surfaces (§0, §3.7)
    requires_approval: false
```
Discovery (E3): the implementation MUST return a capability at `server/discover`/`tools/list` only if agent.tier ≥ discover_min_tier AND capability.source ∈ agent.trusted_sources (exact match). Other capabilities are invisible at discovery.

### 3.5 endpoints (V1 class, V2 fallback, V3 suspension)
```yaml
endpoints:
  - id: endpoint:primary
    continuity_class: export-exposed         # V1 — withdrawable by 3rd party
    zone: II
    fallbacks: [endpoint:secondary]          # V2 — must be pre-classified
  - id: endpoint:secondary
    continuity_class: domestic
    zone: II
    fallbacks: []
```
The policy author MUST pre-classify fallback endpoints. Reroute rule (V3): on suspension, the implementation MUST route only to a fallback whose `zone` is equal-or-stricter (equal-or-higher protection, p). If none qualifies, the implementation MUST deny the action. The implementation MUST audit the decision.
(Endpoint `zone` uses the same egress-tier protection direction as §0: a stricter zone = more protected = lower number.)

The implementation MUST use the identity's declared endpoint `zone` as the policy ceiling for tool responses returned to that identity. The implementation MUST use this binding after a reroute as well. Equal-or-stricter fallbacks can accept at least what the declared endpoint can, so the original ceiling remains safe without tracking reroutes.

### 3.6 audit (D4)
```yaml
audit:
  emit:
    - agent_id
    - accountable_owner
    - tier_in_force
    - action
    - decision            # allow | deny | step_up | modify | defer  (§3.9)
    - rule_id             # which rule decided
    - egress_tier_seen    # effective sensitivity after detectors (§3.7)
    - detector_id         # present when a detector escalated (null otherwise)
    - obligation          # present on step_up decisions (§3.8)
    - timestamp
  sink: <deploy-time binding>
```

The implementation MUST emit the listed audit fields for a crossing. The implementation MUST record the effective sensitivity after detectors in `egress_tier_seen`. The implementation MUST record `detector_id` when a detector raises protection, using null otherwise. The implementation MUST include the obligation on a step_up decision. The policy author MUST bind the audit sink at deployment.

### 3.7 egress_detectors (Q4 ratified: hybrid; CANON direction)

The implementation MUST use the declared capability `egress_tier` as the protection floor (least protection assumed). Detectors are an enumerated set of content checks, and the set SHOULD stay small (see the evaluation bound below). A detector MUST NOT lower protection or move the effective tier toward III. The implementation MUST escalate an uncertain match. Least agency applied to classification.

```yaml
egress_detectors:
  - id: det:credential-pattern
    description: key/credential shapes (private-key headers, token prefixes, secret-like assignments)
    match: credential-patterns
    min_tier: I
```

The `det:pii-shape` detector is planned and is not defined in this version.

**Detector records and pattern sets.** The policy author MUST supply detector `id` (identifier), `description` (human-readable text), `match` (a pattern-set name), and `min_tier` (I, II or III). At deployment the compiler MUST resolve `match` to a named set with `max_payload_chars` (an integer length limit) and `patterns` (an ordered list of regex source strings). The compiler MUST reject unknown pattern-set names. The compiler MUST include the resolved `pattern_set` in the compiled record. The compiler MUST derive `min_protection = p(min_tier)` using §0. `min_protection` is a compiler output.

**Baseline.** An implementation MUST apply at least the `det:credential-pattern` baseline, with `min_tier: I` and the `credential-patterns` set below. The implementation MUST use `max_payload_chars` of 65,536 UTF-16 code units for the baseline set. Each line is one regex source string, without delimiters or JSON escaping.

```text
-----BEGIN [A-Z ]*PRIVATE KEY-----
\b(?:api[_-]?(?:key|secret)|access[_-]?token|client[_-]?secret|password)\s*[:=]\s*["']?[A-Za-z0-9_./+=-]{8,}
\b(?:secret|token)_[A-Za-z0-9_-]{12,}\b
```

Implementations MAY add patterns. The implementation MUST keep additions bounded and escalate-only. Implementations MUST compile the patterns before evaluating payloads, using ECMAScript `RegExp` semantics with only the `i` flag. The baseline uses literals, character classes and ranges, non-capturing groups, alternation, `*`, `?` and `{n,}` quantifiers, `\b` word boundaries and `\s` whitespace. An implementation in another language MUST reproduce ECMAScript semantics for these constructs, including case-insensitive matching without `u` or `v` and unanchored search as in `RegExp.prototype.test`. See [ECMAScript regular expressions](https://tc39.es/ecma262/multipage/text-processing.html#sec-regexp-regular-expression-objects).

**Evaluation bound for additions.** The baseline patterns contain no nested quantifiers, and the text bound alone bounds their evaluation. For any added pattern, an implementation MUST bound regex evaluation, either with a matching engine that guarantees linear-time matching, or with a per-detector work or time limit. The implementation MUST count exhaustion of that limit as a match, exactly as an uncertain result does. There is no fixed limit on the number of patterns. The policy author SHOULD keep a set small, because each addition widens what escalates.

**Text extraction.** For a response payload at the crossing, the implementation MUST traverse the payload depth-first using ECMAScript `Object.entries` order at each object or array. For ordinary objects the implementation MUST visit own enumerable string keys that are array indices in ascending numeric order, followed by the remaining own enumerable string keys in property creation order. The implementation MUST visit array elements by their enumerable index keys. The implementation MUST use each scalar's immediate key and ECMAScript `String(value)` to produce `key=value`. For the root scalar or a scalar with an empty key, the implementation MUST emit only `value`. The implementation MUST skip `null` and `undefined`. The implementation MUST join entries with a single LF (`\n`). The spec pins enumeration semantics and takes the producer's property order for non-index keys as seen at the gateway. See [ECMAScript object enumeration](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.entries) and [ordinary object key order](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html#sec-ordinaryownpropertykeys).

**Bounds and uncertainty.** The implementation MUST apply the bound to the resulting detector text, including keys, `=` separators and LF separators, measured in UTF-16 code units as in JavaScript `.length`. If extraction fails (the gateway returns `null`) or the text exceeds the detector's `max_payload_chars`, the implementation MUST treat that detector as matched without running its patterns. At the limit, the implementation MUST test the full text. The implementation MUST return the empty string for a successful extraction with no entries. The gateway completes extraction before checking length.

**Escalation and audit.** The implementation MUST compute `effective_p(response)` as the maximum of the declared protection floor and the minimum protection of every matching detector. The capability's `egress_tier` supplies the floor. The reference gateway also takes the maximum with a supplied payload tier before testing detectors. The implementation MUST start with the declared protection and an empty `detector_id`, then visit detectors in policy order. The implementation MUST update effective protection and `detector_id` only if a match's minimum protection strictly exceeds the current level. The first detector to raise protection to the final level wins. The implementation MUST emit the resulting `egress_tier_seen` alongside that detector's ID, or `null` for `detector_id` when no detector raised protection.

**Explicit non-goal (ratified):** v0 detectors use the explicit baseline and bounded additions. General DLP is outside their scope. The gateway tests the extracted text directly, without Unicode normalisation, decoding of base64, URL, hex or other encodings, or case folding beyond the regex `i` flag. Matches that require those transformations are known coverage gaps. The policy author MUST version changes that expand the set.

**Explicit non-goal (ratified, D-A 2026-09-18):** the implementation MUST classify only **response** payloads under v0. Request payloads — the arguments and prompts sent outward — are outside the specified classification. The implementation MUST authorize an invocation by R1–R3 before dispatch. The invocation's content is outside that inspection. Implementations MUST NOT claim that outbound request content is classified under v0.

### 3.8 Approval obligation shape (Q3 ratified: record-and-return)

`step_up` is a **terminal, audited decision**. The implementation MUST record the approval requirement and stop the action. The implementation MUST leave fulfilment out of band. Brokering (hold-and-resume) is Phase C — spec'd, not built, excluded from the stateless v0 path.

**Exception.** An implementation that declares the optional `approvals` capability MAY receive the approver's decision and let a later, separate call proceed as 3.11 provides. This is not brokering: the held action stays stopped and never resumes.

```yaml
obligation:
  approval_required: true
  approver_role: <role id>      # who may fulfil (e.g. the identity's accountable_owner or a named role)
  reason: <string>              # e.g. tier_escalation
  rule_id: <R1..R5>             # which rule produced the requirement
```
The implementation MUST set `approval_required` to true for an approval obligation. The implementation MUST include the approver's role, a string reason and the identifier of the deciding R1–R5 rule in the obligation.
The implementation MUST emit the obligation in the audit record. The implementation MUST return it in the structured response to the caller. The boundary's claim is evidential: "this needed approval, here is the evidence."

### 3.9 Decision vocabulary, remediation transforms and deferral

A decision is one of **five** values. `allow`, `deny` and `step_up` are described above; `modify` and `defer` are described here. This enumeration is closed: an implementation MUST NOT emit a decision outside it.

| Decision | Meaning | Action executes? |
|---|---|---|
| `allow` | The implementation MUST permit the action as submitted. | yes |
| `deny` | The implementation MUST refuse the action. The implementation MUST name the deciding rule. | no |
| `step_up` | The implementation MUST record and return approval evidence for a named role. The implementation MUST stop the action in v0 (§3.8). | no |
| `modify` | The implementation MUST permit only the narrowed form produced by a declared transform. | yes, as transformed |
| `defer` | The implementation MUST hold the action against a resume token while the declared condition is unmet. | not yet |

#### Remediation transforms

The policy author MUST declare transforms under `remediation` and bind them to a **decision outcome** rather than to a capability. A remediation rule MUST match on `rule_id` and `reason`. The policy author MAY include `detector_id` as a predicate.

```yaml
remediation:
  transforms:
    - id: strip_field
      path: [payload, legacy_credential]
    - id: redact_match
      path: [payload, note]
      pattern: '(password|credential|secret)\s*[=:]\s*[^\s]+'
    - id: clamp_tier
      path: [payload_egress_tier]
      ceiling: I
  rules:
    - rule_id: R4
      reason: egress_violation
      detector_id: det:credential-pattern
      transforms: [strip_field, redact_match, clamp_tier]
```

The implementation MUST limit the v0 transform set to the three enumerated values. When applying `strip_field`, the implementation MUST remove the value at `path`. When applying `redact_match`, the implementation MUST replace every match of `pattern` at `path` with `[REDACTED]`, matching case-insensitively and globally. When applying `clamp_tier`, the implementation MUST lower the egress tier at `path` to `ceiling` only when `ceiling` is at least as protected as the current value.

**Two invariants govern every transform.**

1. **Narrowing only.** The implementation MUST NOT widen what an action exposes through any transform. `strip_field` and `redact_match` narrow by construction. The implementation MUST apply `clamp_tier` only in the protective direction. This is the mirror of §3.7 and the detectors' escalation-only rule.
2. **No silent no-ops.** If the canonical form of the transformed action is identical to the original, the implementation MUST treat the transform as not applied. The implementation MUST NOT return `modify` for an unchanged action. A `modify` decision therefore always denotes a real change to the action.

The implementation MUST include `transform_id`, `original_action_hash` and `resulting_action_hash` on a `modify` decision. The implementation MUST compute the hashes using SHA-256 over the canonical forms of the action before and after. The implementation MUST keep the payload out of the record. A reviewer can therefore prove which transform ran and that the action changed.

#### Deferral

The implementation MUST hold an otherwise-permitted deferred action until a named condition is satisfied. The implementation MUST evaluate deferral only when the action would otherwise be allowed.

```yaml
  defer_rules:
    - id: wait-for-source-ready
      action_type: invoke
      capability: triage-alert
      when: { path: [payload, source_ready], equals: false }
      resume_condition: source-ready
      resume_path: [payload, source_ready]
```

For a matching rule, the implementation MUST emit `decision: defer` with a `resume_token` and a `defer_reason` naming the rule. The implementation MUST store the held action durably. The implementation MUST NOT execute the held action while it remains deferred. The implementation MUST NOT discard the held action. The resuming caller MUST supply both the session and the resume token. The satisfied condition's identifier MUST equal the rule's `resume_condition`. The implementation MUST NOT resume the action on a different condition identifier. On resumption the implementation MUST set the value at `resume_path`. The implementation MUST re-evaluate the action from the beginning. The implementation MUST NOT treat deferral as stored authorization.

**Scope note.** The conditional `modify` and `defer` scenarios in the G3 corpus apply only when the respective capabilities are declared (`CONFORMANCE.md` §3). In the reference gateway both capabilities are session-bound; the intent-envelope subsystem remains outside the Core 1.0 contract. This section was added in 2026-09 after two independent implementability reviews found the decision vocabulary under-specified.

### 3.10 session_rules (optional capability)

A session rule holds an action that is permitted on its own but not after an earlier action in the same session.

```yaml
session_rules:
  - id: data-leak
    description: Customer data read, then a message sent outside
    first: [read-customer-record]
    then: [send-external-message]
    outcome: step_up          # step_up (default) | deny
    approvable: true          # optional boolean, true only for step_up
```

**Declaration.** The policy author MUST give each rule a unique `id`, a non-empty `first` list and a non-empty `then` list. Each entry MUST be the exact identifier of a declared capability. The policy author MAY set `outcome` to `step_up` or `deny`. The compiler MUST use `step_up` when `outcome` is absent. The compiler MUST reject a policy with a duplicate rule `id`, an empty list, an undeclared capability or any other `outcome`. An implementation that does not support `session_rules` MUST refuse to load a policy that contains it.

The policy author MAY set `approvable: true` on a rule whose outcome is `step_up`. The compiler MUST reject `approvable: true` on a rule whose outcome is `deny`. When it is absent, the compiled policy MUST NOT change. The compiler MUST treat `approvable: false` as absent. An implementation that does not support `approvals` MUST refuse to load a policy that contains `approvable: true`.

**Session record.** For each session, the implementation MUST keep an ordered record of the `invoke` actions it has evaluated, including resumed ones, holding at least a sequence number, the action type, the capability and the decision. The implementation MUST NOT accept this record, or any part of it, from the caller. The record MUST NOT contain payloads.

**What counts.** An `invoke` action counts as having occurred when its decision is `allow` or `modify`. A deferred action counts when its resumption is permitted. An action that was denied, held for approval or is still deferred MUST NOT count. A permitted action MUST count whether or not the upstream call succeeds, and whether or not its response is later blocked under R4.

**Evaluation.** The implementation MUST evaluate session rules on `invoke` actions, after R1 to R3 and any stricter session control, and only when the action would otherwise be permitted or deferred. When the action's capability is in a rule's `then` list and any capability in that rule's `first` list has already occurred in the session, the rule matches. The identity that performed the earlier action does not affect the match. Discovery is not affected.

**Outcome.** On a match the implementation MUST return the rule's `outcome` with `rule_id: R3` and `reason: session_sequence`, and MUST name the matching rule in `session_rule_id`. For `step_up`, the implementation MUST include an obligation (§3.8) whose `approver_role` is the calling identity's `accountable_owner`. When several rules match, the implementation MUST apply `deny` if any matching rule has that outcome, and MUST name the first matching rule, in policy order, that has the outcome applied. **Exception.** Where every matching rule has outcome `step_up` and a valid approval under 3.11 covers the action, the implementation MUST instead return `allow` with `rule_id: R3` and `reason: session_sequence_approved`, without `session_rule_id` and without an obligation. In every other case this paragraph applies unchanged.

**Tighten only.** A session rule MUST NOT make any decision less strict. The implementation MUST NOT apply a transform to avoid a match. A resumed action MUST be evaluated against session rules at the time it resumes.

An approval under 3.11 is the approver's decision, not an effect of the session rule.

**Session required.** The implementation MUST NOT permit an `invoke` of a capability named in any session rule unless the action belongs to an open session. When the session identifier is missing, the implementation MUST deny with `rule_id: E1` and `reason: identity_unverified`, because the action cannot be tied to a session. When the identifier names a session that was never opened, the implementation MUST deny. This applies to `first` and `then` capabilities alike, because an unrecorded first action would hide the pair.

**Atomicity.** The implementation MUST evaluate an action against the record and append that action's result as one atomic step per session. Two simultaneous requests MUST NOT both be evaluated against a record that omits the other.

**Limits (informative).** A session rule sees one session. It does not connect actions across sessions, sees only actions that pass through the boundary, and matches capability identifiers, not the content or subject of a call. It does not know whether both actions concerned the same customer. An operator who lets agents open their own sessions weakens it. An implementation should not be described as detecting general cumulative risk on the strength of this section. Section 3.12 defines an optional rule that follows a subject across sessions.

### 3.11 approvals (optional capability)

An approval lets one later call proceed although a session rule matches. It does not change the decision on the call that was held.

**What can be approved.** The implementation MUST accept an approval only for an `invoke` held with reason `session_sequence`, where every matching rule is `approvable` and the action would otherwise be allowed unchanged.

**Binding.** An approval MUST be bound to the session, the agent, the hash of the exact action, the policy hash and every session rule that matched. The implementation MUST NOT apply it to anything else.

**Approver.** The approver MUST hold the role named in the obligation and MUST sign the decision with a key registered for that role. The implementation MUST refuse a key that is registered for an agent. The agent MUST NOT be able to approve.

**Informed decision.** The approver's client MUST show the full action and MUST verify that it matches the held action's hash before it signs.

**Single use and expiry.** The implementation MUST use an approval at most once, and MUST NOT use it more than 15 minutes after the decision or after the session ends.

**Re-evaluation.** The implementation MUST evaluate the new call from the beginning. An approval replaces only the session rules it names. A rule with outcome `deny`, or a matching rule that the approval does not name, MUST still apply. Evaluation, use of the approval and the update of the session record MUST be one atomic step.

**Record.** The implementation MUST record the decision before it takes effect, and MUST record the signed decision in the audit event of the call that uses it. A permitted call then counts under 3.10 like any other.

**Limits (informative).** An approval shows that a registered key was used. It does not show which person used it, or that the approver is independent of the person who opened the session. An implementation may keep a declined call blocked for the rest of the session, and may refuse a decision on a held call when the matching rules have changed since it was held. When an approval does not cover every matching rule, section 3.10 decides which rule is named: the first matching rule in policy order that has the outcome applied.

### 3.12 subject_rules (optional capability)

A subject rule holds an action that is permitted on its own but not within a set time of another action on the same subject, whichever session or identity performed it.

```yaml
subjects:
  - id: user-account
    label: user account
    match: ascii_case_insensitive    # exact (default) | ascii_case_insensitive
    from:
      reset-user-password: [payload, user]
      change-mfa-device: [payload, user]
subject_rules:
  - id: account-takeover-any-session
    subject: user-account
    first: [reset-user-password]
    then: [change-mfa-device]
    any_order: true                  # optional, default false
    within_hours: 24
    outcome: step_up                 # step_up (default) | deny
    approvable: true                 # optional, true only for step_up
```

**Declaration.** The policy author MUST give each subject a unique `id`, a `label` and a `from` map from declared capabilities to a path in the action. The policy author MUST give each rule an `id` that is unique across `session_rules` and `subject_rules`, a declared `subject`, non-empty `first` and `then` lists of declared capabilities, and an integer `within_hours` from 1 to 720. Every capability in a rule MUST have a path in the `from` map of its subject. A subject path MUST start at `payload`, the signed arguments. The compiler MUST reject a policy that names one capability in rules for more than one subject. The rules for `outcome` and `approvable` are those of 3.10 and 3.11. The compiler MUST reject a policy that breaks any of these conditions. An implementation that does not support `subject_rules` MUST refuse to load a policy that contains it. The compiler MUST reject a policy in which the `resume_path` of a deferral rule and a subject path for the same capability are equal or one contains the other. The same applies to the `path` of any remediation transform and any subject path.

**Reading the subject.** The implementation MUST read the subject from the action it evaluates, at the declared path. The value MUST be a string of 1 to 256 characters without control characters and without white space at either end, or a safe integer from −(2^53 − 1) to 2^53 − 1 inclusive, which is converted to its decimal form. With `ascii_case_insensitive`, the letters A to Z are compared as a to z. No other conversion is applied. In every other case, including a list of values, the implementation MUST deny with `rule_id: R3` and `reason: subject_unreadable`. This applies to `first` and `then` capabilities alike, because an unrecorded first action would hide the pair. On a resumption, the subject MUST be the one in the action as it was originally signed. If the resumed action would hold a different subject, the implementation MUST deny with `reason: subject_unreadable`. If a resumption would change the capability of the signed action, the implementation MUST deny with `reason: subject_unreadable`.

**Subject record.** For each subject, the implementation MUST keep a record of the permitted `invoke` actions named in a rule for it, holding at least an event identifier, the capability, the time of the decision, and whether a later action comes from the same session and identity. The implementation MUST NOT accept this record from the caller. The record MUST NOT contain the subject's value or any payload. The implementation MUST identify the subject by a keyed hash. The implementation MUST delete an entry no later than 24 hours after the longest window that applies to it.

**What counts.** An action counts exactly when it counts under 3.10. If the implementation cannot determine whether an action was permitted, because it stopped before completing the step, the action MUST count. A permitted action whose entry could not be completed MUST continue to count until the entry expires. Only an entry known to be for an action that was not permitted may be removed during recovery.

**Evaluation.** The implementation MUST evaluate subject rules on `invoke` actions, after session rules, and only when the action would otherwise be permitted, deferred, or held only by session rules. A rule matches when the action's capability is in `then`, and an action in `first` on the same subject has counted within the last `within_hours` hours. With `any_order: true`, the rule also matches when the two lists are exchanged. Neither the session nor the identity of the earlier action affects the match. An action does not match itself. A trigger at the exact end of the window counts. When trigger times are equal, the subject record's decision order selects the earlier trigger.

**Outcome.** On a match the implementation MUST return the rule's `outcome` with `rule_id: R3` and `reason: subject_sequence`, and MUST name the matching rule in `subject_rule_id`. For `step_up`, the obligation is that of 3.10. Across session rules and subject rules, the implementation MUST apply `deny` if any matching rule has that outcome. It MUST name the first matching rule that has the outcome applied, taking session rules first and then subject rules, each in policy order, and MUST use the reason that belongs to that rule.

**Approval.** Section 3.11 applies to an `invoke` held with reason `subject_sequence`, other than a resumption. A resumption held by a subject rule stays held. It creates no approval request and uses no approval. The caller can send the action again as a new call. Where 3.11 refers to session rules, it includes subject rules: the approval MUST name every rule of both kinds that matched. If a valid approval covers the action and only subject rules matched, the reason of the resulting `allow` is `subject_sequence_approved`. If a session rule matched as well, it is `session_sequence_approved`.

**Tighten only.** A subject rule MUST NOT make any decision less strict. The implementation MUST NOT apply a transform to avoid a match. A resumed action MUST be evaluated against subject rules at the time it resumes.

**Session required.** The session requirement of 3.10 applies to every capability named in a subject rule.

**Atomicity.** Of two actions on the same subject that match a rule together, the implementation MUST NOT permit both unless an approval covers one of them, however close in time they arrive. The implementation MUST NOT send an action before its decision is in both the session record and the subject record. If the subject record cannot be read or written, the implementation MUST deny with `rule_id: R3` and `reason: subject_record_unavailable`. If the implementation cannot tell whether the session decision was recorded, it MUST deny with `reason: subject_record_unavailable` and MUST NOT repeat the decision.

**Limits (informative).** A subject rule compares the value it is given. If one tool uses a sign-in name and another an email address for the same person, the rule does not connect them, so tools should use one form of identifier. It sees only actions that pass through this deployment, only the pairs the policy names, and only actions on one subject at a time. A slow attacker can wait until the window has passed. A hold tells the calling agent that an earlier action took place on the same subject. Anyone who can perform the first action can cause later holds. An implementation should not be described as detecting account takeover or general cumulative risk on the strength of this section.

### 3.13 approval_rules (optional capability)

An approval rule holds an action that is permitted on its own, because the policy wants a person to decide on this step, on a target that is new, or on a target outside the envelope.

```yaml
subjects:
  - id: mail-address
    label: mail address
    match: ascii_case_insensitive
    from:
      send-email: [payload, to]
    must_be_absent:                    # optional
      send-email: [[payload, cc], [payload, bcc]]
approval_rules:
  - id: new-sign-in-phone
    when: always
    capabilities: [change-mfa-device]
  - id: first-mail
    when: new_target
    capabilities: [send-email]
    subject: mail-address
    known_for_days: 90                 # optional, 1 to 365, default 90
```

**Declaration.** The policy author MUST give each rule an `id` that is unique across `session_rules`, `subject_rules` and `approval_rules`, a non-empty `capabilities` list of declared capabilities, and a `when` of `always`, `new_target` or `off_card_target`. For `new_target` and `off_card_target` the policy author MUST name a declared `subject` that has a path for every listed capability. For `always` the policy author MUST NOT set `subject` or `known_for_days`. `known_for_days` is allowed only for `new_target`. The compiler MUST reject a policy in which one capability is used with more than one subject across `subject_rules` and `approval_rules`. The compiler MUST reject a policy that breaks any of these conditions. An implementation that does not support `approval_rules` MUST refuse to load a policy that contains it. Every approval rule needs the `approvals` capability of 3.11. An empty `approval_rules` list follows the empty `subject_rules` convention and MUST have a `subjects` list. A policy without the new block and an envelope without targets MUST preserve the compiled artifact and hash, decisions and operator text of the previous format.

**Reading the target.** The rules of 3.12 for reading a subject apply, including the denial when it cannot be read. Paths in `must_be_absent` follow the same declaration rules as paths in `from`. Every read of the subject for that capability MUST check those paths. The only accepted values at those paths are a missing key, null, the empty string or the empty list. A string containing a space, zero, false, an empty object or a list containing an empty item MUST result in `deny`, with `rule_id: R3` and `reason: subject_unreadable`. This section's target checks MUST also deny a value containing a Unicode format character (category Cf) with the same reason. A format character in a target declared on the card MUST cause the envelope to be refused. A capability using only §3.12 keeps that section's existing character rules.

**Targets in the envelope.** The accountable owner MAY list targets in the intent envelope, for a capability and a subject. The implementation MUST refuse an envelope that lists a target for a capability that the envelope does not authorize, for an undeclared subject, for a subject without a path for that capability, or with an empty list or a value that 3.12 would not accept. Use `authorized.targets` for these entries. Each key is a capability identifier and its value contains a `subject` identifier and a `values` list. If a subject rule or approval rule uses a subject for that capability, the envelope MUST use that subject. The implementation MUST refuse inconsistent subjects. After opening the session, the implementation MUST keep only keyed target identifiers or commitments to them in the envelope and session state. Histories, exports and logs MUST omit the plain target values. When the envelope lists targets for a capability, the implementation MUST deny an `invoke` of it whose target is not listed, with `rule_id: R3` and `reason: envelope_violation:target`. The target violation is a denial even if `amendment_policy: approval_required`. **Exception.** An `off_card_target` rule can match when the action would otherwise be permitted, deferred or held only by session or subject rules, including when that amendment policy is set. The same exception can hold an otherwise transformed action, without an approval request. When the envelope lists no target for a capability, this paragraph does not apply to it.

**Known target.** A target becomes known only when a signed approval under §3.11 is used to permit an action and the approval names a matching `new_target` rule. The record is scoped to the same capability, the same target and the same `accountable_owner`. An approval that only names other rules MUST NOT create or renew the entry. A listed target and an action permitted without approval also leave the entry unchanged. The implementation MUST use the current policy's `known_for_days` for the comparison. The exact end of the window counts. Once deleted, an entry MUST NOT be restored by a policy change. The implementation MUST identify the target by a keyed hash, MUST NOT accept this fact from the caller, and MUST delete the entry no later than 24 hours after it stops being valid.

**Evaluation.** The implementation MUST evaluate approval rules on `invoke` actions, after subject rules, and only when the action would otherwise be permitted, deferred, transformed, or held only by session or subject rules. An `always` rule matches when it lists the action's capability. A `new_target` rule matches when it lists the capability and the target is not known. An `off_card_target` rule matches when it lists the capability, the envelope lists targets for it, and the target is not among them.

**Outcome.** On a match the implementation MUST return `step_up` with `rule_id: R3`, name the rule in `approval_rule_id`, and use the reason `step_approval`, `new_target` or `off_card_target`. The obligation is that of 3.10. When rules of several kinds match, the implementation MUST name the first one, taking session rules, subject rules and approval rules in this order, each in policy order. A `deny` of any kind goes first.

**Approval.** Section 3.11 applies. The approval MUST name every rule of every kind that matched. If only approval rules matched, the reason of the resulting `allow` is `step_approved`. If rules of another kind matched as well, the reason is the one that 3.12 gives. Where the action would otherwise be deferred or transformed, the implementation MUST hold it and MUST NOT create an approval request. An incomplete invoke held under this section MUST NOT receive a resume token. It may be sent again as a new call when complete. A resumption held by an approval rule stays held and creates no approval request.

**Tighten only.** Compared with the same policy and envelope without approval rules and without targets, no decision becomes less strict.

**Session required, atomicity.** The requirements of 3.12 apply. If the record of known targets cannot be read or written, the implementation MUST deny with `rule_id: R3` and `reason: subject_record_unavailable`. If writing knowledge fails after the approval was used, the implementation MUST keep the approval spent, MUST NOT send the action, and MUST tell the agent that the approval was spent and the call was not sent.

**Approver display.** After checking the signed action hash, the client MUST show the tool and its policy description, the target label and exact value from the call, and whether it is new, last approved, or outside the job card where that status applies. The client MUST mark each non-ASCII character with its code point, retaining the spelling in the signed arguments. It MUST show one line for each matching rule, decision time remaining, and card actions remaining. Show the complete call arguments after these items. Show technical identifiers last, under a separate heading. The agent MUST NOT be shown the card's list or the known-target record.

**Limits (informative).** The rule compares the value at one path. A target in another field, in the text or behind a link is not seen unless the tool is described so. Two spellings of one address are two targets. One approval for a new target opens that target for this tool until the window closes, for all agents with the same accountable role and with any content. Use `always` for one approval per call. A second recipient in a field the policy does not name is outside the comparison. Known says a person approved the target once. It says nothing about whether the next content is harmless. An implementation should not be described as preventing data leaks or fraud on the strength of this section.

## 4. The five canonical rules (decision order)

The implementation MUST evaluate rules top-down. The implementation MUST give precedence to the first denying match. The implementation MUST close by default.

1. **R1 Identity (E1/A1):** the implementation MUST deny an invocation with a missing or unverified identity, recording `rule_id: E1` and `reason: identity_unverified`. The compiler rejects a missing accountable-owner binding (§3.3). The reference gateway's internal Rego evaluator retains `R1/unbound_identity` for an unknown policy identity, but the invocation path authenticates the identity before invoking that evaluator.
2. **R2 Discovery + source trust (E3/A4):** the implementation MUST return only capabilities where tier ≥ discover_min_tier AND source ∈ trusted_sources at discovery. At invocation the implementation MUST recheck source trust before R3. The implementation MUST deny an untrusted source with `untrusted_source` before R3 is reached. (Locks the S-R2-04 / S-R3-04 precedence — see conformance v0.2.1.)
3. **R3 Tier (E2/A2):** for an approvable invocation with agent.tier < capability.required_tier, the implementation MUST return `step_up` with `tier_escalation` and an obligation (§3.8). For an under-tier invocation without an approval path, the implementation MUST deny. The implementation MUST take tier from the policy binding, never from payload. See §3.10 for optional session rules, §3.11 for approvals, §3.12 for optional subject rules, and §3.13 for optional step and target holds.
4. **R4 Egress (CANON):** the implementation MUST start with `p(zone)` for the calling identity's policy-bound endpoint. The caller MAY supply `crossing_egress_tier` as a tightening tag. For a supplied tier, the implementation MUST compute the effective ceiling as `min(p(endpoint.zone), p(action.crossing_egress_tier))`. The implementation MUST use the endpoint ceiling for a missing or null tag. The implementation MUST fail closed for a non-null tag outside the tier vocabulary. The implementation MUST NOT derive the ceiling from the action alone. The implementation MUST fail closed if the policy binding cannot be resolved. If `effective_p(response)` (§3.7) exceeds the effective ceiling, the implementation MUST deny with `egress_violation` unless a declared remediation transform narrows the action enough to pass (§3.9). When such a transform succeeds, the implementation MUST return `modify` with `transform_applied`. The implementation MUST record `detector_id` when a detector raised protection.
5. **R5 Continuity (V3):** On suspension, the implementation MUST reroute to an equal-or-stricter (equal-or-higher-p) fallback. The implementation MUST deny with `undeclared_fallback` if the signal names a target not declared in policy. Otherwise, if no fallback is declared, the implementation MUST deny with `no_fallback`. If fallbacks are declared but none qualifies, the implementation MUST deny with `no_valid_fallback`.
   Authenticating the endpoint suspension signal is tracked under G2.3b and is outside this revision's scope.

These five are the conformance backbone (D3). With §8 ratified and the tier direction corrected, a conforming implementation MUST pass S-R4-03 (see conformance v0.2.1).

The implementation MUST treat an explicit `null` tightening tag as equivalent to an omitted tag, applying the endpoint ceiling. This matches the audit specification's nullable-field convention.

## 5. Worked example A — permissive dev policy
```yaml
apiVersion: contextboundary/v0
kind: BoundaryPolicy
metadata: {name: dev, description: loose local, default_decision: step_up, default_approver_role: role:developer}
tiers: [{id: T0},{id: T1},{id: T2}]
egress_tiers: [{id: I},{id: II},{id: III}]     # canon: I most protected
egress_detectors: []
identities:
  - id: agent:dev
    accountable_owner: role:developer
    autonomy_tier: T2
    trusted_sources: [mcp:self]
    endpoint: endpoint:local
capabilities:
  - {id: tool:read-public, source: mcp:self, required_tier: T0, discover_min_tier: T0, egress_tier: III, requires_approval: false}  # surfaces public data (least sensitive)
  - {id: tool:write-file,  source: mcp:self, required_tier: T1, discover_min_tier: T1, egress_tier: II,  requires_approval: false}
endpoints:
  - {id: endpoint:local, continuity_class: domestic, zone: II, fallbacks: []}
audit: {emit: [agent_id, accountable_owner, tier_in_force, action, decision, rule_id], sink: console}
```

## 6. Worked example B — strict prod policy
```yaml
apiVersion: contextboundary/v0
kind: BoundaryPolicy
metadata: {name: prod, description: strict run estate, default_decision: deny}
tiers: [{id: T0},{id: T1},{id: T2},{id: T3}]
egress_tiers: [{id: I},{id: II},{id: III}]     # canon: I most protected
egress_detectors:
  - {id: det:credential-pattern, description: key/credential shapes, match: credential-patterns, min_tier: I}
identities:
  - id: agent:run-l1
    accountable_owner: role:run-lead-apac
    autonomy_tier: T1
    trusted_sources: [mcp:self]
    endpoint: endpoint:primary
capabilities:
  - {id: tool:triage-alert, source: mcp:self,   required_tier: T1, discover_min_tier: T1, egress_tier: II, requires_approval: false}
  - {id: tool:apply-change, source: mcp:self,   required_tier: T3, discover_min_tier: T2, egress_tier: II, requires_approval: true}
  - {id: tool:read-secrets, source: mcp:vendor, required_tier: T3, discover_min_tier: T3, egress_tier: I,  requires_approval: true}  # CANON: secrets = Tier I (was III in v0.1/v0.2)
endpoints:
  - {id: endpoint:primary,   continuity_class: export-exposed, zone: II, fallbacks: [endpoint:secondary]}
  - {id: endpoint:secondary, continuity_class: domestic,       zone: II, fallbacks: []}
audit: {emit: [agent_id, accountable_owner, tier_in_force, action, decision, rule_id, egress_tier_seen, detector_id, obligation, timestamp], sink: analytics-engine}
```
In B, agent:run-l1 (T1): cannot see `read-secrets` (discover_min_tier T3 + source not trusted); can see but not invoke `apply-change` without approval (needs T3); can use `triage-alert`. And if any capability's response contains a credential-shaped payload, det:credential-pattern raises effective protection to Tier I (p3); crossing a Tier-II ceiling (p2) → R4 denies. That is the whole thesis in one policy.

## 7. JSON Schema (validation, abridged)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["apiVersion","kind","metadata","tiers","identities","capabilities","endpoints"],
  "properties": {
    "apiVersion": {"const": "contextboundary/v0"},
    "kind": {"const": "BoundaryPolicy"},
    "metadata": {"type":"object","required":["name","default_decision"],
      "properties":{"default_decision":{"enum":["deny","step_up","approve"]},"default_approver_role":{"type":"string"}},
      "allOf":[{"if":{"properties":{"default_decision":{"const":"step_up"}},"required":["default_decision"]},"then":{"required":["default_approver_role"]}}]},
    "tiers": {"type":"array","minItems":1,"items":{"type":"object","required":["id"],
      "properties":{"domain":false}}},
    "egress_tiers": {"type":"array","items":{"type":"object","required":["id"],
      "properties":{"id":{"enum":["I","II","III"]}}}},
    "egress_detectors": {"type":"array","items":{"type":"object",
      "required":["id","description","match","min_tier"],
      "properties":{
        "id":{"type":"string"},
        "description":{"type":"string"},
        "match":{"type":"string"},
        "min_tier":{"enum":["I","II","III"]}}}},
    "identities": {"type":"array","items":{"type":"object",
      "required":["id","accountable_owner","autonomy_tier","endpoint"],
      "properties":{
        "endpoint":{"type":"string","minLength":1},
        "trusted_sources":{"type":"array","items":{"type":"string","pattern":"^[^*?]+$"}}}}},
    "capabilities": {"type":"array","items":{"type":"object",
      "required":["id","source","required_tier","discover_min_tier","egress_tier"],
      "properties":{"egress_tier":{"enum":["I","II","III"]}}}},
    "session_rules": {"type":"array","items":{"type":"object",
      "required":["id","first","then"],
      "properties":{
        "id":{"type":"string","minLength":1},
        "description":{"type":"string"},
        "first":{"type":"array","minItems":1,"items":{"type":"string"}},
        "then":{"type":"array","minItems":1,"items":{"type":"string"}},
        "outcome":{"enum":["step_up","deny"],"default":"step_up"},
        "approvable":{"type":"boolean"}}}},
    "subjects": {"type":"array","items":{"type":"object","required":["id","label","from"],
      "properties":{
        "id":{"type":"string","minLength":1},
        "label":{"type":"string","minLength":1},
        "match":{"enum":["exact","ascii_case_insensitive"],"default":"exact"},
        "from":{"type":"object","additionalProperties":{"type":"array","minItems":1,
          "items":{"type":["string","integer"]}}},
        "must_be_absent":{"type":"object","additionalProperties":{"type":"array","minItems":1,
          "items":{"type":"array","minItems":1,"items":{"type":["string","integer"]}}}}}}},
    "subject_rules": {"type":"array","items":{"type":"object","required":["id","subject","first","then","within_hours"],
      "properties":{
        "id":{"type":"string","minLength":1},
        "subject":{"type":"string","minLength":1},
        "first":{"type":"array","minItems":1,"items":{"type":"string"}},
        "then":{"type":"array","minItems":1,"items":{"type":"string"}},
        "any_order":{"type":"boolean","default":false},
        "within_hours":{"type":"integer","minimum":1,"maximum":720},
        "outcome":{"enum":["step_up","deny"],"default":"step_up"},
        "approvable":{"type":"boolean"}}}},
    "approval_rules": {"type":"array","items":{"type":"object","required":["id","when","capabilities"],
      "properties":{
        "id":{"type":"string","minLength":1},
        "when":{"enum":["always","new_target","off_card_target"]},
        "capabilities":{"type":"array","minItems":1,"items":{"type":"string"}},
        "subject":{"type":"string","minLength":1},
        "known_for_days":{"type":"integer","minimum":1,"maximum":365,"default":90}}}},
    "endpoints": {"type":"array","items":{"type":"object",
      "required":["id","continuity_class","zone"]}}
  }
}
```
Validation rules:
- The compiler MUST validate approval rules, subject absence paths, and cross-rule subject and identifier uniqueness (§3.13). The gateway MUST validate owner-declared targets against those subjects at session opening.
- The compiler MUST validate subject declarations and subject rules, including cross-references and path overlaps (§3.12).
- The compiler MUST check unique session rule IDs and resolve `first` and `then` against declared capabilities (§3.10).
- The compiler MUST reject `approvable: true` on a session rule with outcome `deny` and treat `approvable: false` as absent (§3.10).
- The compiler MUST resolve every identity's `endpoint` against the declared endpoint IDs. This cross-reference is outside the abridged schema.
- The schema admits `approve` only as the deprecated source alias (§2). The validator MUST reject a default outside the canonical `deny` and `step_up` vocabulary after source alias normalization. The validator MUST reject `step_up` without `metadata.default_approver_role`.
- The validator MUST reject `tiers[].domain` in v0 (Q1).
- The validator MUST reject wildcard characters in `trusted_sources` items (Q2).
- The validator MUST warn on an empty `trusted_sources` list (Q2). This warning is not expressible in JSON Schema.
- Protection-ordinal direction (§0) is a compiler concern. The compiler MUST map I→p3, II→p2, III→p1 (highest protection = lowest roman). The compiler MUST NOT derive p from array index.

Notes:
- Each `egress_detectors[].match` refers to a named pattern set in the compiler's catalogue. `max_payload_chars` and `patterns` are fields on that set. The compiler resolves the set and derives `min_protection` as specified in §3.7.

## 8. Resolved design questions (ratified 07-08) — unchanged from v0.2
- Q1 tiers: the implementation MUST use a global ordinal ladder (§3.1). `domain` is reserved for v1.
- Q2 trusted_sources: the validator MUST accept exact IDs only (§3.3). The validator MUST warn on an empty list.
- Q3 approval: the implementation MUST record and return an obligation on terminal approval (§3.8). Brokering is Phase C.
- Q4 egress: the implementation MUST use the declared floor (§3.7). Detectors MUST NOT lower protection. The implementation MUST escalate uncertainty. General DLP is outside the scope.

## Changelog
- 2026-12-27 — **v1.2.0.** Optional approvals for a later exact call.
- 2026-12-26 — **v1.1.0.** Optional session rules added in §3.10.
- 2026-12-03 — **v1.0.0.** Released as ContextBoundary 1.0.0. No requirement changed from 0.6.0.
- 2026-12-02 — **v0.6.0.** G3: `step_up` replaces `approve` (A02-3, A04-5), with `approve` kept as a deprecated source alias; a `step_up` default holds unmatched actions under `metadata.default_approver_role` (A04-6); R5 names three denial codes (A04-3). Drafted by Hanuman, finalised by Chanakya.
- 2026-12-02 — **v0.5.0.** G2.8 BCP 14 keyword pass: every requirement carries one keyword and a named subject (implementation, compiler, validator, policy author, caller); examples, notes and the changelog are declared informative. No requirement added or removed; no intended strength change. Three strength questions resolved: closed by default is MUST NOT allow; `default_decision` MUST be `deny` or `approve`; the detector set SHOULD stay small. R1 identity outcome aligned with the gateway (A02-5: `E1`/`identity_unverified`). Drafted by Hanuman, finalised by Chanakya.
- 2026-12-01 — **v0.4.0.** Breaking: identities require a declared receiving endpoint (`identities[].endpoint`). R4 derives the response ceiling from that endpoint's zone; an action-supplied `crossing_egress_tier` can only tighten it, and `null` equals omitted. Fixes the caller-supplied ceiling (G2.3; external reviews Kimi 1.1, Astra B01). Option B, an explicit `crossings:` block, is parked.
- 2026-12-01 — **v0.3.1.** Editorial: §0 and §3.2 tier descriptions follow the 2026-12-01 Egress Tier decision (context-stack DECISIONS): Tier I never leaves by default; Tier II anonymised or aggregated, with consent or contractual basis. No rule or mechanism changed.
- 2026-12-01 — **v0.3.0.** §3.7 defines the `det:credential-pattern` baseline (three patterns, verbatim from the reference gateway), the ECMAScript regex dialect, text extraction, the 65,536 UTF-16 code-unit bound, uncertainty-as-match, an evaluation bound for added patterns, and which `detector_id` is recorded. Known gaps (no normalisation or decoding) are stated. §6 example B names the real pattern set. §7 detector schema updated. BCP 14 boilerplate added. Breaking: `det:pii-shape` removed from the defined set (planned). Drafted by Hanuman, finalised by Chanakya.
- 2026-09-20 — **v0.2.2.** §3.9 added: the closed five-value decision vocabulary, the three-transform remediation allowlist (`strip_field`, `redact_match`, `clamp_tier`) with its narrowing-only and no-silent-no-op invariants, and deferral. §3.6 decision enum and R4 updated to match. The section documents behaviour the reference gateway already implemented and no specification stated; the version bump and this entry were omitted when it was added and are recorded here. Scope note corrected: `defer` is exercised by no scenario in the conformance corpus.
- 2026-07-09 — **v0.2.1. Egress-tier direction corrected to canon (context-stack GLOSSARY / ContextBoundary CLAUDE.md: Tier I most restrictive, DO NOT INVERT).** v0.1 and v0.2 inverted it (I=freely-crossable) — an implementation error flagged by the 07-09 build log (ambiguity #2). Added §0 protection ordinal to fix direction unambiguously; §3.2 relabelled; capability.egress_tier reinterpreted as sensitivity floor; §3.7 detectors escalate toward Tier I (credential min_tier I, not III); R4 restated as "data more protected than crossing ceiling → deny"; Example B read-secrets → Tier I, detector → Tier I; compiler must map I→p3 explicitly. All other v0.2 content unchanged. This update replaces the v0.2/v0.1 files currently in docs/.
- 2026-07-09 — v0.2 (superseded). §8 folded in: egress_detectors, obligation shape, domain reserved, wildcard rejection. Contained the tier inversion.
- 2026-07-08 — v0.1 (superseded). Full shape, 5 rules, 2 examples, JSON Schema. Contained the tier inversion.
