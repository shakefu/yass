# CLI Guide

The yass CLI helps you locate, retrieve, and check a project's specs. It reads
spec files without changing them. `update` is the exception: it can replace the
installed CLI binary.

```text
yass [-C DIR] [--version] [--help] [SUBCOMMAND [ARGS...]]
```

Global options go before the subcommand; command options go after it. `-C DIR`
sets the starting directory for paths and root discovery. A command's first
`PATH` operand anchors root discovery instead. `--help` (`-h`) prints
usage; `--version` (`-V`) prints the CLI and language versions. Use `--` before an
operand that starts with `-`.

```sh
yass -C greeting-spec list
yass find -- '-'
```

The following examples use the project from [Quick Start](quick-start.md), unless
a target is described as an example from a larger project. For checking specs, lint
rule explanations, carried documents, updates, and output formats, continue to
[Checking and CLI help](cli-checking.md).

## Projects, paths, and targets

The nearest `root.yass.yaml` at or above the starting directory — or above the
first `PATH` operand a command names — defines the project, so a tree can be
checked from any directory. A nested root defines a separate project: ordinary
project traversal does not include that subtree, a `PATH` naming the nested root
addresses that project, and a later `PATH` under it, like any `PATH` in another
project, is refused with status `4`. A directory on the way to a `PATH` that
cannot be read ends the request with status `5` first. Records are relative to
the project that answered, so pass that project with `-C` when a later `query`
or `find` runs from elsewhere. Project traversal collects `.yass.yaml` files
regardless of version-control ignore rules. It does not descend through directory
symlinks.

Commands accepting `PATH` take filesystem paths, including the suffix when naming
a file. Commands accepting `TARGET` use the notation below and omit that suffix:

| Target | What it addresses |
| --- | --- |
| `root` | Preamble of `root.yass.yaml` |
| `root@Greeting` | The spec named `Greeting` in that file |
| `root@Greeting::RETURN` | The spec's declared `RETURN` slot |
| `format@GreetingTemplate` | A design named `GreetingTemplate` in `format.yass.yaml` |
| `./format@GreetingTemplate` | The same form, relative to the starting directory |

A target path without a leading dot resolves from the project root. `./` and
`../` paths on the command line resolve from the starting directory. Inside spec
files, those paths resolve from the referencing file's directory, and a bare
document name such as `GreetingTemplate` refers to a document in the same file.
On the command line, a target with no `@` addresses a **file**, not a same-file
spec. Use `root@Greeting` to select that spec explicitly.

Document names and slots are case-sensitive. Slots are `INPUT`, `RETURN`,
`ERROR`, `SIDE-EFFECT`, and `INVARIANT`; a target must name a slot the spec
actually declares. Designs have no slots.

## Orient: `overview` and `root`

```sh
yass
yass overview
yass root
yass root root.yass.yaml
```

With no subcommand, yass runs `overview`. It introduces the CLI, reports the
project when one is available, summarizes the notation, and lists reading
commands. It also works outside a project.

`root [PATH]` prints only the absolute directory path of the project governing
`PATH`, or the starting directory when omitted. Use it to check which project
a command will inspect. Missing a project root is an error for `root`.

## Map: `list`

```sh
yass list
yass list root.yass.yaml
yass list --filter 'root*'
yass list --filter root
yass list --filter '*@Greeting'
yass list --filter '*@*Handler*' --filter '*@*Policy*'
```

`list [--filter GLOB] [--format FORMAT] [PATH...]` indexes the project, or the files and directories
you select. Each tab-separated record has `REF`, `KIND`, `DETAIL`, and
`DESCRIPTION` fields. File detail is the number of documents; spec detail is its
declared slots; design detail is its type. File descriptions are shortened to
100 Unicode characters, and document descriptions are absent (`-`).

Filters match the **whole REF string**: `*` matches any run of characters,
including `/` and `@`, and `?` matches one character. All other characters are
literal; there are no regexes or bracket classes. Quote patterns so your shell
does not expand them. Multiple filters are combined with OR. If a document
matches, its parent file record is retained even when that record does not match.

`root*` matches the file REF `root` and document REFs such as `root@Greeting`;
the wildcard crosses the `@` separator. The exact filter `root` matches only the
file record. `*@Greeting` selects that document name across files, together with
each matching document's parent file record.

An empty selection prints nothing and succeeds. An unparseable file remains in
the index with `-` for DETAIL and DESCRIPTION and no document records. A file with
no preamble keeps its document records and shows `-` for DESCRIPTION. Either one
causes status `1`, but only when the filter keeps that file's record in the output.
Use `validate` to diagnose it.

## Read: `query`

