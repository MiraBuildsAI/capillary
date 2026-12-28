# How much of Cypher works

[openCypher](https://github.com/opencypher/openCypher) has a set of [open tests](https://github.com/opencypher/openCypher/tree/master/tck) for everything that understands Cypher: 3,897 cases, each with a text, the graph that it runs on, and what has to come out. This package runs them on capillary.

The test files aren't in this repo. Get them at the version that the list here is for:

```sh
git init opencypher
git -C opencypher fetch --depth 1 https://github.com/opencypher/openCypher.git 677cbafabb8c3c5eed458fd3b1ec0daec8d67d23
git -C opencypher checkout FETCH_HEAD
```

Then:

```sh
blood build tck.main -o tck-run
./tck-run opencypher/tck tck/not_passing.txt           # run everything
./tck-run opencypher/tck tck/not_passing.txt --write   # write the list again
./tck-run opencypher/tck --show "clauses/match/Match1 [3]"
```

[not_passing.txt](not_passing.txt) has every case that doesn't pass, with the reason. The run fails when a case that isn't on the list doesn't pass, when one that is on it does, and when one fails for another reason than before. So the list is always right.

## What counts as a pass

Everything that a case says has to be so:

- **The graph, the parameters and the text** are used as they are in the file. When capillary can't make the graph of a case, the case fails.
- **The columns** have the same names in the same order.
- **The rows** are the same, each as often as in the file. Their order counts where the file says so, and the order inside lists unless the file says that it doesn't.
- **The values** have the same type. `1` isn't `1.0`. Decimal numbers are the same when they are equal, so `-0.0` is fine for `0.0`: that's what the files write for `RETURN -0.0`, and Neo4j answers `-0.0` there. NaN is the same as NaN.
- **The side effects** are the same. They are counted by looking at the whole graph before and after, and a case that names none has none.
- **A question afterwards**, if there is one, has the right answer too.

When a text has to be refused, all of this has to be true:

- **capillary says that the text is wrong.** An error that something isn't supported is never a pass, also when the text is wrong in some way.
- **It's for the right reason.** The files give each one a name, like `UndefinedVariable`. [reasons.blood](reasons.blood) has the errors of capillary that mean the same. Any other error is no pass.
- **It's at the right time.** "Compile time" means that `ReadText.parse` or `WriteText.parse` fails, so before anything runs and without the graph. "Runtime" means that these work, and running it fails. A missing value for a parameter is the only exception: capillary gets the values when a text runs, but looks for all of them before it does anything else.
- **The graph is the same as before.**

A case that crashes, or takes more than 10 seconds, fails and doesn't stop the others.

The files write days and moments as texts, like `'1984-10-11'`. So the way that capillary writes them is compared with those.

## Reasons in the list

| | |
|---|---|
| `not there yet` | capillary says that it doesn't support something in the text |
| `kinds of time` | The case is about time, and most of those need durations, times without a day, or time zones by name |
| `procedures` | The case is about calling procedures |
| `the id of a node` | The case has a property that is called `id`. In a text, that's the id of the node, and always a text |
| `refused` | capillary refuses a text that's right |
| `not refused` | It takes a text that's wrong |
| `refused at another time`, `refused for another reason` | It refuses a text that's wrong, but not when or not why it should |
| `another answer`, `other side effects` | What comes out isn't right |
| `crash`, `too long` | |
