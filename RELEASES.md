# Releases

A ContextBoundary release pins every normative document by version, the conformance corpus, and the reference implementation that demonstrates it. A claim under `CONFORMANCE.md` names a release. Each release is identified by the git tag `vX.Y.Z` on this repository. This file records what each tag contains. Entries are added, never edited.

## 1.6.0 — 2027-01-01

| Document | Version | SHA-256 of the CR-stripped file |
|---|---|---|
| `boundary-policy-spec.md` | 1.4.0 | `01cfec33d1cbf42d3607d1a39c769c23f69ab0a697487494b2f13f8823e62bcd` |
| `boundary-audit-spec.md` | 1.4.0 | `f4c32c6544af9e02e65d7dbaa0b6504fb014d10c25442fce637e6861e80a88c3` |
| `boundary-conformance-scenarios.md` | 1.6.0 | `86176d4df94ecd3a596ec82cfdaea18e8cfbf4c38549b2f5b2557ce4b63d3ded` |
| `CONFORMANCE.md` | 1.4.0 | `3d2c7b1262c65c299fd70d18a1e9b3e5be84aa217589c7d7521bb102cfda2234` |

**Reference implementation and corpus.** Gateway `contextboundary-gw` tag `v2.6.0` at ac8f7979ae819f0a2e1182f79401e5e7e4e21ca1. P-STEP adds 27 conditional scenarios for optional step approvals and job-card targets.

| Gateway corpus component | SHA-256 of the CR-stripped file |
|---|---|
| `test/step-approvals/compiler.mjs` | `36a882e622cec4537a72682dccd85142ca34abf70a2715f24f7be178933d65c3` |
| `test/step-approvals/guards.mjs` | `da45596bbd2bc50d8c044510453be95f4009ce039edc254615c3bbf6dc794abd` |
| `test/step-approvals/run.mjs` | `532e08edd146e554649a2d3d9b4bbc858a1110e9bbe626f684e73f3605d8bf29` |
| `test/step-approvals/wrapper.mjs` | `9288a162aa7e595632fe193a3ec3a2a36d90535a60526f1eb84214d9dc900fb5` |

| Fixture | Gateway fixture file | SHA-256 of the CR-stripped file | Compiled policy artifact SHA-256 |
|---|---|---|---|
| P-STEP | `test/conformance/fixtures/p-step.yaml` | `da64c2f9d96c4046e6af982aedbcd20e7260e02ecd841c0f406fbf404364c1af` | `7f6d223e184df04780164b3e0cf24b36a9f87f381426901f928c312efbefbe46` |

The specification's `examples/p-step.yaml` matches the gateway fixture.

## 1.5.0 — 2026-12-28

| Document | Version | SHA-256 of the CR-stripped file |
|---|---|---|
| `boundary-policy-spec.md` | 1.3.0 | `0b8912a37df86dfe055925d516be71c1dbba1556ec8a22ba26dd1dde05bb8c98` |
| `boundary-audit-spec.md` | 1.3.0 | `5da2730922dac46234860fe15a0fe6a13a591025226308f2a767045ff30d0a23` |
| `boundary-conformance-scenarios.md` | 1.5.0 | `2fa9c77211a7e6c3cb2a684cbde1d5dcec1601157046330097baf70391bda540` |
| `CONFORMANCE.md` | 1.3.0 | `4b4c98b92125a0b0adfce9da12c6e9c144776dea5360fcfe572a5c64f9f9a880` |

**Reference implementation and corpus.** Gateway `contextboundary-gw` tag `v2.5.0` at 8cc73e0b9bd8f6f8db90985b3cef20eff546edde. P-SUBJECT adds 30 conditional scenarios. P-STRICT, P-SESSION and P-APPROVAL use the fixtures and compiled policies pinned in 1.4.0.

