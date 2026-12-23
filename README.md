# capillary

A graph database that lives inside your Blood program. It stores things and the links between them on disk, and answers questions about both. No server.

> Early and experimental. Built for Blood 0.0.19. The storage format will change.

```blood
let g = capillary.Graph.open("people.graph")?
defer g.close_quiet()

g.put("sara", "Person")?
g.put("ali", "Person")?
g.put("acme", "Company")?
g.connect("sara", "knows", "ali")?
g.connect("ali", "works_at", "acme")?

// Who does Sara know that works at Acme?
g.ask(capillary.Query.at("sara").out("knows").linked("works_at", "acme"))?   // ["ali"]

// The shortest way from Sara to Ali, at most 6 links.
g.path("sara", "knows", "ali", 6)?
```

Load a whole graph from a file, or save it to one:

```blood
g.load_json("people.jsonl")?
g.save_json("copy.jsonl")?
```

```json
{"id":"ali","labels":["Person"],"props":{"city":"Leeds","age":41}}
{"from":"sara","kind":"knows","to":"ali","props":{"since":2019}}
```

`load_nodes`, `load_links`, `save_nodes` and `save_links` do the same with CSV. [load.blood](load.blood) describes the columns.

## What it does

- Things have any number of labels and properties. You can find them by either, with nothing to set up.
- Links have a kind and properties, and can be followed both ways.
- Every change is written completely or not at all, and so is a list of changes given to `apply_all`.
- Loading reads a file in parts, so the file can be bigger than memory. If a line is wrong, it says which one and why. The parts before it stay saved, and loading the fixed file again is safe.
- Saving replaces the old file only once the new one is complete. If the program is killed halfway, the old file is untouched and a `.blood-tmp-` file may be left beside it.
- One thing or link can hold up to 4 MB.
- Long walks visit each thing once, so loops can't make them explode.
- A second program can't open the same folder and overwrite it.

## What it doesn't do yet

- Decimals, dates and lists as property values. Loading refuses them.
- Text queries, sorting, limits, or searching by range.
- Run in a browser. Blood's `std.sys.MemFs` uses a lock that isn't available there.

## Speed

100,000 people and 1,000,000 links, from a 76 MB file. Ten of the people are known by about 5,000 others each:

| | |
|---|---|
| Load | 6.9 s, using 59 MB of memory |
| Save | 0.6 s |
| Friends of friends, for 1,000 people | 0.4 s |
| Shortest way between two people, up to 6 links | 0.5 s each |

Measured once on 2026-12-23, on a desktop PC that was busy with other work. The shortest way is slow because the search starts from one end only.

To run it yourself (use a real disk, because `/tmp` is often kept in memory):

    blood build speed.main -o speed-data/speed
    speed-data/speed speed-data/million 100000 1000000

## Tests

    blood test

`load_tests.blood` saves and loads random graphs with awkward names, and checks that they come back the same.

`model_tests.blood` makes random edits and compares every answer with a simple copy of the graph. It also cuts the power at each disk write of a removal, and checks that nothing is left half done.
