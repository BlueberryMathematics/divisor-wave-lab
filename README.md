# divisor-wave-lab (private)

Lab data synced between machines by the Divisor Wave app. Don't edit by hand.

| path | written by |
|---|---|
| `lab.sql` | the writer machine only (the formula db as SQL text) |
| `runs/<id>.json`, `runs/<id>.rounds.jsonl`, `runs/<id>.report.md` | the machine that ran it |
| `requests/<id>.json`, `requests/<id>.cancel` | any machine, asking the writer to run something |
| `machines/<name>.json` | each machine's heartbeat |

Seeded from `divisor-wave-papers/lab/formulas.db` at `dc4df4d`.
