# Part A handoff

Branch `part-a`. One code file: `src/backend/optimizer/path/joinpath.c`.

## What Part A does

- Adds `JoinRotChoice` (`JOINROT_MERGE`, `JOINROT_HASH`, `JOINROT_NESTLOOP`).
- Adds `get_join_choice(RelOptInfo *joinrel)`. It is a stub that returns `JOINROT_HASH`.
- `try_nestloop_path`, `try_mergejoin_path` and `try_hashjoin_path` return early unless the join is assigned their type.
- `add_paths_to_joinrel` sets `joinrel->consider_parallel = false`, so no parallel join paths get built and `Gather` does not land above the join.

## For B: replace the stub

- The function is called many times for one join. It must return the same answer every time for the same `joinrel`. Do not advance the counter on every call.
- One option: add a field to `RelOptInfo` in `src/include/nodes/pathnodes.h` where 0 means "not assigned yet". New nodes start zeroed. Assign, advance the counter and print `[JOINROT]` the first time only.
- The counter must be `static` so it lasts across queries in a session.
- With 3+ tables the planner builds joins that never reach the final plan. Decide how to count those.

## Known limit

Hash and merge need an `=` join condition. psql's `\d tablename` runs a join that fails with `could not devise a query plan` when hash or merge is forced. The session keeps running. With the rotation, `\d tablename` will also use up numbers in the sequence. Don't run it before or during the demo. Decide as a group whether to add a nested loop fallback.

## For C: what was tested

Built PostgreSQL 16.0 on Linux (without ICU and readline) and ran `EXPLAIN (COSTS OFF)` on two made-up tables, not `airport.sql`.

| Stub returns | Top plan node |
|---|---|
| `JOINROT_HASH` | Hash Join |
| `JOINROT_MERGE` | Merge Join |
| `JOINROT_NESTLOOP` | Nested Loop |

`initdb` succeeded with each of the three. Still to do: build with the handout steps and run the four lab queries after merging B.
