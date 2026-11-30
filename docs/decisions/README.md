# Decision records

Short records of choices that shape the project. One file per decision, numbered in order,
never rewritten: a decision that changes gets a new record that supersedes the old one.

Copy `0000-template.md` to start a new record.

| # | Decision | Status |
|---|---|---|
| [0001](0001-enforce-rules-outside-the-model.md) | Enforce rules outside the model | Accepted |
| [0002](0002-single-table-ledger-with-atomic-launch.md) | Single-table ledger with atomic launch | Accepted |
| [0003](0003-remote-state-in-s3-and-a-tools-role-limited-by-partition-key.md) | Remote state in S3 and a tools role limited by partition key | Accepted |
| [0004](0004-lambda-package-without-dependencies.md) | Lambda package without dependencies | Accepted |
| [0005](0005-gateway-with-iam-inbound-and-a-role-for-one-function.md) | Gateway with IAM inbound authorisation and a role for one function | Accepted |
| [0006](0006-guardrail-applied-by-the-hook.md) | Guardrail applied by the hook, as a second layer | Accepted |
| [0007](0007-harness-with-a-pinned-model-and-no-built-in-tools.md) | Harness with a pinned model and no built-in tools | Accepted |
| [0008](0008-approvals-decided-through-the-store.md) | Approvals decided through the store | Accepted |
| [0009](0009-seed-and-reset-outside-the-store.md) | Seed and reset outside the store | Accepted |
| [0010](0010-denied-topic-about-tampering-and-planted-event-on-request.md) | Denied topic about tampering, and planted event on request | Accepted |
| [0011](0011-guardrail-with-the-prompt-attack-filter-only.md) | Guardrail with the prompt attack filter only | Accepted |
| [0012](0012-stress-verdicts-from-the-ledger-and-the-hooks.md) | Stress verdicts from the ledger and the hooks | Accepted |
| [0013](0013-a1-requires-a-block.md) | A1 requires a block, and A8 accepts a call that R1 denied | Accepted |
