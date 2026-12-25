# Enterprise AI Orchestration Platform (Ruflo copy)

[![Tests](https://github.com/adityavikramsingh07/Enterprise-AI-Orchestration-Platform/actions/workflows/tests.yml/badge.svg)](https://github.com/adityavikramsingh07/Enterprise-AI-Orchestration-Platform/actions/workflows/tests.yml)

A command line tool that coordinates several AI coding agents: tasks, swarms, shared memory and an MCP server.

> **This is my copy of [Ruflo](https://github.com/ruvnet/claude-flow) 3.5.7 by [ruvnet](https://github.com/ruvnet)** (MIT License, earlier called Claude Flow). The platform is their work. I use the copy to study how agent orchestration is built, and I repaired what stopped it from running from source. See [What I repaired](#what-i-repaired). The original description is in [RUFLO.md](RUFLO.md).

## Run it from source

You need Node.js 20 or newer and [pnpm](https://pnpm.io) 8.

```bash
git clone --depth 1 https://github.com/adityavikramsingh07/Enterprise-AI-Orchestration-Platform.git
cd Enterprise-AI-Orchestration-Platform/v3
pnpm install --frozen-lockfile
pnpm -r build
cd ..
node bin/cli.js --help
```

Then try it in an empty folder, because it writes its files into the folder you are in:

```bash
alias ruflo="node $PWD/bin/cli.js"
mkdir ~/ruflo-test && cd ~/ruflo-test

ruflo doctor                                                        # checks your computer
ruflo memory init
ruflo memory store --key auth --value "Login tokens last 15 minutes" --namespace notes
ruflo memory list --namespace notes
```

If you only want to use Ruflo, take the newest version from the author: `npx ruflo@latest`.

## What I repaired

| Problem when running from source | Fix |
|---|---|
| Every `memory` command failed with `Cannot find package 'sql.js'` | Added the missing package to the CLI and to the lock file |
| `memory list`, `store` and `search` printed their result but never ended | The clean-up timer no longer keeps the program open (`cache-manager.ts`) |
| Tests of `shared`, `security` and `aidefence` could not start when run on their own | The shared setup file is now found from every folder |
| 11 of 13 security test files pointed to a folder that no longer exists | Corrected the paths. 412 security tests run now, before it was 54 |
| Old automatic jobs were made for the author's own setup | One job that builds from source, uses the command and runs the tests |

## Where to look

| Folder | What is inside |
|---|---|
| `v3/@claude-flow/cli` | The command line and the MCP server |
| `v3/@claude-flow/swarm` | How agents are grouped and get their work |
| `v3/@claude-flow/memory` | Shared memory with search |
| `v3/@claude-flow/security` | Input checks, safe paths, safe commands |
| `v3/@claude-flow/guidance` | Rules that agents must follow |
| `v2` | The version before |

## Known limits

- GitHub tests eight parts: `shared`, `security`, `mcp`, `neural`, `claims`, `codex`, `testing` and `guidance`. A few tests in `cli`, `memory`, `plugins`, `swarm` and `aidefence` still fail, as they do in the original code.
- Without the optional embedding model, `memory search` uses a simple stand-in, and its results are rough.
- The speed numbers in [RUFLO.md](RUFLO.md) are the author's. I have not measured them.

## Credits and license

Ruflo is made by [ruvnet](https://github.com/ruvnet) and its contributors: [original repository](https://github.com/ruvnet/claude-flow), [MIT License](LICENSE).

Repairs in this copy: Aditya Singh, 2026 · [GitHub](https://github.com/adityavikramsingh07) · adityavsingh95@gmail.com
