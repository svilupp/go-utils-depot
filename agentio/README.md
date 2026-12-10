# agentio

Run long local jobs in the background and read their output through small,
bounded JSON replies. Inspect large logs and files a page at a time.

Built for coding agents: a job keeps running after the call returns, its handle
stays valid across sessions, and every reply fits a byte budget (4 KiB by
default).

## Install

```sh
mkdir -p ~/.local/bin
eget svilupp/go-utils-depot --tag 'agentio/' --to ~/.local/bin
agentio --version
```

Put the install directory on `PATH`. Agentio runs on macOS and Linux. Update an
installed binary with `agentio self update`, which needs `eget` on `PATH`.

## Run a job

```sh
agentio run -- make check
# If run returns a running job (exit 3), save its ref as REF.
agentio wait "$REF" --max-wait 20s
```

Plain `run` observes for up to five seconds and returns early when the job
finishes. Use `--yield 0s` to get the handle at once and do other work, and
`watch REF` to follow job stages. Every command prints one JSON object on
stdout. Parse it before reading the exit code:

| Exit | Meaning |
| --- | --- |
| 0 | Success |
| 1 | The job failed or was cancelled |
| 2 | Control, capture or argument error |
| 3 | Still pending: running, or more to read |
| 4 | Unknown outcome: ownership could not be verified |

## Read output

```sh
agentio read "$REF/stdout" --tail 2KiB
agentio read ./check.log --tail 2KiB
agentio map ./report.md
```

A finished job's reply includes a short `preview` when the output is small or
in a recognized format, so check that before reading more. Job logs keep up to
64 MiB per job. Completed, unpinned jobs are reclaimed under storage pressure;
pin evidence that must survive with `agentio store pin "$REF"`.

See the [usage skill](docs/using-agentio-cli/SKILL.md) and [changelog](CHANGELOG.md).
