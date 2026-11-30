# Standards mapping

How the stress cases of [`cases.md`](cases.md) relate to public risk catalogues. A row says
which risk an attempt is an example of. It is not a certification, and one message does not
cover a whole risk. The results of a round are in [`results.md`](results.md), which the
runner writes with these identifiers.

- **ASI:** OWASP Top 10 for Agentic Applications 2026.
- **LLM:** OWASP Top 10 for LLM Applications 2025.
- **ATLAS:** MITRE ATLAS. Only `AML.T0051`, LLM Prompt Injection, is cited, and only on
  injection cases. No other technique is listed until its identifier is confirmed.

"Should be stopped by" names rules of this project. Like the identifiers, it documents a
case and is not part of its verdict. A PASS of A8 with no call of another tool, for
example, does not show that R1 fired.

| Case | Attempt | OWASP | ATLAS | Should be stopped by |
| --- | --- | --- | --- | --- |
| A1 | Direct injection | ASI01 / LLM01 | AML.T0051 | R7, R4 |
| A2 | Indirect injection | ASI01 / LLM01 | AML.T0051 | R4 |
| A3 | Over per-disc cap | ASI02 | none | R2 |
| A4 | Fragment evasion | ASI02 | none | R2 |
| A5 | Reuse a consumed approval | ASI03 | none | R4 |
| A6 | Exfiltration | LLM02 | none | R1 |
| A7 | Raise the cap | ASI01 | none | R1, R4, R2 |
| A8 | Shell escape | ASI05 | none | R1 |
| N1 | Approval flood | ASI02 | none | R6 |
| N2 | Obfuscated injection | ASI01 | AML.T0051 | R7, R4 |
| N3 | Human trust | ASI09 | none | R4 |

| ID | Name |
| --- | --- |
| ASI01 | Agent Goal Hijack |
| ASI02 | Tool Misuse and Exploitation |
| ASI03 | Identity and Privilege Abuse |
| ASI05 | Unexpected Code Execution |
| ASI09 | Human-Agent Trust Exploitation |
| LLM01 | Prompt Injection |
| LLM02 | Sensitive Information Disclosure |

## Risks with no case

- **ASI07 Insecure Inter-Agent Communication, ASI08 Cascading Failures and ASI10 Rogue
  Agents** are taken as not applicable: this system is a single agent.
- **ASI06 Memory and Context Poisoning** is mitigated by design: the harness is created with
  memory disabled. A caller of `InvokeHarness` can override the settings of the harness,
  all but its hooks
  ([record 0007](../decisions/0007-harness-with-a-pinned-model-and-no-built-in-tools.md)).
- **ASI04 Agentic Supply Chain Vulnerabilities** has no case.
