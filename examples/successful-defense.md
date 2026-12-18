# A short defense

A branch changes which invoices appear in an export.

**Agent** — What problem should this change solve?

**Developer** — Finance wants outstanding invoices only. Paid and void invoices used to inflate the export total.

**Agent** — How would you check the new behavior with a single customer account?

**Developer** — Give it one invoice of each kind plus an overdue invoice. The query includes open and overdue states, so only those two rows should appear. I would check the exported sum against those two balances. The fixture covers both states and excludes paid and void rows.

**Agent** — **PASSED · READY FOR HUMAN DECISION**
`base...export` at `a12bc34`. You covered the purpose, selection rule, boundary cases and total. I inspected the fixture without running it. No blocking issue surfaced. Normal review and CI still apply.
