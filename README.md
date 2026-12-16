# Inject Markdown CLI

Inject Markdown CLI tool that can be used with pre-commit hooks

## Setup [pre-commit](https://pre-commit.com) Hook

This repository enables using [inject-markdown](https://github.com/streetsidesoftware/inject-markdown) as a [pre-commit](https://pre-commit.com) hook.

<!-- x-release-please-start-version -->

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/streetsidesoftware/inject-markdown-cli
    rev: v3.1.2
    hooks:
      - id: inject-markdown
```

<!-- x-release-please-end -->

## Install from GitHub

This repo also supports installing the `inject-markdown-cli` directly from GitHub:

```
npm install -g git+https://github.com/streetsidesoftware/inject-markdown-cli
```

## Usage

`inject-markdown-cli --help`:

<!--- @@inject: static/help.txt --->

```
Usage: inject-markdown [options] <files...>

Inject file content into markdown files.

Arguments:
  files                          Files to scan for injected content.

Options:
  --dry-run                      Process the files, but do not write.
  --clean                        Remove the injected content.
  --no-inject-only               Update the whole file.
  --no-directives                Remove the @@inject directives from files
                                 written to --output-dir.
  --no-rebase-links              Keep relative links in injected Markdown as
                                 written instead of rebasing them.
  --cwd <dir>                    Current Directory
  --output-dir <dir>             Output Directory
  --allow-outside-root <dir>     Allow local @@inject references to resolve into
                                 <dir>, outside the injection root (cwd).
                                 Repeatable.
  --no-must-find-files           No error if files are not found.
  --values-file <[prefix:]path>  Read placeholder values from a file.
                                 Repeatable.
  --value <name=val>             Set a placeholder value. Repeatable.
  --allow-env <NAME>             Allow placeholders to read the environment
                                 variable <NAME>. Repeatable.
  --strict-vars                  Treat an unresolved placeholder as an error.
  --value-alias <new=target>     Make one placeholder name stand for another.
                                 Repeatable.
  --silent                       Only output errors.
  --verbose                      Verbose output.
  --no-summary                   Do not show the summary
  --color                        Force color.
  --no-color                     Do not use color.
  --no-stop-on-errors            Do not stop if an error occurs.
  --write-on-error               write the file even if an injection error
                                 occurs.
  -V, --version                  output the version number
  -h, --help                     display help for command
```

<!--- @@inject-end: static/help.txt --->
