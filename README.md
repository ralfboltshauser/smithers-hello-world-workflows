# smithers-hello-world-workflows

A minimal public Smithers workflow for testing the [smithers.directory](https://smithers.directory) install loop.

## Workflow

- `hello-world` — prints a durable greeting via a static Smithers task

## Install

```bash
npx smithers-directory add ralfboltshauser/smithers-hello-world-workflows
```

## Run

```bash
smithers init
bunx smithers-orchestrator up .smithers/workflows/hello-world.tsx --input '{"name":"world"}'
```

Not affiliated with [smithers.sh](https://smithers.sh).
