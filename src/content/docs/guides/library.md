---
title: From Your Own Code
description: Run BeDoc from a script or a tool, without the command line.
---

BeDoc is a library as well as a command. Anything the `bedoc` command does,
your own code can do with `BeDoc.new()` and `processFiles()`.

```js
import BeDoc from "@gesslar/bedoc"

const bedoc = await BeDoc.new({
  options: {
    language: "lpc",
    format: "markdown",
    input: "src/**/*.c",
    output: "docs",
  },
})

// When no parser/formatter pair matches, `new` returns a
// {status: "fail", message} object instead of a BeDoc.
if(!(bedoc instanceof BeDoc))
  throw new Error(bedoc.message)

const result = await bedoc.processFiles()

for(const {output} of result.succeeded)
  console.log("Wrote", output.path)

for(const {warning} of result.warned)
  console.warn(warning)

for(const {input, error} of result.errored)
  console.error(input.path, error.message)
```

## Options

`options` takes the same [fields](/start/configuration/#supported-configuration-fields)
as every other source, under the same names and with the same rules:
`language` or `parser`, `format` or `formatter`, `input` or `stdin`.

They are the most specific source, in the place the command line has in the
[hierarchy](/start/configuration/#configuration-hierarchy). The softer sources
still apply beneath them: the `bedoc` section of the `package.json` in the
directory your code runs in, a configuration file, and `BEDOC_*` environment
variables. So a project's own settings fill in whatever your `options` leave
out.

## `BeDoc.new()`

`options` is all `BeDoc.new` needs. It also accepts:

| **Argument**          | **Default**                                               | **Purpose**                                                          |
| --------------------- | --------------------------------------------------------- | -------------------------------------------------------------------- |
| `glog`                | a [Glog](https://github.com/gesslar/toolkit) named `BeDoc` | Where BeDoc logs. Pass your own to control naming, colours or level. |
| `validateBeDocSchema` | built from the schema bundled with BeDoc                  | Validates each action's terms.                                       |
| `source`              | `Environment.NPM`                                         | Which entry point is calling.                                        |

It resolves the options, [discovers](/start/discovery/) the actions,
negotiates their [contracts](/guides/contracts/) and loads any
[hooks](/guides/hooks/), so a BeDoc you get back is ready to run.

- When nothing matches the `language` and `format` asked for, it **returns**
  `{status: "fail", message}`.
- When something is wrong (an option that cannot be read, an action that does
  not load, contracts that do not agree), it **throws**.

## `processFiles()`

`processFiles()` runs every input through the pipeline and resolves with:

| **Field**    | **Holds**                                                              |
| ------------ | ---------------------------------------------------------------------- |
| `totalFiles` | How many sources there were                                            |
| `succeeded`  | One `{input, output}` per file written; both are file objects with a `path` |
| `warned`     | One `{input, warning}` per file that produced nothing to write         |
| `errored`    | One `{input, error}` per file that failed                              |
| `duration`   | The time taken, in milliseconds, as text (`"12.34"`)                   |

A file that fails does not stop the others and does not make `processFiles()`
throw: read `errored`. It throws only when there is nothing to process, which
is what an `input` that matches no files comes to.

The progress display belongs to the `bedoc` command. From your own code
nothing is drawn, and reporting is yours to do from the result.

## Standard input and output

`stdin` and `stdout` are options here too, and mean what they mean
[on the command line](/start/configuration/#standard-input-and-output).

With `stdout: true`, `processFiles()` writes the results to `process.stdout`
itself, once every file has succeeded. Each `succeeded` entry then has no
`output`, and carries its text as `content`:

```js
const bedoc = await BeDoc.new({
  options: {language: "lpc", format: "markdown", input: "src/**/*.c", stdout: true},
})

const {succeeded, errored} = await bedoc.processFiles()

// Nothing was written to standard output if anything failed.
if(errored.length === 0)
  console.error(`Sent ${succeeded.length} documents`)
```

## A worked example

The BeDoc repository has a small watcher that regenerates documentation as
source files change, built on this API:
[`examples/chokidar-as-npm`](https://github.com/gesslar/BeDoc/tree/main/examples/chokidar-as-npm).
