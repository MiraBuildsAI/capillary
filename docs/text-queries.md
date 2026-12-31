# Questions and changes as text

capillary understands most of Cypher, the language of Neo4j. What a `Query` or a list of `Change` can say becomes one, the same as you can write in Blood, so both give the same answers at the same speed. Whatever else a text wants, like [calculating](#calculating) or [several steps](#steps), is done by steps that work on many rows at once. They go on with what that `Query` finds.

```blood
let old = g.read("MATCH (p:Person) WHERE p.age > $$min RETURN p.name, p.age ORDER BY p.age", [.new("min", .Int(30))])?
assert old.columns == ["p.name", "p.age"]
assert old.rows == [[.Text("Ali"), .Int(35)], [.Text("Sara"), .Int(41)]]

g.write("MERGE (p:Person {id: 'mina'}) SET p.age = 30")?
```

In Blood, `$$` in a text stands for one `$`.

`read` and `write` need `std.sys.Fs` and `std.sys.Clock`. A text can ask for the time, and [new ids](#ids) have it in them.

`read` only reads. It refuses a text that changes something, before it runs. `write` makes the changes, all of them or none. It gives back a list of what it changed, and what a `RETURN` at the end gives. Both use one core, and [`par_read`](#with-several-cores) uses all of them.

## What works

| | |
|---|---|
| [Finding](#finding) | `MATCH` and `OPTIONAL MATCH`, with several patterns. Labels and properties, and links of some kinds in any direction. Many links in a row, like `*1..3`. A name for a whole pattern. `shortestPath` and `allShortestPaths` |
| [Conditions](#conditions) | `WHERE` with `=`, `<>`, `<`, `<=`, `>`, `>=`, `IN`, `STARTS WITH`, `ENDS WITH`, `CONTAINS`, `IS NULL` and `IS NOT NULL`. `AND`, `OR`, `XOR` and `NOT`. Labels, patterns and `EXISTS { }` |
| [Answers](#answers) | `RETURN`, also with `DISTINCT` or `*`. `AS`, `ORDER BY`, `SKIP` and `LIMIT`. Nodes, links, whole ways, lists and maps |
| [Calculating](#calculating) | Numbers, texts, lists, maps, days and moments. `CASE`, `COUNT { }`, `reduce`, `[x IN list WHERE ... \| ...]`, and `all`, `any`, `none` and `single`. More than 60 [functions](#functions) |
| [Steps](#steps) | `WITH`, `UNWIND`, `UNION` and `UNION ALL`, and a `MATCH` after any step. `count`, `sum`, `avg`, `min`, `max`, `collect` and four more that make groups |
| [Parameters](#parameters) | `$name`, for values and after `SKIP` and `LIMIT` |
| [Changing](#changing) | `CREATE`, `MERGE` with `ON CREATE SET` and `ON MATCH SET`, `SET`, `REMOVE`, `DELETE` and `DETACH DELETE`. All of them can be steps of a longer text, with questions in between and a `RETURN` at the end |
| [How it runs](#how-a-question-runs) | `EXPLAIN` |

Further down is a list of [what doesn't work](#what-doesnt-work), and one of [what is different from Neo4j](#what-is-different-from-neo4j).

Every example on this page is run by a test. They all start with this graph:

```cypher
CREATE (sara:Person {id: 'sara', name: 'Sara', age: 41, city: 'Leeds', born: date('1984-03-09'), speaks: ['en', 'fa']}),
       (ali:Person {id: 'ali', name: 'Ali', age: 35, city: 'York', speaks: ['en']}),
       (mina:Person:Admin {id: 'mina', name: 'Mina', age: 29, city: 'Leeds'}),
       (omar:Person {id: 'omar', name: 'Omar'}),
       (acme:Company {id: 'acme', name: 'Acme'}),
       (sara)-[:knows {since: 2019}]->(ali),
       (sara)-[:knows {since: 2010}]->(mina),
       (ali)-[:knows {since: 2021}]->(omar),
       (ali)-[:works_at]->(acme),
       (mina)-[:works_at]->(acme)
```

## Finding

Nodes are in round brackets. A label comes after a colon, and with several labels the node needs all of them.

```cypher
MATCH (p:Person) RETURN p.name
```

| p.name |
|---|
| Ali |
| Mina |
| Omar |
| Sara |

```cypher
MATCH (p:Person:Admin) RETURN p.name
```

| p.name |
|---|
| Mina |

Properties can be in the pattern:

```cypher
MATCH (p {city: 'Leeds', age: 41}) RETURN p.name
```

| p.name |
|---|
| Sara |

Links have a direction: `-->`, `<--`, or `--` for both. The kind comes after a colon, and `|` allows several kinds.

```cypher
MATCH ({id: 'sara'})-[:knows]->(friend)-[:works_at]->(company) RETURN friend.name, company.name
```

| friend.name | company.name |
|---|---|
| Ali | Acme |
| Mina | Acme |

```cypher
MATCH (p)<-[:knows]-(other) RETURN p.name, other.name
```

| p.name | other.name |
|---|---|
| Omar | Ali |
| Ali | Sara |
| Mina | Sara |

```cypher
MATCH ({id: 'ali'})-[:knows|works_at]-(x) RETURN x.name
```

| x.name |
|---|
| Acme |
| Omar |
| Sara |

A question goes along each link only once. So nobody is their own friend of a friend:

```cypher
MATCH (a {id: 'ali'})-[:knows]-(b)-[:knows]-(c) RETURN b.name, c.name
```

| b.name | c.name |
|---|---|
| Sara | Mina |

A link can have a name and properties too:

```cypher
MATCH (a)-[r:knows {since: 2019}]->(b) RETURN a.name, r.since, b.name
```

| a.name | r.since | b.name |
|---|---|---|
| Sara | 2019 | Ali |

`*1..3` follows one, two or three links in a row, and gives a row for each way. `*2..` goes along at least two, `*0..` begins with the node itself, and `*` has no limit at all.

```cypher
MATCH ({id: 'sara'})-[:knows*1..3]->(p) RETURN p.name
```

| p.name |
|---|
| Ali |
| Mina |
| Omar |

There can be very many ways. With `DISTINCT`, as in `RETURN DISTINCT p.name` or `count(DISTINCT p)`, nobody can see how many lead to the same node. Then each node is visited once, which is much less work.

Several patterns have commas between them, and a name can come again in any of them:

```cypher
MATCH (a:Person)-[:works_at]->(c), (b:Person)-[:works_at]->(c) WHERE a.name < b.name RETURN a.name, b.name, c.name
```

| a.name | b.name | c.name |
|---|---|---|
| Ali | Mina | Acme |

`OPTIONAL MATCH` keeps a row when it finds nothing for it, with `null` for everything new. A `WHERE` after it belongs to what it looks for.

```cypher
MATCH (p:Person) OPTIONAL MATCH (p)-[:works_at]->(c) RETURN p.name, c.name
```

| p.name | c.name |
|---|---|
| Sara | null |
| Ali | Acme |
| Mina | Acme |
| Omar | null |

A whole pattern can have a name. `length` says how many links are in it, and `nodes` and `relationships` give what it goes through:

```cypher
MATCH way = ({id: 'sara'})-[:knows*]->({id: 'omar'}) RETURN length(way) AS links, [p IN nodes(way) | p.name] AS names, [r IN relationships(way) | r.since] AS years
```

| links | names | years |
|---|---|---|
| 2 | [Sara, Ali, Omar] | [2019, 2021] |

`shortestPath` finds a shortest way between two nodes. When only one of them is known, it finds one to each node that the other can be. There's no row when no way leads there, and also none from a node to itself, unless it's written with `*0..`.

```cypher
MATCH way = shortestPath((a {id: 'mina'})-[:knows*]-(b:Person)) RETURN b.name, [p IN nodes(way) | p.name] AS names
```

| b.name | names |
|---|---|
| Sara | [Mina, Sara] |
| Ali | [Mina, Sara, Ali] |
| Omar | [Mina, Sara, Ali, Omar] |

There can be several ways that are equally short. `shortestPath` gives any one of them, and `allShortestPaths` gives a row for each. Between two nodes that are known already, both can also be a value: a path or `null`, and a list of paths.

```cypher
MATCH (a {id: 'omar'}), (b:Company) RETURN b.name, length(shortestPath((a)-[*]-(b))) AS far, size(allShortestPaths((a)-[*]-(b))) AS ways
```

| b.name | far | ways |
|---|---|---|
| Acme | 2 | 1 |

A condition about each node or each link of the way is checked while it looks for one. So it finds the shortest way where all of them are right:

```cypher
MATCH way = shortestPath((a {id: 'mina'})-[*]-(b {id: 'ali'})) WHERE all(n IN nodes(way) WHERE n:Person) RETURN [n IN nodes(way) | n.name] AS names
```

| names |
|---|
| [Mina, Sara, Ali] |

## Conditions

`=`, `<>`, `<`, `<=`, `>` and `>=` compare a property with a value. `AND`, `OR` and `NOT` join conditions, and brackets group them.

```cypher
MATCH (p:Person) WHERE p.age >= 30 AND NOT (p.city = 'York' OR p.name = 'Mina') RETURN p.name
```

| p.name |
|---|
| Sara |

```cypher
MATCH (p:Person) WHERE 30 <= p.age < 40 RETURN p.name
```

| p.name |
|---|
| Ali |

Texts can be compared by how they start or end, or by what is in them. Upper and lower case matter.

```cypher
MATCH (p:Person) WHERE p.name STARTS WITH 'S' OR p.name ENDS WITH 'i' OR p.name CONTAINS 'mar' RETURN p.name
```

| p.name |
|---|
| Ali |
| Omar |
| Sara |

`IN` looks for a value in a list. The list can be in the question or on the node.

```cypher
MATCH (p:Person) WHERE p.city IN ['Leeds', 'Hull'] AND 'fa' IN p.speaks RETURN p.name
```

| p.name |
|---|
| Sara |

A property that isn't there is `null`:

```cypher
MATCH (p:Person) WHERE p.age IS NULL RETURN p.name
```

| p.name |
|---|
| Omar |

```cypher
MATCH (p:Person) WHERE p.speaks IS NOT NULL RETURN p.name
```

| p.name |
|---|
| Ali |
| Sara |

Conditions can ask for labels:

```cypher
MATCH (p) WHERE p:Company OR p:Admin OR 'Robot' IN labels(p) RETURN p.name
```

| p.name |
|---|
| Acme |
| Mina |

A pattern is a condition too. It's true when there's a way like that. It can't give anything a name, so it only asks:

```cypher
MATCH (p:Person) WHERE NOT (p)-[:works_at]->({id: 'acme'}) RETURN p.name
```

| p.name |
|---|
| Omar |
| Sara |

`EXISTS { }` can have a `WHERE` and new names in it, or a whole question with several steps, which needs no `RETURN`:

```cypher
MATCH (p:Person) WHERE EXISTS { (p)-[:knows]->(f) WHERE f.age < p.age } RETURN p.name
```

| p.name |
|---|
| Sara |

`COUNT { }` says how many rows such a question gives, and `[pattern WHERE ... | ...]` makes a list with something for each way. Both can be anywhere where a value can be:

```cypher
MATCH (p:Person) RETURN p.name, COUNT { (p)-[:knows]-() } AS friends, [(p)-[r:knows]->(f) WHERE r.since > 2015 | f.name] AS new
```

| p.name | friends | new |
|---|---|---|
| Sara | 2 | [Ali] |
| Ali | 2 | [Omar] |
| Mina | 1 | [] |
| Omar | 1 | [] |

What gets a name in there is only known in there. Each of these can go along a link again that was in the pattern around it, and so can another `MATCH`.

`all` asks something about every link of a walk:

```cypher
MATCH ({id: 'sara'})-[r:knows*1..3]->(p) WHERE all(link IN r WHERE link.since > 2015) RETURN p.name
```

| p.name |
|---|
| Ali |
| Omar |

A walk checks that on its way, and goes no further along a link that isn't right. It has to wait until the end when the condition calculates something, or needs a node that the same `MATCH` looks for. So for a slow question with a long walk, find its beginning in a `MATCH` before it.

Conditions can be about different nodes and links, and compare them with each other:

```cypher
MATCH (a)-[r:knows]->(b) WHERE a.age > b.age AND (r.since > 2015 OR b.city = a.city) RETURN a.name, b.name, a.age - b.age AS years
```

| a.name | b.name | years |
|---|---|---|
| Sara | Ali | 6 |
| Sara | Mina | 12 |

A condition that compares one property with a value can use an index, and leaves things out on the way. So when a question is slow, look for one of those.

## Values

| | |
|---|---|
| Text | `'Leeds'` or `"Leeds"`, with `\'`, `\"`, `\\`, `\n`, `\t` and `\u00e9` |
| Whole number | `41`, `-3`, `0x1F` |
| Decimal number | `1.75`, `-2e3` |
| Yes or no | `true`, `false` |
| Date | `date('2019-05-01')` |
| Moment | `datetime('2026-12-24T18:30:00Z')`, or with an offset like `+01:00` instead of the `Z` |
| List | `['en', 'fa']` |
| Nothing | `null` |

```cypher
MATCH (p) WHERE p.born < date('1990-01-01') RETURN p.name, p.born, p.speaks
```

| p.name | p.born | p.speaks |
|---|---|---|
| Sara | 1984-03-09 | [en, fa] |

A moment is exact to the microsecond, and always kept in UTC:

```cypher
MATCH (p {id: 'omar'}) SET p.seen = datetime('2026-12-24T18:30:00+01:00')
```

```text
put (omar:Person {name: Omar, seen: 2026-12-24T17:30:00Z})
```

Names with other characters need backticks, like `` p.`first name` ``. Comments are `// up to the end of the line` or `/* between these */`. Upper and lower case don't matter for words like `MATCH`, but they do for names, labels, kinds and properties.

## Answers

Each part after `RETURN` is a column. `AS` gives it a name. `id`, `labels` and `type` give the id and the labels of a node, and the kind of a link. `number` tells links of one kind apart that go from one node to the same other one.

```cypher
MATCH (a:Admin)-[r]-(b) RETURN id(a) AS admin, labels(a), type(r), id(b), id(startNode(r)), id(endNode(r))
```

| admin | labels(a) | type(r) | id(b) | id(startNode(r)) | id(endNode(r)) |
|---|---|---|---|---|---|
| mina | [Person, Admin] | works_at | acme | mina | acme |
| mina | [Person, Admin] | knows | sara | sara | mina |

Nodes and links can be columns too, and so can whole patterns. In Blood they are a `Cell.Node`, a `Cell.Link` and a `Cell.Path` with everything in them, and a text only reads them for the rows that it really gives.

```cypher
MATCH (p:Person)-[r]->(c:Company) RETURN r, c
```

| r | c |
|---|---|
| (ali)-[:works_at]->(acme) | (acme:Company {name: Acme}) |
| (mina)-[:works_at]->(acme) | (acme:Company {name: Acme}) |

`p {.name, .city}` makes a map with some of the properties, and `p {.*}` one with all of them. So does `properties(p)`. The id is only in there when it's asked for, as in `p {.id, .*}`.

```cypher
MATCH (p:Admin) RETURN p {.name, .id, born: 2026 - p.age} AS who, keys(p) AS names
```

| who | names |
|---|---|
| {born: 1997, id: mina, name: Mina} | [age, city, name] |

`DISTINCT` leaves out rows that are there already:

```cypher
MATCH (p:Person) RETURN DISTINCT p.city
```

| p.city |
|---|
| Leeds |
| York |
| null |

`count`, `sum`, `avg`, `min` and `max` turn many rows into one. Every other column says what to group by.

```cypher
MATCH (p:Person) RETURN p.city, count(*), avg(p.age), min(p.name), max(p.age) ORDER BY count(*) DESC, p.city
```

| p.city | count(*) | avg(p.age) | min(p.name) | max(p.age) |
|---|---|---|---|---|
| Leeds | 2 | 35.0 | Mina | 41 |
| York | 1 | 35.0 | Ali | 35 |
| null | 1 | null | Omar | null |

```cypher
MATCH (p:Person) RETURN count(p.city), count(DISTINCT p.city), sum(p.age)
```

| count(p.city) | count(DISTINCT p.city) | sum(p.age) |
|---|---|---|
| 3 | 2 | 105 |

`ORDER BY` sorts, by columns or by anything else that `RETURN` could show. After `RETURN DISTINCT`, only what it shows can be sorted by. `null` comes last, or first with `DESC`. `SKIP` and `LIMIT` cut a piece out of the sorted answer.

```cypher
MATCH (p:Person) RETURN p.name AS who ORDER BY p.age DESC, who SKIP 1 LIMIT 2
```

| who |
|---|
| Sara |
| Ali |

Without `ORDER BY`, rows can come in any order, and the same question can give them in another one the next time. Then it's also open which rows `LIMIT` gives. They don't have to be the first ones of the whole answer, and another `SKIP` can give some of them again. So going through an answer page by page needs `ORDER BY`.

`SKIP` still looks at everything that it leaves out. In Blood, `Query.after` goes on after the last row of the page before.

## Calculating

`RETURN` and `WHERE` can work out anything, with a `MATCH` or without one:

```cypher
MATCH (p:Person) WHERE size(p.speaks) > 0 RETURN toUpper(p.name) AS name, 'speaks ' + p.speaks[0] AS first, p.age % 10 AS digit
```

| name | first | digit |
|---|---|---|
| SARA | speaks en | 1 |
| ALI | speaks en | 5 |

`+`, `-`, `*`, `/`, `%` and `^` calculate, and `+` also joins texts and lists.

```cypher
RETURN 7 / 2 AS whole, 7 / 2.0 AS decimal, 2 ^ 10 AS power, 'a' + 1 AS text, [1, 2] + 3 AS list
```

| whole | decimal | power | text | list |
|---|---|---|---|---|
| 3 | 3.5 | 1024.0 | a1 | [1, 2, 3] |

Two whole numbers give a whole number, except with `^`. When that doesn't fit in 64 bits, or for something divided by the whole number 0, the text fails with a `TextError` at that place. With decimal numbers it's infinite then, or no number at all.

`UNWIND` gives a row for each item of a list. That can also be a parameter, so many values can go into one text:

```cypher
// $people = [{name: 'Sara', born: 1984}, {name: 'Ali', born: 1990}]
UNWIND $people AS p RETURN toUpper(p.name) AS name, 2026 - p.born AS age
```

| name | age |
|---|---|
| SARA | 42 |
| ALI | 36 |

`CASE` chooses a value, and only that one is worked out. So this doesn't fail for 0:

```cypher
UNWIND [0, 4] AS x RETURN CASE WHEN x = 0 THEN 'none' ELSE 100 / x END AS share, CASE x WHEN 0 THEN 'zero' WHEN 4 THEN 'four' END AS word
```

| share | word |
|---|---|
| none | zero |
| 25 | four |

`list[0]` is the first item, `list[-1]` the last, and `list[1..3]` the second and the third. `map.name` and `map['name']` take a value out of a map.

```cypher
RETURN [1, 2, 3, 4][1..3] AS part, {name: 'Sara', age: 41}.name AS name
```

| part | name |
|---|---|
| [2, 3] | Sara |

`[x IN list WHERE ... | ...]` makes a new list. `all`, `any`, `none` and `single` ask how many items something is true for, and `reduce` makes one value out of all items.

```cypher
RETURN [x IN range(1, 5) WHERE x % 2 = 1 | x * x] AS squares, any(x IN [1, 2] WHERE x > 1) AS found, reduce(sum = 0, x IN [1, 2, 3] | sum + x) AS sum
```

| squares | found | sum |
|---|---|---|
| [1, 9, 25] | true | 6 |

`null` stands for something that nobody knows. What is calculated from it is `null` too, and so is `null = null`. A condition that is `null` isn't true.

When something can't be calculated, like `1 / 0` or `toUpper(3)`, the whole text fails. In the conditions of a `MATCH`, that only counts for a row that all the others let through, whichever comes first. So `WHERE p.age > 0 AND 100 / p.age > 3` and `WHERE 100 / p.age > 3 AND p.age > 0` both leave out everybody whose age is 0.

### Functions

| | |
|---|---|
| Nodes and links | `id`, `labels`, `type`, `number`, `startNode`, `endNode`, `properties`, `keys` |
| Whole ways | `length`, `nodes`, `relationships`, `shortestPath`, `allShortestPaths` |
| Texts | `toUpper` or `upper`, `toLower` or `lower`, `trim` or `btrim`, `lTrim`, `rTrim`, `replace`, `split`, `substring`, `left`, `right`, `reverse`, `size` or `char_length` or `character_length`, `isEmpty` |
| Numbers | `abs`, `sign`, `ceil`, `floor`, `round`, `sqrt`, `exp`, `log`, `log10`, `e`, `pi`, `sin`, `cos`, `tan`, `cot`, `asin`, `acos`, `atan`, `atan2`, `degrees`, `radians`, `haversin` |
| Lists and maps | `size`, `isEmpty`, `head`, `last`, `tail`, `reverse`, `range`, `keys`, `properties`, `coalesce` |
| Other types | `toInteger`, `toFloat`, `toString`, `toBoolean`, `date`, `datetime`, `timestamp` |
| New each time | `rand`, `randomUUID` |
| Many rows into one | `count`, `sum`, `avg`, `min`, `max`, `collect`, `stDev`, `stDevP`, `percentileCont`, `percentileDisc`. They are explained in [Steps](#steps) |

`date` and `datetime` also put a day or a moment together:

```cypher
RETURN date({year: 2026, month: 5, day: 1}) AS day, date({year: 2026, week: 1}) AS monday, datetime({year: 2026, month: 5, day: 1, hour: 18, timezone: '+02:00'}) AS moment
```

| day | monday | moment |
|---|---|---|
| 2026-05-01 | 2025-12-29 | 2026-05-01T16:00:00Z |

A day has a `year`, and then `month` and `day`, `week` and `dayOfWeek`, `quarter` and `dayOfQuarter`, or `ordinalDay`. What isn't there is the first one. With `date: d`, it begins with another day and changes only these. A moment also takes `hour`, `minute`, `second`, `millisecond`, `microsecond` and `timezone`, or `epochSeconds` or `epochMillis` alone.

`date()`, `datetime()` and `timestamp()` without a value give the moment when the text began, the same in all of its rows. `d.year` is a part of a day or a moment. There's `year`, `quarter`, `month`, `week`, `weekYear`, `day`, `dayOfWeek`, `dayOfQuarter` and `ordinalDay`, and a moment also has `hour`, `minute`, `second`, `millisecond`, `microsecond`, `epochSeconds` and `epochMillis`.

There are no durations. Calculate with `epochMillis` instead, which are the milliseconds since the start of 1970:

```cypher
WITH datetime('2026-12-24T18:30:00Z') AS d, 24 * 60 * 60 * 1000 AS day RETURN datetime({epochMillis: d.epochMillis + 7 * day}) AS later, (datetime('2027-01-01T00:00:00Z').epochMillis - d.epochMillis) / day AS days
```

| later | days |
|---|---|
| 2026-12-31T18:30:00Z | 7 |

## Steps

A text can have several steps, and each one goes on with the rows of the one before. `WITH` says what the next step can see. After it, `WHERE` keeps some of the rows, and `ORDER BY`, `SKIP` and `LIMIT` work like after `RETURN`:

```cypher
UNWIND range(1, 10) AS x WITH x, x * x AS square WHERE square > 20 RETURN x, square ORDER BY square DESC LIMIT 3
```

| x | square |
|---|---|
| 10 | 100 |
| 9 | 81 |
| 8 | 64 |

A step can be a `MATCH`:

```cypher
MATCH (p:Person) WITH p.city AS city, count(*) AS people, avg(p.age) AS age WHERE age > 30 RETURN city, people ORDER BY city
```

| city | people |
|---|---|
| Leeds | 2 |
| York | 1 |

A `MATCH` after other steps goes on with each of their rows. What has a name already stays the same:

```cypher
MATCH (p:Person)-[:knows]->() WITH p, count(*) AS friends ORDER BY friends DESC LIMIT 1 MATCH (p)-[:knows]->(f) RETURN p.name, friends, f.name
```

| p.name | friends | f.name |
|---|---|---|
| Sara | 2 | Ali |
| Sara | 2 | Mina |

It can also look for something in a list:

```cypher
// $ids = ['omar', 'nobody', 'ali']
UNWIND $ids AS id MATCH (p:Person {id: id}) RETURN p.name
```

| p.name |
|---|
| Omar |
| Ali |

Everything in `WITH` needs a name, with `AS` or because it is one already. `WITH *` keeps all names. `WHERE` comes last, so it only sees the rows that `LIMIT` leaves.

A column with one of these functions turns many rows into one, and every other column says what to group by:

| | |
|---|---|
| `count`, `sum`, `avg`, `min`, `max` | Leave out `null` |
| `collect` | A list of all values that aren't `null` |
| `stDev`, `stDevP` | How far apart the numbers are |
| `percentileDisc(x, 0.9)`, `percentileCont(x, 0.9)` | The value that 90% of the numbers don't go over. `percentileCont` can also give one between two of them |

```cypher
// $sold = [{what: 'tea', cups: 2}, {what: 'coffee', cups: 1}, {what: 'tea', cups: 4}]
UNWIND $sold AS s WITH s.what AS what, sum(s.cups) AS cups, collect(s.cups) AS each RETURN what, cups, each, 100 * cups / 7 AS percent ORDER BY what
```

| what | cups | each | percent |
|---|---|---|---|
| coffee | 1 | [1] | 14 |
| tea | 6 | [2, 4] | 85 |

`DISTINCT` in the brackets, as in `count(DISTINCT x)`, takes equal values only once. It works in all of them.

`avg` divides the exact sum, so it doesn't depend on the order of the rows. A `sum` of decimal numbers that is too large for one is infinite. `Graph.rows` fails then, because a property can't be infinite.

`UNION` puts the rows of several texts under each other, and leaves out the ones that are there already. `UNION ALL` keeps all of them. Every part needs the same columns:

```cypher
UNWIND [1, 2] AS x RETURN x UNION UNWIND [2, 3] AS x RETURN x
```

| x |
|---|
| 1 |
| 2 |
| 3 |

`UNWIND`, `WITH` and `collect` keep the order of the rows. Groups come in the order in which their first rows did.

## Parameters

Don't put what a user typed into a text. Write `$name` instead, and give the value next to the text. It's never read as text, so it can't change what the text means. The examples here name the values in a comment.

```cypher
// $city = "York' OR true", $ids = ['ali', 'mina']
MATCH (p:Person) WHERE p.city = $city OR p.id IN $ids RETURN p.name
```

| p.name |
|---|
| Ali |
| Mina |

Parameters can stand for values and for the numbers after `SKIP` and `LIMIT`. They can't stand for labels, kinds or names. `Param.null("name")` stands for `null`. A parameter takes a `Cell`, the same as an answer has, so what one text gives can go into the next one. In a map each name can be there only once.

## Changing

Under each change is what `write` gives back in `changes`, in short. A text with a `RETURN` has a table under it instead, which is its `answer`.

`CREATE` makes nodes and links. You can choose the id of a node, when nobody else has it. Several patterns can follow each other, with commas between them.

```cypher
CREATE (n:Person {id: 'nora', name: 'Nora'})-[:knows {since: 2024}]->(p:Person {id: 'paul'}), (p)-[:knows]->(n)
```

```text
put (nora:Person {name: Nora})
put (paul:Person)
connect (nora)-[:knows {since: 2024}]->(paul)
connect (paul)-[:knows]->(nora)
```

A node without an id gets a new one, like `0V9qQrPZ3kXw81LmTyBd`. After a `MATCH`, each row makes a node of its own:

```blood
let made = g.write("MATCH (p:Person)-[:works_at]->({id: 'acme'}) CREATE (p)-[:got]->(:Letter {about: 'tea'})")?.changes
let letters = [node.id.clone() for change in made if change is .Put(node)]
assert letters.len() == 2 && letters[0].len() == 20 && letters[0] < letters[1]
```

`MERGE` finds its whole pattern, or else makes everything in it that the text doesn't know yet. When it finds it, nothing changes:

```cypher
MERGE (:Person {id: 'sara', name: 'Sara'})
```

```text
nothing
```

```cypher
MERGE (p:Person {id: 'nora'}) ON CREATE SET p.visits = 1 ON MATCH SET p.seen = true
```

```text
put (nora:Person {visits: 1})
```

It does that for one row after the other, so a second row finds what the first one made. When the pattern is there several times, each of them gives a row. Only `null` can't be in there, because nothing is the same as `null`.

After a `MATCH`, a change runs for every row that was found:

```cypher
MATCH (p:Person)-[:works_at]->({id: 'acme'}) SET p.city = 'Hull', p:Employee
```

```text
put (ali:Person:Employee {name: Ali, age: 35, city: Hull, speaks: [en]})
put (mina:Person:Admin:Employee {name: Mina, age: 29, city: Hull})
```

To link nodes that are there already, find them first:

```cypher
MATCH (a {id: 'omar'}), (b {id: 'acme'}) MERGE (a)-[:works_at]->(b)
```

```text
connect (omar)-[:works_at]->(acme)
```

`CREATE` always makes a new link, also when there's one of this kind already. So the graph can hold what happens again and again, like calls:

```cypher
MATCH (a {id: 'sara'})-[:knows]->(b {id: 'ali'}) CREATE (a)-[:called {on: date('2024-05-01')}]->(b), (a)-[:called {on: date('2024-05-03')}]->(b)
```

```text
connect (sara)-[:called {on: 2024-05-01}]->(ali)
connect (sara)-[:called number 1 {on: 2024-05-03}]->(ali)
```

`MERGE` makes a link only when none of this kind has these properties:

```cypher
MATCH (a {id: 'sara'})-[:knows]->(b {id: 'ali'}) MERGE (a)-[r:knows {since: 2019}]->(b) SET r.close = true
```

```text
connect (sara)-[:knows {since: 2019, close: true}]->(ali)
```

After a `MATCH`, `CREATE` makes a link for each way that was found, and there can be many ways between the same two nodes. `MERGE` makes one for all of them.

`SET` changes properties and adds labels. `= null` takes a property away. `=` with curly brackets replaces every property, and `+=` keeps the ones that it doesn't name.

```cypher
MATCH (a {id: 'sara'})-[r:knows]->(b {id: 'ali'}) SET r.since = 2020, a = {name: 'Sara'}, b += {age: 36, city: null}
```

```text
put (sara:Person {name: Sara})
put (ali:Person {name: Ali, age: 36, speaks: [en]})
connect (sara)-[:knows {since: 2020}]->(ali)
```

After `=` and `+=` there can also be a map from anywhere, like a parameter, or another node.

`SET` works out properties together when they belong to the same name, here `a`, and stand next to each other. They all see the values from before, so this swaps two of them:

```cypher
MATCH (a {id: 'sara'}) SET a.name = a.city, a.city = a.name
```

```text
put (sara:Person {name: Leeds, age: 41, city: Sara, born: 1984-03-09, speaks: [en, fa]})
```

Everything else happens one after the other, for one row after the other. With a second `SET`, a property sees what the first one did:

```cypher
MATCH (a {id: 'sara'}) SET a.age = a.age + 1 SET a.note = a.name + ' is ' + a.age
```

```text
put (sara:Person {name: Sara, age: 42, city: Leeds, born: 1984-03-09, speaks: [en, fa], note: Sara is 42})
```

`REMOVE` takes away properties and labels:

```cypher
MATCH (p:Admin) REMOVE p.age, p.city, p:Admin
```

```text
put (mina:Person {name: Mina})
```

`DELETE` deletes links, and nodes without links:

```cypher
MATCH ({id: 'sara'})-[r:knows]->(p) WHERE r.since < 2015 DELETE r
```

```text
disconnect (sara)-[:knows]->(mina)
```

```cypher
MATCH (p {id: 'omar'}) DELETE p
```

```text
line 1, column 31: "omar" still has links. DETACH DELETE deletes those too
MATCH (p {id: 'omar'}) DELETE p
                              ^
```

`DETACH DELETE` deletes a node and all of its links:

```cypher
MATCH (p {id: 'omar'}) DETACH DELETE p
```

```text
remove (omar)
```

A node may have links until the text ends. So `DELETE` can take the node first and its links after it.

What a text deletes is gone for every clause after that. `id(n)` and `type(r)` still work, but asking for a property or a label of it is an error.

If anything fails, nothing changes. `MATCH` that finds nothing is not a failure, and then nothing changes either.

### Changes in several steps

A text that changes the graph can do everything that a question can: several patterns, walks of any length, [calculating](#calculating) and [steps](#steps). With `RETURN` at the end, it also answers:

```cypher
MATCH (p:Person) WHERE p.age > 30 SET p.age = p.age + 1 RETURN p.name, p.age ORDER BY p.age
```

| p.name | p.age |
|---|---|
| Ali | 36 |
| Sara | 42 |

In Blood, both are there:

```blood
let done = g.write("MATCH (p {id: $$id}) SET p.visits = coalesce(p.visits, 0) + 1 RETURN p.visits", [.new("id", .Text("sara"))])?
assert done.changes.len() == 1 && done.answer.rows == [[.Int(1)]]
```

Each clause sees what the ones before it changed. It never comes across what it changes itself, because all of its rows are there before it begins. So this makes one new person for each one that was there, and then counts all of them:

```cypher
MATCH (p:Person) CREATE (:Person {name: p.name}) WITH count(*) AS made MATCH (q:Person) RETURN made, count(q) AS people
```

| made | people |
|---|---|
| 4 | 8 |

A question inside a change, like `EXISTS { }` or `COUNT { }`, sees the graph as it was before that clause, for all of its rows.

`changes` has each node and each link that isn't as before once, the way it is at the end. What a text makes and deletes again isn't in it. A copy of the graph from before that gets this list with `Graph.apply_all` is the same again. `WriteText.to_changes` gives the list without changing anything.

### Many at once

Many changes are much faster in one text than in one text for each. `UNWIND` gives a row for each item of a parameter:

```cypher
// $people = [{id: 'nora', name: 'Nora', age: 33}, {id: 'ali', age: 36}]
UNWIND $people AS row MERGE (p:Person {id: row.id}) SET p += row
```

```text
put (nora:Person {age: 33, name: Nora})
put (ali:Person {name: Ali, age: 36, city: York, speaks: [en]})
```

And links between nodes that are there already:

```cypher
// $links = [{a: 'mina', b: 'omar'}, {a: 'omar', b: 'sara'}]
UNWIND $links AS row MATCH (a {id: row.a}), (b {id: row.b}) MERGE (a)-[:knows]->(b)
```

```text
connect (mina)-[:knows]->(omar)
connect (omar)-[:knows]->(sara)
```

These find nodes by their id, and look up many of them at a time. So does a `MERGE` of a single node without an id, and of a single link with a new node at one end. One with a longer pattern asks the graph for one row after the other. For a whole file, `Graph.load_nodes` and `Graph.load_links` are the fastest.

## How a question runs

`EXPLAIN` in front of a question or a change says how it would run, without running it. The answer has one column, and a row for each step.

```cypher
EXPLAIN MATCH (p:Person)-[:works_at]->(c {id: 'acme'}) WHERE p.age > 20 RETURN p.name
```

```text
Finds 3 nodes with the index of "age".
Checks the label "Person".
Follows "works_at" links forwards.
Checks the id.
Gives a row for each way to get there.
```

A question starts at the end that looks like less work, which isn't always the end that is written first. The answers are the same. It decides that from the number of nodes at both ends and the first two links from there, so it's a guess and can be wrong. In a small graph like this one it makes no difference, so there it always starts where the text does.

A question that sorts by a property and has a `LIMIT` can go through the index of that property in order. Then the first line says so, like `Goes through the index of "age" in order, until there are enough answers.`

A text with [several steps](#steps) has a line for each of them. The first ones say how the graph is looked at, and the others work on what comes from there:

```cypher
EXPLAIN MATCH (p:Person) WHERE p.age > 20 WITH p.city AS city, collect(p.name) AS names WHERE size(names) > 1 RETURN city, names ORDER BY city
```

```text
Finds 3 nodes with the index of "age".
Checks the label "Person".
Gives a row for each of these.
Makes one row out of all that have the same value.
Keeps the rows for which the condition at 1:95 is true.
Sorts the rows.
Gives a row for each of these.
```

`1:95` is a place in the text: line 1, the 95th character. There, the condition `size(names) > 1` begins.

When a pattern can't be a `Query`, there's a line for each part of it, in the order in which it's looked for. The first one says where that begins, and which index finds it:

```cypher
EXPLAIN MATCH (p:Person), way = shortestPath((p)-[*]-(c {id: 'acme'})) WHERE NOT EXISTS { (p)-[:works_at]->(c) } RETURN p.name, length(way)
```

```text
Finds the node "acme" for "c".
Looks for the shortest way from "c" to "p" along links of any kind both ways, the nearest nodes first.
Keeps the rows for which the condition at 1:78 is true.
Works out 2 columns at 1:121 and 1:129.
The question at 1:82 does this, for many rows at once:
  Looks for "works_at" links forwards from "p" to "c", which are both known.
  Stops at the first row.
Gives a row for each of these.
```

When a question has several conditions, a second index can say which of the nodes aren't answers before anything reads them. That's a line like `Leaves out those that the index of "city" doesn't have.` A program can also ask for an index over two properties, with `Graph.set_indexes`. Then one line names both, like `Finds 14 nodes with the index of "city" and "age".`

### With several cores

`read` and `run` use one core. `par_read` and `par_run` use all of them:

```blood
let far = g.par_read("MATCH (a:Person)-[:knows]-(b)-[:knows]-(c) WHERE NOT (a)--(c) RETURN a.city, count(*)")?
```

The program has to provide `std.tasks.PoolTasks` for that, like one that [loads a file](../README.md#asking-and-changing). `BLOOD_THREADS` sets how many threads there are.

- The rows are the same as from `read`, and so are the errors and the limits. The number of cores doesn't change their order either. Still, only `ORDER BY` makes sure of one.
- It helps with questions that go through many thousands of rows, and follow links, calculate, compare or make groups. One core reads the graph, and then all of them work on what it read.
- A question that is over in a few milliseconds gains nothing, and some take a little longer than with `read`.
- Sorting, `OPTIONAL MATCH` with a condition, and following links without doing anything else use one core. So does everything with `Options.max_visits`.
- It takes more memory, because more rows are there at once. When that would be more than `Options.max_bytes`, the question begins again with one core.
- `write` always uses one core, also for the questions in a text that changes the graph.

## Asking again

A text that is used often can be read once:

```blood
let neighbours = capillary.ReadText.parse("MATCH ({id: $$id})--(n) RETURN n.id")?
for id in ["sara", "omar"] {
    let near = neighbours.run(mut g, [.new("id", .Text(id.clone()))])?
    assert near.rows.len() > 0
}
```

`WriteText.parse` does the same for changes. `to_query` gives the `Query` that a text stands for, and fails for a text that a `Query` can't say.

## Errors

An error says what is wrong and where. `TextError` has the reason, the line, the column, and the line with a mark. `to_str` puts them together:

```cypher
MATCH (p:Person)
WHER p.age > 30
RETURN p.name
```

```text
line 2, column 1: expected WHERE or RETURN, not "WHER". Did you mean "WHERE"?
WHER p.age > 30
^
```

```cypher
MATCH (p:Person) WHERE p.age > 30 RETURN q.name
```

```text
line 1, column 42: nothing here is called "q"
MATCH (p:Person) WHERE p.age > 30 RETURN q.name
                                         ^
```

What isn't supported is refused by its name, and never guessed at. When a text is wrong, it says that first, even if the text also needs something that isn't supported.

```cypher
MATCH (p:Person) WHERE p.name =~ 'S.*' RETURN p.name
```

```text
line 1, column 31: regular expressions (=~) aren't supported, but STARTS WITH, ENDS WITH and CONTAINS are
MATCH (p:Person) WHERE p.name =~ 'S.*' RETURN p.name
                              ^
```

`TextError.kind` says what sort of trouble it is, for a program that does something else for each:

| | |
|---|---|
| `Wrong` | The text makes no sense, or it doesn't fit its parameters or the graph |
| `Unsupported` | The text can be right, but it needs something that capillary doesn't have |
| `TooBig` | The text or its values are over one of the [limits](#limits) |
| `OtherCall` | `read` got a text that changes something, or `write` got one that only asks |

## Ids

Every node has a text as its id. `n.id`, `id(n)` and `{id: '...'}` all mean that one, and an id can't change.

An id that `CREATE` makes up has 20 letters and digits. The first 8 say when it was made, in milliseconds, so nodes that were made later come later when they are sorted by their ids. The other 12 are random. It never belongs to a node that is there already. Several new ids in the same millisecond follow each other, so they are no secrets.

A graph can also hold a property that is called `id`, from a file or from Blood code. While some node has one, a question with `n.id` could mean either. It's refused then, with the advice to write `id(n)`. A text can't read or change that property. `SET n = {...}` would take it away, so it's refused for a node that has one, and `SET n += {...}` works.

Links have no id. Several links of one kind can go from one node to the same other one, and then they have different numbers. The first one has 0, and each new one has one more than the highest that is there. `number(r)` gives the number of a link after `RETURN`. If a link has a property that is called `id`, then `r.id` is that one, like any other property.

## Rules

A graph can have rules, like that no two people have the same email or that everybody has a name. `Graph.set_rules` sets them from Blood. A text can't: `CREATE CONSTRAINT` and `DROP CONSTRAINT` aren't supported.

A text that breaks a rule changes nothing. It fails with `ValueTaken` or `PropMissing`, like any other change. What counts is how the graph is after the whole text, so this works when everybody needs a name:

```cypher
CREATE (p:Person {id: 'sam'}) SET p.name = 'Sam'
```

```text
put (sam:Person {name: Sam})
```

## What is different from Neo4j

- An id belongs to one node. So `CREATE (:Person {id: 'sara'})` fails when somebody has it already, and so does a `MERGE` that finds this node but not everything else in its pattern.
- `id(n)` is a text, and not a number.
- `shortestPath` and `allShortestPaths` find nothing from a node to itself, where Neo4j gives an error or nothing, depending on its settings. With `*0..`, both find the way without links.
- A condition about a shortest way can only ask about each of its nodes or links, with `all`, `none` or `NOT any`. Any other one can come after `WITH`, where it leaves out ways that were found. Neo4j looks for another way then, which can take very long.
- `properties(n)`, `keys(n)` and `n {.*}` don't have the id of a node in them. `n.id` and `n {.id}` give it.
- A question inside a change sees the graph as it was before that clause. In Neo4j, it can depend on the rows before.
- With many rows, `SET` does all of its items for one row before the next one, where Neo4j does each item for all rows.
- A node that a text deleted and then returns has only its id, and a link has no properties.
- `x IN p.tags` is `null` when `tags` isn't a list. Neo4j takes it as a list with one item.
- An error is better here than a wrong answer: `toInteger(1e300)` fails, where Neo4j gives the largest whole number. So does `sum` when whole numbers don't fit in 64 bits, where Neo4j goes on with a decimal number.
- `toString` of a list or a map fails.
- `DISTINCT` and groups see one value in all that is no number, like `0.0 / 0`. Neo4j sees a new one in each row.
- `toUpper('straße')` is `STRASSE`, as in Neo4j. A few old Greek letters with two accents, which have no single large letter, stay as they are.
- An error in a condition about each link of a walk, as in `all(r IN way WHERE 10 / r.x > 1)`, only counts when all other links let the way through. Neo4j can fail, depending on which link it looks at first.
- A day or a moment always is in UTC, a moment is exact to the microsecond, and years go from 0 to 9999.

## What doesn't work

Each of these is refused by its name, before anything runs.

| | For example | Instead |
|---|---|---|
| Procedures and subqueries | `CALL { MATCH (p:Person) RETURN p } RETURN p.name` | `WITH` between two steps, and `EXISTS { }` or `COUNT { }` for each row |
| `COLLECT { }` | `MATCH (p:Person) RETURN COLLECT { MATCH (p)-[:knows]->(f) RETURN f.name }` | `[(p)-[:knows]->(f) \| f.name]` |
| `FOREACH` | `MATCH (p) WITH collect(p) AS all FOREACH (x IN all \| SET x.seen = true)` | `UNWIND all AS x SET x.seen = true` |
| `LOAD CSV` | `LOAD CSV FROM 'people.csv' AS row RETURN row` | `Graph.load_nodes` and `Graph.load_links` |
| `SHORTEST` | `MATCH way = SHORTEST 1 (a:Admin)-[:knows]-+(b) RETURN way` | `shortestPath(...)` or `allShortestPaths(...)` |
| How many links in a row, after the link | `MATCH (a:Admin)-[:knows]-{1,3}(b) RETURN b.name` | `-[:knows*1..3]-` |
| `\|`, `&` and `!` between labels | `MATCH (x:Person\|Company) RETURN x.name` | `WHERE x:Person OR x:Company`, `x:Person:Admin` and `NOT x:Person` |
| `!` for kinds of links | `MATCH (:Admin)-[:!knows]->(x) RETURN x.name` | `-[r]->` and `WHERE type(r) <> 'knows'` |
| `WHERE` between the brackets of a pattern | `MATCH (p:Person WHERE p.age > 30) RETURN p.name` | `WHERE` after the pattern |
| Labels and kinds that are worked out | `MATCH (p:$($label)) RETURN p.name` | `WHERE $label IN labels(p)`, or `type(r) = $kind` |
| Setting a property whose name is worked out | `MATCH (p:Admin) SET p[$name] = 1` | `SET p += $changes`, with a map |
| Regular expressions | `MATCH (p) WHERE p.name =~ 'S.*' RETURN p.name` | `STARTS WITH`, `ENDS WITH` and `CONTAINS` |
| `\|\|` for texts and lists | `RETURN 'a' \|\| 'b' AS both` | `'a' + 'b'` |
| `CASE x WHEN > 3` | `MATCH (p) RETURN CASE p.age WHEN > 30 THEN 'yes' ELSE 'no' END` | `CASE WHEN p.age > 30` |
| `trim` with `BOTH`, `LEADING` or `TRAILING` | `RETURN trim(BOTH '-' FROM '-a-') AS text` | `trim`, `lTrim` and `rTrim`, which take away space |
| Asking for a type | `RETURN 1 IS :: INTEGER AS whole` | |
| Times without a day: `time`, `localtime`, `localdatetime` | `RETURN time('12:00') AS noon` | `datetime(...)` |
| Durations: `duration`, `duration.between`, `date.truncate` | `RETURN duration('P1D') AS day` | [`epochMillis`](#calculating), and `date({date: d, day: 1})` for the start of a month |
| Time zones by their name | `RETURN datetime({year: 2026, timezone: 'Europe/London'}) AS start` | An offset like `+01:00` |
| Places: `point`, `distance` | `RETURN point({x: 1, y: 2}) AS place` | Two properties with numbers |
| `isNaN`, `nullIf`, `valueType`, `normalize`, `linenumber`, `file`, `vector.similarity.cosine` | `RETURN nullIf(1, 1) AS nothing` | `CASE` for `nullIf` |
| `toIntegerOrNull`, `toFloatOrNull`, `toBooleanOrNull`, `toStringOrNull` | `RETURN toIntegerOrNull('x') AS number` | `toInteger` gives `null` for a text that is no number |
| `toIntegerList`, `toFloatList`, `toBooleanList`, `toStringList` | `RETURN toIntegerList(['1', '2']) AS numbers` | `[x IN list \| toInteger(x)]` |
| `elementId` | `MATCH (p:Admin) RETURN elementId(p)` | `id(p)` |
| Functions of APOC | `RETURN apoc.text.join(['a', 'b'], ' ') AS text` | |
| `PROFILE` | `PROFILE MATCH (p:Person) RETURN p.name` | `EXPLAIN` |
| `USE` and `USING INDEX` | `MATCH (p:Person) USING INDEX p:Person(age) WHERE p.age = 41 RETURN p.name` | The best index is always chosen |
| `CREATE INDEX`, `DROP INDEX`, `SHOW INDEXES` | `CREATE INDEX FOR (p:Person) ON (p.age)` | Every property has an index. `Graph.set_indexes` can change that |
| `CREATE CONSTRAINT`, `DROP CONSTRAINT` | `CREATE CONSTRAINT FOR (p:Person) REQUIRE p.email IS UNIQUE` | [`Graph.set_rules`](#rules) |
| `FILTER`, `LET`, `FINISH`, `INSERT` | `MATCH (p:Person) FILTER p.age > 30 RETURN p.name` | `WITH * WHERE p.age > 30`, `WITH *, 1 AS x` and `CREATE` |
| `OFFSET` | `MATCH (p:Person) RETURN p.name ORDER BY p.name OFFSET 1` | `SKIP 1` |
| `NULLS FIRST`, `NULLS LAST` | `MATCH (p:Person) RETURN p.name ORDER BY p.age NULLS FIRST` | `ORDER BY p.age IS NOT NULL, p.age` |

Of the 3,897 [open tests for Cypher](../tck), 2,771 pass. Most of the others are about durations, times without a day and time zones: without those and procedures, 2,705 of 2,841 pass.

## Limits

For texts that come from other people:

- `read` can't change anything, and parameters can't change a text.
- A text can have up to 100,000 bytes, 20 brackets inside each other, 1,000 nodes and links, 1,000 parameters, and 1,000 labels, kinds or properties in one place. A question can have 100 steps, and 1,000 conditions and columns, where each value in a list after `IN` counts as one. All values together can take 64 MB, and a parameter that is used twice counts twice.
- Lists and maps can be inside each other up to 100 deep, in a text, in a parameter and in an answer.
- A question or a change can use 1 GB of memory, unless you say otherwise. Nothing else is limited then. Set all three of these limits: how much a question may look at, how much memory it may use, and how long it may take.

```blood
let limits = capillary.Options { max_visits: 100_000, max_bytes: 64_000_000 }
let table = g.read_within("MATCH (a)--(b)--(c) RETURN count(*)", std.time.millis(200), [], limits)?
```

It then fails with `TooManyVisits`, `TooManyBytes` or `OutOfTime`, and gives no answer. The first two don't depend on the computer: the same question on the same graph always reaches them at the same point.

`write_within` does the same for a change, and nothing changed when it fails. `max_visits` also counts each node, link, label and property that is written, and `max_bytes` the rows that wait for a change.

What these limits don't cover:

- The time is checked now and then, so a question can take a little longer than that.
- A text that asks for something after it changed the graph works like [`Graph.transaction`](../README.md): what changed stays in memory until the end, up to `OpenOptions.memory`. Beyond that, it fails with `TooBig`.
- `max_bytes` counts what an answer or a change needs while it's worked out. The text and its values come on top. So does writing a change to the disk, which can take five times as much memory as the change itself.
- Each limit is for one question. Nothing limits how many of them someone asks.
