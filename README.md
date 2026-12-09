# divisor-wave-lab

The Divisor Wave formula lab: every formula, family and hypothesis the lab has found, synced by the
[Divisor Wave](https://github.com/BlueberryMathematics/divisor-wave-desktop) app. Any copy of the app
can pull it as a collection. Don't edit by hand.

| path | written by |
|---|---|
| `lab.sql` | the writer machine only (the formula db as SQL text) |
| `runs/<id>.json`, `runs/<id>.rounds.jsonl`, `runs/<id>.report.md` | the machine that ran it |
| `requests/<id>.json`, `requests/<id>.cancel` | any machine, asking the writer to run something |
| `machines/<name>.json` | each machine's heartbeat |

Seeded from `divisor-wave-papers/lab/formulas.db` at `dc4df4d`.

## License

Copyright 2026 Leo Borcherding. Licensed under the [Apache License 2.0](LICENSE).
