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

## Upgrade from v0.3.x

Before using v0.4.0 with existing jobs, finish them and export any receipts or logs you need. When v0.4.0 opens an older store, it deletes that store and starts fresh. The old job refs stop working. To preserve the old store, set `AGENTIO_STATE_DIR` and `AGENTIO_REGISTRY_DIR` to fresh directories before using v0.4.0. Update JSON consumers for protocol `v:2`.

## Run a job

```sh
agentio check -- make check
agentio run --max-wait 30s -- your-command
```

`check` emits a minimal receipt on success and shows diagnostics on failure.
`run` starts and observes the job in one call, waiting up to 30 seconds by
default. If it returns a pending job, save its `ref` and use bounded
`wait REF --max-wait 20s` calls. Use `--detach` to start a job in parallel.
Operational commands emit one JSON object on stdout. Read `state` and `ref`
before interpreting the exit code:

| Exit | Meaning |
| --- | --- |
| 0 | Success |
| 1 | The job failed or was cancelled |
| 2 | Control, capture or argument error |
| 3 | Still pending: running, or more to read |
| 4 | Unknown outcome: ownership could not be verified |

## Read output

```sh
agentio read "$REF/output" --tail 2KiB
agentio read ./check.log --tail 2KiB
agentio map ./report.md
```

By default output is captured as one stream. Use `--split` to capture
stdout and stderr separately.

A finished job's reply includes a short `preview` when the output is small or
in a recognized format, so check that before reading more. Job logs keep up to
64 MiB per job. Completed, unpinned jobs are reclaimed under storage pressure;
pin evidence that must survive with `agentio store pin "$REF"`.

See the [usage skill](docs/using-agentio-cli/SKILL.md) and [changelog](CHANGELOG.md).
