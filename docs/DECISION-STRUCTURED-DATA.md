# Decision: structured data in pico — extend the rule model, do not adopt a structured shell

**Recorded 2026-12-16 by the integration plan (P3-04). Owner: DR SOHIL MOMIN.**
**Status: decided. Re-open only with an ADR.**

## The question

The plan asked for a decision between two futures for pico's data path:

| Option | What it means |
|---|---|
| **A** — adopt [nushell](https://github.com/nushell/nushell)-style tables | a pipeline language where everything is a table, with `where`, `select`, `group-by`, `join` as first-class words |
| **B** — extend the existing rule model | keep CSV and sqlite as the storage, and grow the commands and the trigger DSL that already exist |

## The decision

**B.** Extend what is there. Option A would add a second language for a job the first one already
does, in a program whose whole shape is one binary and one rule file.

## What pico already does, read from the code and `docs/COMMANDS.md`

| Capability | Command | Notes |
|---|---|---|
| Load | `importcsv PATH TABLE` | into `~/.pico/pico.db` (sqlite3), reversible |
| Query | `sql SELECT …` | read-only by construction: only SELECT, WITH and describing pragmas; `PRAGMA writable_schema` refused; 50-row cap |
| Shape | `csv filter`, `csv sort`, `csv join`, `csv pivot` | typed by `:number` / `:text`, so `01` and `1` can be the same key or not, deliberately |
| Aggregate | `csv pivot … sum\|count\|avg\|min\|max … [having] [order by]` | group by any number of columns, with a total |
| Loop | `for each row in PATH.csv then CMD` | `{column}` substituted per row, 200-row cap |
| Show | `chart` | horizontal bars scaled to the maximum |

That is a structured-data pipeline. It is not a *language*, and that is the point: every one of
those commands is a verb in the same grammar as `decide`, `trigger` and `doctor`, capped, listed in
one table, and testable without a parser.

## Why not nushell

| Reason | Detail |
|---|---|
| **A second grammar for one job** | pico's commands are already table-shaped. Adding `where`/`select`/`group-by` as a new language means two ways to filter a CSV, and the documentation has to say which to use |
| **It is a shell** | nushell is a shell first. pico is a personal automation binary whose rules fire on a timer; a shell brings job control, environment and process semantics nobody asked for, and a much larger surface to keep offline-safe |
| **The caps are the product** | every pico data command has a row cap (50, 200) and a read-only guarantee. Those caps are why the tool is safe to let a rule drive. A general pipeline language would either inherit none of that or have to re-implement it |
| **Offline and single-binary** | pico ships as one install with no service. nushell is another binary to place, version and explain |
| **What A would actually buy** | mostly ergonomics — `where age > 30` instead of `csv filter age>30`. That is a nice-to-have, and it is available inside option B by adding words, not a language |

## What B commits us to

1. **New data words follow the existing shape**: a verb, a typed column argument (`:number` /
   `:text`), a row cap, and a line in `docs/COMMANDS.md`. No new grammar.
2. **`sql` stays read-only.** The refusal list is the feature: a rule that can be triggered by a
   file arriving must not be able to write to the database through it.
3. **The pivot is the ceiling, not the floor.** If a future need cannot be expressed as a verb with
   a cap, the answer is a small `sql` query, which is already there — not a new pipeline language.

## What would change this decision

A real workload that the verbs cannot express and `sql` cannot either, appearing more than once.
At that point the honest move is to extend `sql`'s allowlist, not to adopt a shell — and the
decision comes back here with the workload written down.

## Where the alternative was considered and rejected on evidence

The plan listed nushell as the source. Reading it was enough: its value is the language, and the
language is what pico already replaces with a fixed verb list. **Nothing here is a judgement about
nushell's quality** — it is a judgement about what pico is.
