<p align="center">
  <img src="docs/banner.svg" alt="depfix: a breaking change in a provider SDK becomes a verified pull request" width="100%">
</p>

<p align="center">
  <a href="https://github.com/bedilk/depfix_api/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/bedilk/depfix_api/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="Source Available license" src="https://img.shields.io/badge/license-Source%20Available-orange.svg"></a>
  <img alt="Python 3.11+" src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="Linux, macOS" src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS-000000">
  <img alt="LLM: Gemini, Claude on Bedrock, Ollama" src="https://img.shields.io/badge/LLM-Gemini%20%7C%20Bedrock%20%7C%20Ollama-8b5cf6">
  <a href="https://github.com/astral-sh/ruff"><img alt="Ruff" src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json"></a>
  <a href="https://mypy-lang.org/"><img alt="mypy" src="https://img.shields.io/badge/types-mypy-2a6db2"></a>
</p>

**depfix** is Dependabot for APIs. When a provider such as OpenAI, Stripe or Sentry ships a
breaking change, depfix finds every place your code calls the old API, rewrites those call
sites, runs your own test suite before and after, and hands you the result as a reviewable
diff or pull request.

One idea runs through it: only the code rewrite needs a model. Detecting the change, deciding
whether it touches your repository, finding the call sites, bumping the version and checking
the result are all done in code, so they are repeatable and cost nothing.
[docs/decisions.md](docs/decisions.md) records why each piece works the way it does.

```
depfix scan --path ./my-app --provider openai
```

> **Alpha.** This is under active development. Expect rough edges, and expect commands and
> settings to change between 0.x releases. Start with `--dry-run` or `--no-save`.

## Why not just Dependabot

Dependabot moves version numbers. When the new version renames or removes an API, the bump
compiles into a failing build, and someone still has to find and rewrite every call site.

| | Dependabot | depfix |
|---|---|---|
| Notices a new release | yes | yes, from registries, GitHub releases and OpenAPI spec diffs |
| Knows which of your lines use the changed API | no | yes, with a confidence level per call site |
| Rewrites those lines | no | yes: codemods where they exist, a model where they don't |
| Runs your tests on the result | in your CI, after the PR | before the PR, and drops edits that break them |
| Bumps the manifest and lockfile | yes | yes, in the same change |
| Says when a release does not affect you | no | yes: `current`, `no_call_sites`, `version_not_affected` |

The honest caveat: the rewrite is only as good as the model and the evidence. A change that a
release note describes vaguely produces a low-confidence edit, and depfix reports it that way
instead of guessing. Every generated fix stays a proposal until your tests and a reviewer
accept it.

## Install

Python 3.11 or newer, `git`, and Node.js 20+ with npm for JavaScript and TypeScript
repositories. Linux and macOS are supported.

```
git clone https://github.com/bedilk/depfix_api
cd depfix_api
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env     # fill in the keys
```

| variable | required | purpose |
|---|---|---|
| `LLM_PROVIDER` | no | `gemini` (default), `bedrock` or `ollama` |
| `GOOGLE_API_KEY` | for Gemini | code rewrites with Gemini |
| `BEDROCK_PROFILE` or `BEDROCK_ACCESS_KEY` + `BEDROCK_SECRET_KEY` | for Bedrock | code rewrites with Claude on Amazon Bedrock |
| `OLLAMA_MODEL` | for Ollama | local rewrites; code never leaves the machine |
| `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY_PATH` | for remote repos | clone, branch and open PRs through a GitHub App |
| `DATABASE_URL` | no | defaults to a local SQLite `depfix.db`; Postgres for shared use |

Every variable is listed in [.env.example](.env.example) and in the
[configuration reference](docs/reference.md#configuration).

## First run

```
depfix init                                             # create the database, check keys and tools
depfix scan --path ./my-app --provider openai --no-save # what changed upstream, and what it touches here
depfix plan acme/widgets --provider openai              # scan, rewrite and test in a throwaway checkout; no PR
depfix apply acme/widgets --provider openai             # open the PR from exactly that plan
depfix eval --no-llm                                    # score the pipeline on the bundled corpus
```

`plan` writes a plan artifact with the exact diffs and the base commit. `apply` replays that
artifact without calling a model again, and refuses if the repository has moved underneath it.
A repository is only ever changed when you name it on the command line, or when it opts in
with a [`.depfix.yml`](.depfix.yml.example) for fleet runs.

## How it works

1. **Watch.** Provider feeds declared in `providers.yaml` (npm and PyPI versions, GitHub
   releases, OpenAPI specs) are polled, and each new event is recorded.
2. **Classify.** Spec diffs and version moves are classified in code. Release-note prose goes to
   a model, and a change is kept only if its evidence is quoted verbatim from the source.
3. **Scan.** The repository's manifests and lockfiles give the installed version; imports are
   traced to call sites, each with a `HIGH`, `MEDIUM` or `LOW` confidence.
4. **Plan.** Each affected file is rewritten (codemod first, model second), syntax-checked,
   and run against the repository's own tests before and after. Edits that fail are dropped.
5. **Apply.** The kept edits, the manifest bump and the refreshed lockfile go into one branch
   and one pull request, with the evidence and the test results in its description.

## Ecosystems

| Tier | Ecosystems | What you get |
|---|---|---|
| Fix and verify | JavaScript and TypeScript (npm), Python (PyPI), Go, Ruby | call-site scan, rewrite, syntax check, install and test before and after |
| Scan only | Java, Kotlin, Rust, PHP, C#, Swift | dependency detection and call-site flagging; no edit that can't be verified |

## Read more

- [Reference](docs/reference.md): every command, the full configuration table, Docker and CI
- [Design decisions](docs/decisions.md): why each part works the way it does
- [Onboarding](docs/onboarding.md): a walkthrough of the codebase
- [Results](docs/RESULTS.md): what real-repository runs produced
- [Example repo config](.depfix.yml.example): opting a repository in, filters and PR settings

## Contributing

Bug reports with the command, its output and the repository (or a minimal copy) are the most
useful thing you can send. Before a pull request, `make lint`, `make typecheck` and `make test`
must pass. The ground rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Built by

Bedil Karimov and Tohir Saidzoda.

## License

[depfix Source Available License](LICENSE): free for non-commercial use; commercial use needs a
separate license.
