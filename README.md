# Rsync

An ESM, TypeScript-first `rsync` wrapper for Node.js with a Promise-based API.

Originally forked from [mattijs/node-rsync](https://github.com/mattijs/node-rsync). This repository publishes `@moritzloewenstein/rsync` and has its own API.

## Installation

Install the `rsync` executable on your system and make sure it is on `PATH`, or pass its path as `executable`.

```sh
npm install @moritzloewenstein/rsync
```

## Usage

```ts
import Rsync, { type RsyncOptions } from "@moritzloewenstein/rsync";

const options: RsyncOptions = {
	source: "./project/",
	destination: "user@server:/backup/project/",
	flags: "avz",
	shell: "ssh",
	exclude: ["node_modules", ".git", "*.log"],
	progress: true,
};

const rsync = new Rsync(options);
const { code, cmd } = await rsync.execute(
	(data) => process.stdout.write(data),
	(data) => process.stderr.write(data),
);
console.log(`rsync finished with code ${code}: ${cmd}`);
```

**Use trusted configuration only.** This version launches `rsync` through a local shell. Do not pass untrusted paths or option values.

## API

Pass configuration to `new Rsync(options)`. The package exports `RsyncOptions`, `RsyncResult`, and `RsyncError` as TypeScript types.

| Options                       | Behavior                                                                                                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `source`, `destination`       | A source path or array of source paths, and one destination. Use rsync's path syntax, including a trailing slash to copy a directory's contents.                                     |
| `flags`                       | Short flags without the leading dash, such as `"avz"` or `["a", "v", "z"]`. Named switches such as `archive`, `compress`, `recursive`, and `dry` are also available.                 |
| `shell`, `executableShell`    | `shell` sets rsync's remote shell (`--rsh`, e.g. `"ssh -p 2222"`). `executableShell` selects the local shell used to launch rsync (default: `/bin/sh`).                              |
| `executable`, `cwd`, `env`    | The executable (default: `rsync`), the working directory, and the process environment. When supplying `env`, spread `process.env` if you want to keep the inherited values.          |
| `exclude`, `include`          | A pattern or array of patterns. This wrapper emits all exclusions before inclusions. Rsync uses the first matching filter rule, so `exclude: "*"` cannot be overridden by `include`. |
| `delete`, `progress`, `chmod` | Enable `--delete` or `--progress`, or supply one or more `--chmod` values. Use `dry: true` to preview a transfer before enabling deletion.                                           |
| `set`                         | Additional rsync options, e.g. `{ "max-size": "100m", "itemize-changes": null }`. Use `null` for an option without a value.                                                          |
| `output`                      | A pair of callbacks for stdout and stderr `Buffer` chunks.                                                                                                                           |

- `execute(stdoutHandler?, stderrHandler?)` starts the transfer. The Promise resolves to `{ code, cmd }` on success. If rsync exits unsuccessfully, it rejects with an `RsyncError` carrying `code` and `cmd`. A failure to launch the process rejects with the original Node.js error. The optional handlers replace the corresponding output callbacks.
- `command()` and `toString()` return the formatted shell command. `args()` returns its argument fragments with shell escaping applied where needed.
- `executable()`, `source()`, and `destination()` return the configured executable, source paths, and destination.

## Development

Use the Node and pnpm versions in `package.json` under `engines`. The orb setup installs those versions and the local `rsync` executable.

```sh
pnpm install --frozen-lockfile
pnpm biome:ci
pnpm typecheck
pnpm test
pnpm build
```

The test suite requires `rsync` on `PATH`. See [LICENSE](LICENSE) for the MIT license.
