# Lem-In

A Go program that moves a colony of ants through an underground farm, from
`##start` to `##end`, in **as few turns as possible**.

It reads a map of rooms and tunnels, finds the best set of routes that never
share a room, spreads the ants across them, and prints every move turn by turn.
Only the Go standard library is used.

```text
$ go run . test1.txt
3
##start
1 23 3
2 16 7
...
6-5

L1-3 L3-2
L1-4 L2-3 L3-5
L1-0 L2-4 L3-6
L2-0 L3-0
```

Three ants, two routes, four turns. `L1-3` means "ant 1 moves into room 3".

## Contents

- [The rules](#the-rules)
- [Getting started](#getting-started)
- [Input format](#input-format)
- [Output format](#output-format)
- [How it works](#how-it-works)
- [Error handling](#error-handling)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Authors](#authors)

## The rules

- All ants start in the `##start` room and must all reach the `##end` room.
- Each turn, every ant may move once, through one tunnel, into a free room.
- A room holds **one ant at a time**, except `##start` and `##end`, which
  hold any number.
- The goal is the fewest turns, counted until the last ant arrives.

## Getting started

You need [Go](https://go.dev/dl/) 1.27 or newer.

```bash
go run . test1.txt
```

Or build it once:

```bash
go build -o lem-in .
./lem-in test1.txt
```

The program takes exactly one argument, a `.txt` file. Anything else prints:

```text
Usage: go run . <filename.txt>
```

## Input format

```text
3            ← number of ants (1 or more)
##start      ← the next room is the start
1 23 3       ← a room: name x y
2 16 7
3 16 3
##end        ← the next room is the end
0 9 5
0-4          ← a tunnel between rooms 0 and 4
1-3
# comment    ← lines starting with # are ignored
```

1. **Ants:** the first line is the number of ants, a whole number of 1 or more.
2. **Rooms:** `name x y`. Names can't start with `L` or `#`, and the
   coordinates must be whole numbers. No two rooms may share a name or the same
   coordinates.
3. **Tunnels:** `name1-name2`, joining two existing rooms. Tunnels work both
   ways. A room can't link to itself, and the same tunnel can't be listed
   twice (`a-b` and `b-a` count as the same tunnel).
4. **Order:** all rooms come before any tunnel.
5. **Commands:** exactly one `##start` and one `##end`, each followed directly
   by a room. Any other `##` command is rejected. Lines starting with a single
   `#` are comments and are skipped.
6. **No empty lines.**

## Output format

The program prints the input file back unchanged, then an empty line, then one
line per turn:

```text
L1-3 L3-2
L1-4 L2-3 L3-5
```

Each move is `L<ant>-<room>`: the ant's number and the room it moves into.
Ants that don't move in a turn don't appear on that line, and the number of
lines is the number of turns.

## How it works

```text
 read & validate ──► build graph ──► find best routes ──► assign ants ──► print turns
   (readers/,          (graph.go)       (path.go:            (path.go:       (output.go)
    validation/)                         FindPaths)           Distribute)
```

**1. Read and validate.** The file is checked line by line against every rule
above. The first broken rule stops the program with an error message.

**2. Build the graph.** Rooms become nodes and tunnels become two-way edges.

**3. Find the best routes.** This is the heart of the program. Sending every
ant down the shortest path is slow, because they queue up behind each other.
Using several routes at once is faster, but the routes can't share a room.
And taking the shortest route first can block better combinations:

```text
          a ──── d ──── x
        ╱   ╲             ╲
  start       ╲             end
        ╲       ╲         ╱
          c ── y ── b ───
```

The shortest route is `start → a → b → end` (3 moves). But it uses both `a` and
`b`, so no second route fits beside it. The two longer routes,
`start → a → d → x → end` and `start → c → y → b → end` (4 moves each), don't
share a room. With 4 ants, the single short route takes 6 turns and the two
long ones take 5.

To find the best set, the program treats the farm as a **flow network**:

- Every room is split into an **in** node and an **out** node, joined by an
  edge with capacity 1, so at most one route can pass through each room.
- Every tunnel becomes an edge with capacity 1 and cost 1 (one turn of walking).
- It then adds routes one at a time. Each time, it finds the cheapest way to
  push one more ant from start to end, using a queue-based shortest-path search
  that may **reroute or undo** part of an earlier route (through reverse edges
  with negative cost). That's how the trap above is escaped: the second search
  cancels the `a → b` step and reconnects the pieces into two clean routes.
- After each new route, it calculates how many turns this set of routes would
  take for this number of ants, and it keeps the best set. More routes aren't
  always better: on the map above, 1 to 3 ants finish fastest on the single
  short route, and only from 4 ants do the two long routes win.

**4. Assign ants to routes.** Each ant, in order, takes the route where it
would arrive soonest: the route's length plus the number of ants already
queued on it. Long routes only get ants when the short ones are busy enough.

**5. Print turn by turn.** Every turn, each ant still on its way steps forward
if the next room is free. The end room is always free. Ants are moved in
number order, so the ant at the front of a route moves first and the ones
behind follow.

The blog post [How lem-in finds its paths](https://github.com/Mr-Mooncake/My-Portfolio/blob/main/content/posts/lem-in.md)
walks through this step by step with worked examples.

## Error handling

Every invalid input prints a single line that starts with
`ERROR: invalid data format` and says what's wrong. For example:

| Problem | Message ends with |
|---|---|
| Ant count missing, not a number, or below 1 | `invalid number of ants` / `number of ants should be greater than or equal to 1` |
| No `##start` or `##end`, or more than one | `there should be a start and end command in the file` / `only 1 start command allowed` |
| A `##` command with no room after it | `missing room` |
| A `##` command other than start and end | `other attemps of commands that are not start or end are unallowed` |
| Room name starting with `L` or `#` | `invalid room name` |
| Coordinates that aren't whole numbers | `room coordinates must be integers` |
| Two rooms with the same name or position | `duplicate room` / `duplicate room coordinates` |
| A room listed after the tunnels | `room after links` |
| A tunnel to a room that doesn't exist | `unknown room in link` |
| A room linked to itself | `room cannot link to itself` |
| The same tunnel twice | `duplicate link` |
| An empty line | `empty line` |
| No tunnels, or no way from start to end | `no links found` / `no path found` |

## Project structure

```text
lem-in/
├── main.go              runs the steps in order
├── main_test.go         audit test suite (writes audit_test.txt)
├── test1.txt            example farm
├── readers/
│   ├── filereader.go    reads the file named in the argument
│   ├── commands.go      comments, ##start and ##end
│   ├── colony.go        walks the file: rooms, then tunnels
│   ├── roomRead.go      parses and checks one room
│   └── links.go         parses and checks tunnels
├── validation/
│   └── isvalid.go       runs every check: ants, commands, rooms, tunnels
└── handlers/
    ├── structs.go       Rooms, Link, and the flow network types
    ├── graph.go         rooms and tunnels → graph
    ├── bfs.go           quick check that a route exists at all
    ├── path.go          FindPaths (min-cost flow) and Distribute
    └── output.go        prints the turns
```

## Testing

```bash
go test ./...
```

The suite in `main_test.go` follows the project's audit questions. It covers
the allowed packages, every example map and its maximum number of turns, the
bad examples, 100- and 1,000-ant performance, one ant per room and one use per
tunnel each turn, and that every ant reaches the end. Results are written to
`audit_test.txt` as a readable pass/fail report.

## Authors

- ahmsalem
- asami
- htamam
