# scoop-bucket

[![CI](https://github.com/kjanat/scoop-bucket/actions/workflows/ci.yaml/badge.svg)](https://github.com/kjanat/scoop-bucket/actions/workflows/ci.yaml)

[Scoop](https://scoop.sh) bucket for kjanat's tools: actionlint, runner, svg and more.

```powershell
scoop bucket add kjanat https://github.com/kjanat/scoop-bucket
scoop install kjanat/actionlint
```

## Packages

| Manifest | Commands | Windows architectures |
| --- | --- | --- |
| [actionlint](bucket/actionlint.json) | `actionlint` | x86, x64, ARM64 |
| [envctl](bucket/envctl.json) | `envctl` | x64, ARM64 |
| [fsql](bucket/fsql.json) | `fsql` | x64, ARM64 |
| [kprint](bucket/kprint.json) | `kprint` | x64, ARM64 |
| [rshellcheck](bucket/rshellcheck.json) | `rshellcheck` | x86, x64, ARM64 |
| [runner](bucket/runner.json) | `runner`, `run` | x86, x64, ARM64 |
| [shellcheck](bucket/shellcheck.json) | `shellcheck` | x64 |
| [svg](bucket/svg.json) | `svg-format`, `svg-lint`, `svg-language-server` | x86, x64, ARM64 |

`scoop install actionlint` without the bucket prefix resolves to the `actionlint` in
Scoop's main bucket, which is the upstream project. Use `kjanat/actionlint` for this
fork.

## Tab completion

PowerShell loads completions from your profile. Add one line to `$PROFILE`:

```powershell
actionlint -completion powershell | Out-String | Invoke-Expression
```

## How manifests get here

[GoReleaser][goreleaser] publishes [actionlint][actionlint] directly. Change its manifest
in the upstream `.goreleaser.yaml`.

[Renovate](renovate.jsonc) opens one PR per other package. Each group includes the version
and one URL and SHA-256 pair per architecture. The digest comes from the matching GitHub
release asset. Keep the version next to the homepage and each URL next to its hash and
optional extraction directory so Renovate can update them together.

Renovate squash-merges first-party releases after CI passes. Upstream ShellCheck
updates require review. CI runs Scoop's bucket tests, installs each listed architecture
with Scoop and runs the x64 commands.

## License

[MIT](LICENSE). Each package carries its own license, named in its manifest.

[actionlint]: https://github.com/kjanat/actionlint
[goreleaser]: https://goreleaser.com/customization/scoop/
