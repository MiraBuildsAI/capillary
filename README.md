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

## What it does

- Things have any number of labels and properties. You can find them by either, with nothing to set up.
- Links have a kind and properties, and can be followed both ways.
- Every change is written completely or not at all.
- Long walks visit each thing once, so loops can't make them explode.
- A second program can't open the same folder and overwrite it.

## What it doesn't do yet

- Load many changes at once. Each change waits for the disk, so big imports will be slow.
- Text queries, sorting, limits, or searching by range.
- Run in a browser. Blood's `std.sys.MemFs` uses a lock that isn't available there.

## Tests

    blood test

`model_tests.blood` makes random edits and compares every answer with a simple copy of the graph. It also cuts the power at each disk write of a removal, and checks that nothing is left half done.
