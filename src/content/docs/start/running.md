---
title: Running BeDoc
description: What BeDoc prints while it works, where it prints it, and how it exits.
---

This page covers what you see when you run `bedoc`: the progress display, how
warnings and errors are reported, and the exit status a script can rely on.

## The progress display

BeDoc draws one block per source file. The top line is the input, the bottom
line is the output, and between them is one line for each stage a file passes
through:

```text
╭─■ Input src/base64.c (685 bytes)
│  ■ read
│  ■ parse
│  ■ validate
│  ■ format
│  ■ write
╰─■ Output docs/base64.md (674 bytes)
```

| **Stage**  | **What happens**                                                      |
| ---------- | --------------------------------------------------------------------- |
| `read`     | The source is read                                                    |
| `parse`    | The parser turns it into a structured object                          |
| `validate` | That object is checked against the [contract](/guides/contracts/)     |
| `format`   | The formatter renders it to text                                      |
| `write`    | The text is written out                                               |

Each marker shows where that stage stands: waiting, running, done, finished
with a warning, or failed. Paths are shown relative to the directory BeDoc was
run in, and the sizes are filled in as the file is read and written.

### `terse`

`--terse` (`-t`) leaves out the stage lines, so each file takes two lines. It
suits a run over many files.

```text
╭─■ Input src/base64.c (685 bytes)
╰─■ Output docs/base64.md (674 bytes)
```

### In a terminal, and everywhere else

In a terminal, BeDoc draws the display live while it works, on the terminal's
alternate screen, and leaves the finished display behind when it is done.

When standard output is not a terminal (a pipe, a file, most CI logs), or the
`CI` environment variable is set, nothing is redrawn: the display is printed
once, at the end, in its finished state.

### Colour and glyphs

Colour is used when the terminal supports it. `NO_COLOR` turns it off and
`FORCE_COLOR` turns it on, as with most command-line tools.

On a terminal that cannot draw the box characters (the Linux console, or
Windows outside Windows Terminal), BeDoc uses plain ASCII, and the markers
differ in shape so they can be told apart without colour:

| **Marker** | **Meaning** |
| :--------: | ----------- |
| `.`        | waiting     |
| `>`        | running     |
| `#`        | done        |
| `!`        | warning     |
| `x`        | failed      |

### With `stdout`

Under [`--stdout`](/start/configuration/#standard-input-and-output) there is
no progress display at all. Standard output carries the result and nothing
else.

## Warnings and errors

The progress display goes to standard output. Warnings and error reports go to
standard error, so they stay visible when the display is redirected.

A **warning** is one line, and the run carries on:

```text
! No output content for /home/me/project/src/empty.c
```

BeDoc warns when a file produced nothing to write, when a
[hooks](/guides/hooks/) file is missing or exports no hooks, when a package
lists an [action file that does not exist](/start/discovery/), and when one
source [overrides an exclusive option](/start/configuration/#exclusivity) from
another.

An **error** in one file does not stop the others. Every file is still
processed, the ones that succeeded are written, and the failures are reported
together at the end, each with the stage it failed in and the cause.

An error before any file is processed stops the run: an option that cannot be
read, a file that does not exist, an action that fails to load, or a parser
and formatter whose contracts do not agree.

## Exit status

| **Status** | **When**                                                                   |
| :--------: | -------------------------------------------------------------------------- |
| `0`        | Every file was processed. Warnings do not change this.                     |
| `0`        | No installed parser or formatter matched what was asked for. BeDoc prints `No matching actions specified or discovered.` and does nothing. |
| `1`        | One or more files failed.                                                  |
| `1`        | BeDoc could not start.                                                     |

With [`--stdout`](/start/configuration/#standard-input-and-output), finding no
matching parser or formatter is status `1`, with the message on standard
error: a caller is waiting on a result, and there is none to give.