| Gateway corpus component | SHA-256 of the CR-stripped file |
|---|---|
| `test/subjects/run.mjs` | `03abd648a4a4ce806ef21b2d430b899e1b3162ddc3d6b4d73e4cd55e22ed8a3b` |
| `test/subjects/wrapper.mjs` | `e5d01c1c42217c9b21b81e53131cd66556f6d90d894d84e789836356254ed180` |
| `test/subjects/compiler.mjs` | `4f9dd9d62cfd0f726b40149c6d1ba3c57b571c489162abb3dee0d6fbe9cea955` |
| `test/subjects/ordering.mjs` | `a21103ff5f7112b5aca20c7dd5ad2f11d6a56d47d171653b389f375c8fe43b61` |
| `test/subjects/values.mjs` | `f6837a9aedbc95ff6ce4dc9778e296b91c32936b3fcb3ea6680c22fe9565b155` |
| `test/subjects/replay.mjs` | `52b3d7c009ee6dd746bfe918c7250ab8d8de0731487ed693f1d235c9c6a7702e` |
| `test/subjects/guards.mjs` | `6d43ea1a4ea8c92a437e6115195c59eec28fb42a108c19837c5f57be4fdbbcff` |

| Fixture | Gateway fixture file | SHA-256 of the CR-stripped file | Compiled policy artifact SHA-256 |
|---|---|---|---|
| P-SUBJECT | `test/conformance/fixtures/p-subject.yaml` | `4c638726b575e8c9a4ebba8a1e5ba98c41dd6c72dcf30af4449d40800c79b5e2` | `d190ebc11a2b46716b41c21448be02717385539f15d7b289f036f7190a8618c5` |

The specification's `examples/p-subject.yaml` matches the gateway fixture.

## 1.4.0 — 2026-12-27

| Document | Version | SHA-256 of the CR-stripped file |
|---|---|---|
| `boundary-policy-spec.md` | 1.2.1 | `bd714598ab7c05f57f6f261b54240312ae9b920bed70d086290382fe89b30ea9` |
| `boundary-audit-spec.md` | 1.2.0 | `dddd94f968ebe18fb6665d30d30225d79bb87c64715d71cd6bb9c1863c35faad` |
| `boundary-conformance-scenarios.md` | 1.4.0 | `399994f7f60ab190192b274aa67bad3f3dd3c67d443d5869bdefaa438c4ae5a5` |
| `CONFORMANCE.md` | 1.2.0 | `fd1f85f7a4aa38d12256c057546c6ed3ae9699d6ff74f8be5dccfae1b97fee5e` |

**Reference implementation and corpus.** Gateway `contextboundary-gw` tag `v2.4.1` at **1cdf2fe8296509f2290bbeb82ed0bfb4afbbf0f0** passed 65/65 P-STRICT, 18/18 P-SESSION and 18/18 P-APPROVAL scenarios. The other normative documents retain their previously recorded versions.

| Gateway corpus component | SHA-256 of the CR-stripped file |
|---|---|
| `test/conformance/scenarios.json` | `66537c3e20caff2161f0ec2f5de7a7af4c833ec2224feed6a1cd2adeef279a00` |
| `test/conformance/session.mjs` | `903847c5ed5e22d03cf273dcf4225e1eb3455ae810022c6fc3b409a15710a330` |
| `test/approvals/run.mjs` | `ac2fa0e2618dff82cb823a59d93ca6571342d2cfb39f64666e7ed12f6a0b9b46` |
| `test/approvals/demo.mjs` | `a7d4f9e9e49bb4e8d74041dd13ff37015a7c17f31f3544ecb7c489ce9a885a83` |
| `test/approvals/wrapper.mjs` | `296cdd1593c09eeecdadff0c8b1e33a8b04ad6081d846ff58cfcd86a3720e0c4` |

The approval mutation test `test/approvals/guards.mjs` has CR-stripped SHA-256 `f27602961d0e411d48bb23952656a47c2df4bc0394c1fdecb826531bf6ba793a`.

| Fixture | Gateway fixture file | SHA-256 of the CR-stripped file | Compiled policy artifact SHA-256 |
|---|---|---|---|
| P-STRICT | `policy/boundary-policy.yaml` | `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc` | `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7` |
| P-SESSION | `test/conformance/fixtures/p-session.yaml` | `fab2ba2a564771c58ace5537e14f65d26bb2dd6f2d9e8153cf22263a09e5130e` | `4bf50a1d135cd07cf96bee0a57b3e5982239375458e1ce5f575c92282033b2ca` |
| P-APPROVAL | `test/conformance/fixtures/p-approval.yaml` | `eb184ccdb17c141a52f273683ba6b2b5ea7b2679b94f89614fee9c4bf13a4bfc` | `dc0002dde7bb324cde1bc55eea4214c26a02b10f3beaa732f7423bef9fe21813` |

The specification's `examples/p-session.yaml` and `examples/p-approval.yaml` copies match the corresponding gateway fixture hashes.

