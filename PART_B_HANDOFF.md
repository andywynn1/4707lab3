# Part B handoff

Branch `part-b`, built on top of `part-a`. Code files:

- `src/backend/optimizer/path/joinpath.c`
- `src/include/nodes/pathnodes.h`

After a build, git may also show `src/backend/nodes/outfuncs.funcs.c` as modified. The build generates that file from `pathnodes.h`, and the repo tracks the copy from the original source. It is not part of our change: don't commit it and don't submit it. The code compiles either way.

## What Part B does

`pathnodes.h`
- Adds `int joinrot_choice` at the end of `RelOptInfo`. It stores the algorithm assigned to a join. 0 means not assigned yet. `makeNode()` zeroes a new `RelOptInfo`, so every join starts unassigned.

`joinpath.c`
- Adds `JOINROT_UNASSIGNED = 0` to Part A's `JoinRotChoice` enum.
- `joinrot_sequence[6]` holds the rotation: Merge, Hash, Merge, Nested Loop, Merge, Hash.
- `static int joinrot_joins_planned` counts joins planned so far. It is `static`, so it keeps its value between queries. Each psql session has its own backend process, so a new session starts again at join 1.
- `get_join_choice(joinrel)` replaces Part A's stub. The first call for a joinrel takes `joinrot_sequence[count % 6]`, advances the counter, stores the choice in `joinrel->joinrot_choice` and prints the line. Later calls for the same joinrel return the stored choice. This matters because the planner calls `add_paths_to_joinrel` once per input order (A,B and B,A) and calls the `try_*_path` functions many times for one join.
- `add_paths_to_joinrel` calls `get_join_choice(joinrel)` once at the start, so the line is printed once per join, when the planner starts on it.
- Prints with `ereport(INFO, ...)`. psql always shows INFO, whatever `client_min_messages` is, and it appears right above the plan:

```
INFO:  [JOINROT] join 1: Merge Join
```

The name printed is the plan node name EXPLAIN uses (`Merge Join`, `Hash Join`, `Nested Loop`), so it can be matched directly against the top node of the plan.

## For C: what was tested

Built on macOS with `./configure --prefix=$W$/install --without-icu`, then `make`, `make install`, then `make clean`, `make` and `make install` again. No compiler warnings. ICU isn't installed on that Mac, which is why it needs `--without-icu`. The handout's configure line with no flags should work on a machine with ICU installed. PG16 no longer prints "All of PostgreSQL successfully made" or "installation complete". Exit status 0 means it worked.

`airport.sql` loaded with no errors except `database "demo" does not exist` from its first `DROP DATABASE`, which is expected on a first load. Its foreign keys are commented out, so loading runs no joins and uses no numbers.

The four lab queries, in turn, 3 times each, in one fresh session. Every [JOINROT] line matches the top node of the plan printed after it:

| Join # | Query | [JOINROT] / top node |
|---|---|---|
| 1 | Q1 ticket_flights-flights | Merge Join |
| 2 | Q2 tickets-bookings | Hash Join |
| 3 | Q3 tickets-ticket_flights | Merge Join |
| 4 | Q4 flights-boarding_passes | Nested Loop |
| 5 | Q1 | Merge Join |
| 6 | Q2 | Hash Join |
| 7 | Q3 | Merge Join |
| 8 | Q4 | Hash Join |
| 9 | Q1 | Merge Join |
| 10 | Q2 | Nested Loop |
| 11 | Q3 | Merge Join |
| 12 | Q4 | Hash Join |

Q3 can show `Gather` + `Parallel Seq Scan` under the join. That is one input to the join and is fine. The top node is still the join.

Other checks:
- A new psql session starts again at join 1.
- A query with no join prints nothing and uses no number.
- A 3-table join (tickets, ticket_flights, flights) printed 3 lines. The planner built 3 joins ({t,tf}, {tf,f}, {t,tf,f}) and each one counts. The final plan used 2 of them: the top node matched the last line, and the inner join matched the first. The {tf,f} join was planned and then thrown away.

## Known limit (same as Part A)

A join with no `=` condition (for example `ON f.aircraft_code < a.aircraft_code`) fails with `could not devise a query plan for the given query` when its turn is Merge or Hash. The number is still used and the session keeps running. No nested loop fallback has been added yet. That is still a group decision.
