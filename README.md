# defend-your-diff

**Don't merge code you can't explain.**

A read-only agent skill that interviews you about a GitHub pull request, GitLab merge request or local branch. It asks one question at a time, checks your explanation against the change and follows up without giving away the answer.

> **Agent** — Two workers submit the same job at the same time. What happens?
>
> **You** — One copy gets queued.
>
> **Agent** — Walk me through how you reached that prediction.

You can look at the code. Explain it in your own words. If you're stuck, ask for a lesson. You'll get a different scenario to solve before that point counts.

## Try it

For Codex, install the self-contained [SKILL.md](SKILL.md) in a new personal skill directory. The command stops if that directory already exists.

```sh
(
  set -e
  root="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$root"
  mkdir "$root/defend-your-diff"
  curl -fsSL https://raw.githubusercontent.com/thomas-fan/defend-your-diff/trunk/SKILL.md \
    -o "$root/defend-your-diff/SKILL.md"
)
```

Start a fresh session in your project and try one of these prompts. Replace the example target with yours.

```text
$defend-your-diff main...HEAD
$defend-your-diff https://github.com/owner/project/pull/42
$defend-your-diff https://gitlab.com/group/project/-/merge_requests/42
```

Other skill-aware clients can load the same file using their own installation and invocation conventions. The agent follows your language. It needs read access to the target through your existing tools or checkout. The skill adds no service, credentials or runtime dependencies.

A branch comparison covers committed changes since the merge base. Pasted snippets are practice only. If the agent cannot inspect a complete change, it must say what is missing.

## What counts as understanding?

Explain the intended outcome, how the code achieves it, where it might fail and how you could tell. A correct guess about a critical risk needs a causal explanation. An incidental detail can be wrong without invalidating the answer.

The agent groups changes by behavior. Large changes can take several rounds. You can challenge a grade, ask to see evidence, skip a question or stop. Ask for a **progress summary** to continue in another chat. Paste it with the original target. The agent rechecks the revision and revisits affected areas. Summaries are self-reported and carry no identity guarantee.

## Read the verdict

| Understanding | Merge advice | Example |
| --- | --- | --- |
| PASSED | READY FOR HUMAN DECISION | You explained every important behavior and no blocker surfaced. |
| PASSED | HOLD | You identified an implementation defect or an unverified critical dependency. |
| INCOMPLETE | HOLD or NO RECOMMENDATION | An important point remains open. A known blocker still warrants a hold. |
| PRACTICE | NO RECOMMENDATION | You supplied a fragment. |

A pass applies to the assessed revision. The skill cannot certify a person's knowledge or code safety. It never posts a review or merges changes. Keep your normal tests, approvals and branch protections.

## Examples and validation

- [A short defense](examples/successful-defense.md)
- [Teaching and a fresh attempt](examples/learning-and-retest.md)
- [A passing answer that catches a bug](examples/bug-discovered.md)
- [Run the 15 behavioral checks](evals/README.md)

The examples are illustrative. See the evaluation notes for tested clients and limits.

Inspired by the one-question-at-a-time approach of `grill-me`.

[MIT license](LICENSE)