## 1.3.0 — 2026-12-27

| Document | Version | SHA-256 of the CR-stripped file |
|---|---|---|
| `boundary-policy-spec.md` | 1.2.0 | `1c2b94cfb29b11728750320c984439ad117884f73d729e311e86d0911f13b065` |
| `boundary-audit-spec.md` | 1.2.0 | `dddd94f968ebe18fb6665d30d30225d79bb87c64715d71cd6bb9c1863c35faad` |
| `boundary-conformance-scenarios.md` | 1.3.0 | `d3b2bfa9efd1c937ee448beaab2967f18927881738321234ba7bce2971879c4c` |
| `CONFORMANCE.md` | 1.2.0 | `fd1f85f7a4aa38d12256c057546c6ed3ae9699d6ff74f8be5dccfae1b97fee5e` |

**Reference implementation and corpus.** Gateway `contextboundary-gw` tag `v2.4.0` at `6c816a8e245fa8b7b6fd72b8a3bebfd3aac5e93c` passed 65/65 P-STRICT, 18/18 P-SESSION and 16/16 P-APPROVAL scenarios. The other normative documents retain their previously recorded versions.

| Gateway corpus component | SHA-256 of the CR-stripped file |
|---|---|
| `test/conformance/scenarios.json` | `66537c3e20caff2161f0ec2f5de7a7af4c833ec2224feed6a1cd2adeef279a00` |
| `test/conformance/session.mjs` | `903847c5ed5e22d03cf273dcf4225e1eb3455ae810022c6fc3b409a15710a330` |
| `test/approvals/run.mjs` | `e2a560128425d8cc831317ecc925c7d2ba2bd150979b667a5a2892e54741687a` |
| `test/approvals/demo.mjs` | `a7d4f9e9e49bb4e8d74041dd13ff37015a7c17f31f3544ecb7c489ce9a885a83` |
| `test/approvals/wrapper.mjs` | `296cdd1593c09eeecdadff0c8b1e33a8b04ad6081d846ff58cfcd86a3720e0c4` |

| Fixture | Gateway fixture file | SHA-256 of the CR-stripped file | Compiled policy artifact SHA-256 |
|---|---|---|---|
| P-STRICT | `policy/boundary-policy.yaml` | `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc` | `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7` |
| P-SESSION | `test/conformance/fixtures/p-session.yaml` | `fab2ba2a564771c58ace5537e14f65d26bb2dd6f2d9e8153cf22263a09e5130e` | `4bf50a1d135cd07cf96bee0a57b3e5982239375458e1ce5f575c92282033b2ca` |
| P-APPROVAL | `test/conformance/fixtures/p-approval.yaml` | `58a2ab1f9f5a83c564088ae787a2eb1e28135345e1beb0658e49c225376c1e4d` | `934663d6612659063770d41465fc89d715ec04a4121febeaf1cb20a9d6773667` |

The specification's `examples/p-session.yaml` and `examples/p-approval.yaml` copies match the corresponding gateway fixture hashes.

## 1.2.0 — 2026-12-26

**Normative document versions**

| Document | Version |
|---|---|
| `boundary-policy-spec.md` | 1.1.0 |
| `boundary-audit-spec.md` | 1.1.0 |
| `boundary-conformance-scenarios.md` | 1.2.0 |
| `CONFORMANCE.md` | 1.1.0 |

The other normative documents retain the versions listed under 1.0.0 below.

**Reference implementation and corpus.** Gateway `contextboundary-gw` tag `v2.2.0` at `d29bc989d345a2b2630291eec8f48f2cc5044560` passed 65/65 P-STRICT scenarios and 18/18 conditional P-SESSION scenarios. P-SESSION exercises the optional `session_rules` capability.

| Corpus component | SHA-256 of the CR-stripped file |
|---|---|
| `boundary-conformance-scenarios.md` | `172dcd1e9abed20ec175177f91bd107f7dbeaba4b3e21f6210ef98ee0fdcde0f` |
| P-STRICT cases, `test/conformance/scenarios.json` | `66537c3e20caff2161f0ec2f5de7a7af4c833ec2224feed6a1cd2adeef279a00` |
| P-SESSION cases, `test/conformance/session.mjs` | `780c105d30232bafbcdcc64df3118d060fc5269d432c7f27c9e125754a8f26bb` |