```sh
yass query root
yass query root@Greeting
yass query root@Greeting::INPUT root@Greeting::RETURN
yass query --raw root@Greeting
```

`query [--raw] TARGET...` emits a YAML document stream in target order. A file
target emits its preamble, a spec target emits its declared slots, a slot target
emits that slot under the spec name, and a design target emits its design block.

By default, query resolves one level of references:

- Slot-targeted `CONFORMS` inserts the referenced obligations before the carrier
  under one provenance comment. Guarded carriers and guarded inserted obligations
  have their guards conjoined.
- `USES` appends the referenced design once per fragment, with provenance.
- Whole-spec `CONFORMS` and `SEE` remain as authored references.

References inside inserted obligations or appended designs are not recursively
expanded. `--raw` emits the addressed content as authored, with no resolution or
provenance comments. It can retrieve a parsed document whose references are
broken. All requested targets must resolve before query emits anything; an
unresolved target or a failed default resolution leaves standard output empty.

## Locate prose: `find`

```sh
yass find 'supplied name'
yass find --slot RETURN 'hello'
```

`find [--slot SLOT] [--format FORMAT] PATTERN` performs a case-insensitive **literal substring**
search, not a regex, glob, or word-boundary search. It searches obligation prose,
`WHEN` guards, individual lines of design content, and the identifiers and field
values of catalogue records. It does not search names, catalogue field names,
preamble descriptions, or reference targets. A matching catalogue record is written
whole on one line as `IDENTIFIER: {FIELD: VALUE, ...}`.

Records contain `REF`, `WHAT`, and `TEXT`. `WHAT` is the normativity keyword,
`WHEN`, or `content`; a matching field appears once with its full text. The REF
can be passed directly to `query`. `--slot` restricts obligations, while design
content is still searched because designs have no slots. No matches is a
successful empty result. Parse failures allow matches from the remaining files
and produce status `1` with diagnostics on standard error.

## Follow dependencies: `refs`

```sh
yass refs root@Greeting
yass refs --out root@Greeting
yass refs --in root@Greeting::RETURN
```

`refs [--in] [--out] [--format FORMAT] TARGET` reports direct reference edges for one document or
slot. Without flags, or with both flags, it reports both directions. `--out`
shows what the target references; `--in` shows what references it. Records contain
`DIR`, `RELATION`, and the `REF` at the other end. Outgoing records precede
incoming records. The quick-start spec has no references, so these examples
produce no output and succeed.

A whole-spec target includes incoming references to any of its slots; a slot
target selects outgoing references carried in that slot and incoming references
that name that slot. File-only targets are not accepted. Incoming edges are
searched within the project, and unresolved references are omitted; use
`validate` to diagnose them. References are not followed transitively.

## Cite an obligation: `cite`

```sh
yass cite root@Greeting
yass cite root@Greeting::RETURN
yass cite 'root@Greeting::RETURN[1]'
```

`cite [--format FORMAT] TARGET...` writes the citation line of each obligation the
TARGETs address: a spec lists every obligation of its slots, a slot lists its own,
and `[n]` the one obligation at that number. It is how a test is tied to the
obligation it covers without counting obligations by hand. For the quick-start
spec, the first command writes:

```text
yass: root@Greeting::INPUT[1]#eb5ecf72	MUST	accept a nonempty UTF-8 name string
yass: root@Greeting::RETURN[1]#b5ef3e36	MUST	return Hello followed by one space, the supplied name, and an exclamation mark
yass: root@Greeting::SIDE-EFFECT[1]#bff4f7f3	MUST-NOT	write to standard output or modify a file
```

The first field is the body of a citation comment: the marker `yass:`, the
target, `[n]` counting the obligations of the slot that carry a keyword from 1,
and a stamp of eight characters derived from the obligation's wording. A test
carries it in a comment above the test, in whatever comment syntax its language
uses, and [`citations`](cli-checking.md) checks it.

Records contain `CITATION`, `WHAT`, and `TEXT`. Slots are listed in canonical
order and obligations in authored order. A whole-file TARGET lists every spec in
the file that a ref target can address, and a design yields nothing. Nothing is
written for a slot a spec declares twice or for a document outside the project's
spec files, since a citation for either would not resolve. Every TARGET resolves
before any record is written, so one that fails exits with its status and writes
nothing.

A TARGET may also carry its stamp. `cite` then resolves the obligation the stamp
names wherever it has moved in the slot, so a citation made stale by a reordered
slot is refreshed to the obligation it was written for. A stamp no obligation
carries, as after a rewording, reports `yass.ref.unresolved` and exits `3`
rather than naming whatever now sits at that number.
