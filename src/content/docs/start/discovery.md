---
title: Discovery
---

## Discovery in BeDoc

Discovery in BeDoc is the process of locating the right actions to handle your
request. You can be general or specific:

1. **"Any parser for this language."** Give a `language` (or a `format`) and
   BeDoc finds an installed action that matches. You define **what** you need,
   and BeDoc takes care of **how** that need is fulfilled.
2. **"This parser."** Give a `parser` (or a `formatter`) file and BeDoc uses
   exactly that one.

On top of either, a `mock` directory changes **where** BeDoc looks. It stands
in for the global and local `node_modules`, so only the actions in that
directory can be found. It is meant for development, and everything else works
as it does without it: you still choose by `language`/`format` or by naming a
file. Mock actions are found by file name: `bedoc-<language>-parser.js` and
`bedoc-<format>-formatter.js`, directly in the
[mock directory](/start/configuration/#mock-mode).

The two roles are chosen independently, so you can mix: name a parser file and
ask for a format, or the other way round. Within one role you pick one way:
`language` and `parser` cannot be combined, nor can `format` and `formatter`.

## How It Works
During the Discovery process, BeDoc will:

1. **accept your input**, which may include:
   - a `mock` directory, *or*
   - any configuration expression specifying:
     - language and/or format directives
     - parser and/or formatter directives
2. **search for applicable actions** within:
   - the global NPM `node_modules`
   - the local project's **`node_modules`**
   - the package you are running in, if its `package.json` lists
     [`bedoc.actions`](/guides/modules/#declaring-your-actions)
   A file listed in `bedoc.actions` that does not exist is skipped, with a
   warning naming the package and the file. It can never be the action BeDoc
   selects, so it does not stop the run.
3. **validate all findings**, ensuring that each:
   - contains proper [`meta`](/guides/actions/#static-meta) information
   - defines a valid [`action`](/guides/actions/#anatomy-of-an-action) object
   - adheres to [`contract`](/guides/contracts/) terms

:::caution[Configure Decisively]

Once BeDoc has compiled all viable options, it attempts to pair a parser with a formatter. However, BeDoc does **not** do indecision:

- if it finds more than one pairing, it errors.
- if it finds no valid pairings, it errors.
- BeDoc does not handle ambiguity well. Handle with care.

One case is not an error: when nothing installed matches the `language` or
`format` you asked for at all, BeDoc says
`No matching actions specified or discovered.` and stops. See
[Exit status](/start/running/#exit-status).

:::

## The Discovery Flowchart

Also, here's a **Mermaid diagram** representing the Discovery process.
_(That there are no actual mermaids involved remains a source of deep disappointment.)_

```mermaid
---
config:
  look: classic
  layout: elk
---
flowchart TD
    A["💡 Discovery Process"] -- User Request --> B["📥 Accept Input"]
    B -- Uses Mock --> M["📂 Mock Directory"]
    B -- Search Needed --> S["🔍 Search global/local node_modules"]
    S --> MA["📑 Identify Matching Actions"]
    MA -- Language/Format Criteria --> C1["📝 Language/Format"]
    MA -- Specific Actions --> C2["⚙️ Specific Actions"]
    M -- Skip Search --> V["🏗️ Validate & Verify"]
    C1 --> V
    C2 --> V
    V -- Check Required Fields --> V1["🔍 Check Meta Info"]
    V -- Check Structure --> V2["🛠️ Check Action Object"]
    V -- Check Terms --> V3["📜 Check Contract Terms"]
    V1 --> AOK["✅ Action Approved"]
    V2 --> AOK
    V3 --> AOK
    B@{ shape: decision}
```
