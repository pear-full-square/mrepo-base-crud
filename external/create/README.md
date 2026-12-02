# create

Adds a data change record to the topic a URI names, its value the input resolved to the topic's type.

The topic is where the URI's position is read logically: the request
made for its records (`<URI>/*`, `exec.xpath`) says it, its storage and
its variant, a record type (`<type>/record`); its records' values are
of `<type>`. The type is requested of the schema registry where it is
not held (`exec.runtime.requestTypes`), then the input is resolved to it
(`mycelium-avro`, `resolved`): what the type does not name dropped,
what is missing given its default. The record (`mycelium-topic-folder`,
`next`) names its topic from the mrepo's root (`/main/notes`) and its
value's type; it is put where the topic stores it, a flat topic's in
its folder under its offset (`main/notes/<offset>.json`).

## Signature

`create(exec, { uri, args })`: requested as `crud/create <URI> <value>`.

## Arguments

1. The value, JSON text; none: `{}`.

## Returns

What it added, in words, its value attached as stored, under its
address and by its type:

```
Added to main/notes: notes/*[@offset=1796202977583], a haiccing/test-notes/note.
```