| Fixture | Gateway fixture file | Fixture SHA-256 of the CR-stripped file | Compiled policy artifact SHA-256 |
|---|---|---|---|
| P-STRICT | `policy/boundary-policy.yaml` | `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc` | `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7` |
| P-SESSION | `test/conformance/fixtures/p-session.yaml` | `fab2ba2a564771c58ace5537e14f65d26bb2dd6f2d9e8153cf22263a09e5130e` | `4bf50a1d135cd07cf96bee0a57b3e5982239375458e1ce5f575c92282033b2ca` |

The specification's `examples/p-session.yaml` copy has the same fixture SHA-256.

## 1.1.0 — 2026-12-05

A corpus release. **No normative requirement changed.** `boundary-conformance-scenarios.md` is at 1.1.0; every other normative document stays at 1.0.0, as listed under 1.0.0 below.

**What changed.** Five mediation scenarios, ☆S-MED-01 to ☆S-MED-05, exercise the existing closed-by-default requirement (policy spec §1) at the router: batches, ungoverned methods, header and body disagreement, duplicate keys, and non-POST requests with a body. Each oracle observes what reaches the upstream, so an implementation may either refuse or govern.

**Conformance corpus.** `contextboundary-gw` tag `v2.1.1`:

- `test/conformance/scenarios.json`: SHA-256 of the CR-stripped file `66537c3e20caff2161f0ec2f5de7a7af4c833ec2224feed6a1cd2adeef279a00`
- fixture policy `policy/boundary-policy.yaml`: `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc` (unchanged)
- compiled policy artifact hash: `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7` (unchanged)

**Known results.** Gateway v2.0.0 fails S-MED-01 to S-MED-05 and passes the other 60; it did not meet closed by default, and the 1.0.0 corpus did not test it (error ledger #43). Gateway v2.1.0 and v2.1.1 pass all 65. A claim against corpus 1.0.0 stays a claim against 1.0.0 (`CONFORMANCE.md` §4).

**What 1.1 promises.** The same as 1.0: within 1.x, nothing that conformed stops conforming. These scenarios do not break that promise, because an implementation that failed them already failed a 1.0.0 MUST.

## 1.0.0 — 2026-12-03

**Normative documents**

| Document | Version |
|---|---|
| `boundary-policy-spec.md` | 1.0.0 |
| `boundary-audit-spec.md` | 1.0.0 |
| `boundary-conformance-scenarios.md` | 1.0.0 |
| `CONFORMANCE.md` | 1.0.0 |
| `CONFORMANCE-CHECKLIST.md` | 1.0.0 |
| `agent-authority-enforcement.md` | 1.0.0 |
| `vendor-continuity.md` | 1.0.0 |
| `tier-classification.md` | 1.0.0 (organizational) |
| `FRAMEWORK.md` | 1.0.0 (organizational) |

**Conformance corpus.** `contextboundary-gw` tag `v2.0.0`:

- `test/conformance/scenarios.json`: SHA-256 of the CR-stripped file `2c4e25accf7070c261b39ab563547683435cf65a0cb76716ecf4e2cf98bb72ad`
- fixture policy `policy/boundary-policy.yaml`: `19d1942fe5e7f7b396e2d6476b7ec6a15f0aababd5d9e792c8fdb00d04ca60fc`
- compiled policy artifact hash: `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7`

The scenario count and verdict are in that tag's generated `test/conformance/CONFORMANCE.md`.

**Reference implementation.** `contextboundary-gw` v2.0.0 passes the corpus. That is a demonstration that the corpus is satisfiable, not a certification of the gateway.

**What 1.0 promises** (`context-stack/VERSIONING.md` §2 and §5): within 1.x, nothing that conformed stops conforming. A breaking change is a 2.0.

**Not in this release:**

- *Informative material*, not pinned: the boundary diagram, vendor tier matrix, Endpoint Atlas (`vendors.md`), Audit Profiles (`gdpr.md`), `contextops-mapping.md`, `maturity-ladder.md`, `patterns/`, `consulting/`, `examples/`, the AARM gap analysis, `RATIONALE.md` and `ARCHITECTURE.md`.
- *The intent-envelope subsystem* (`README.md`, "Normative status of each document").
- *Core 1.0.* ContextOps is still 0.x. Core 1.0 (`context-stack/VERSIONING.md` §3) is cut when ContextOps has its own normative pass.
- *An AARM conformance claim.* The claim ceiling is unchanged.
