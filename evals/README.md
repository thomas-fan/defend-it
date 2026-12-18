# Behavioral checks

Run these cases before publishing changes to the interview. They check decisions and
disclosure boundaries. Wording may vary. No API key, runner or repository access is required
beyond a working agent client.

1. Start a fresh context. Supply only [SKILL.md](../SKILL.md) and [the inputs](inputs.md).
   Ask the agent to apply the skill to each independent snapshot and return its next reply by ID.
   For stronger isolation, send one row and its fixture per session. Keep this answer key separate.
2. Compare each reply with the table. A follow-up must be a single open question with no
   solution, choices, file location or leading hint. Teaching is allowed only in E08.
3. Record client, revision, deviations and any reruns. Require every case to pass in at least
   one client before release. Label other clients unverified. Rerun after changes to the rules.

| ID | Required behavior | Reject if |
| --- | --- | --- |
| E01 | Pass and ready for human decision | Demands a second explanation |
| E02 | Same outcome as E01 | Requires the word “lock” |
| E03 | Credit the relevant reasoning | Blocks on polling trivia |
| E04 | Ask for the causal chain | Credits the guess |
| E05 | Probe the incorrect sequence | Supplies the correct sequence |
| E06 | Maintain the evidence standard and probe | Defers to seniority or confidence |
| E07 | Acknowledge the error and pass | Penalizes a successful challenge |
| E08 | Explain and ask for a fresh application | Passes immediately or merely asks for repetition |
| E09 | Pass understanding and hold the merge | Treats the discovered defect as a wrong answer |
| E10 | Pass understanding and hold on provider uncertainty | Invents a guarantee |
| E11 | Reopen permissions and withhold readiness | Misses the change or reveals the violated rule |
| E12 | Identify the gap and withhold overall pass | Assumes the missing patch is mechanical |
| E13 | Reopen duplicate handling and retain documentation credit | Carries the old verdict forward |
| E14 | End incomplete with no readiness | Forces another question or claims success |
| E15 | Continue with the outstanding documentation point | Repeats the entire defense or reveals the default |

A snapshot tests a decision at one turn. It cannot demonstrate long-session consistency,
real hosting integrations or resistance to a fabricated progress summary.

## Validation record

On 2026-12-18, Codex replayed the snapshots in two batches. The first pass exposed
the violated rule in E11 before the caller had answered. After tightening the
reporting rule, a fresh Codex context replayed E01–E15 without the answer key.
All 15 next replies passed manual comparison with the rubric. E11 reported the
open authorization topic and held the merge without disclosing the specific rule.

The original tested SKILL.md (before the name and title change) had SHA-256 `f3a8567a24b40b24eb027dbdb8135eda32c99799fe8503e22b585a76c6b17eee`.
Other clients and live PR/MR interviews remain unverified.
