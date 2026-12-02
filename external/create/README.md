# create

Adds a data change record to the topic a URI names, its value the input resolved to the topic's type.

The topic is found by its records' request (`<URI>/*`, `exec.xpath`):
its position and its variant, a record type (`<type>/record`). The type
`<type>` is requested of the schema registry where it is not held
(`exec.runtime.requestTypes`); the input is resolved to it
(`mycelium-avro`, `resolved`): what it does not name dropped, what is
missing given its default. The record (`mycelium-topic-folder`, `next`),
its topic `/main/notes`, is put where the topic stores it
(`main/notes/<offset>.json`).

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

## Errors

None of its own (happy path): what fails, fails the request, its
message the error's. A value that is not JSON; one that does not read
as the topic's type (`mycelium-avro`, `resolved`: each place said); a
URI whose position has no record variant, no topic (its message not
saying so).
