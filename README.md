# nub-completion

Shell completions for [nub](https://nubjs.com), the all-in-one Node.js toolkit.

Generated from a [usage](https://usage.jdx.dev) spec using `usage-cli`.

## Requirements

- [`usage`](https://usage.jdx.dev/cli/) must be installed and on `$PATH` (it is a runtime dependency of the generated scripts)

## Installation

### zsh

```zsh
cp completion/_nub ~/.zsh/completions/_nub
```

Make sure your `~/.zshrc` includes:

```zsh
fpath=(~/.zsh/completions $fpath)
autoload -Uz compinit && compinit
```

### bash

```bash
cp completion/nub.bash ~/.bash_completions/nub.bash
```

Add to `~/.bashrc`:

```bash
source ~/.bash_completions/nub.bash
```

### fish

```fish
cp completion/nub.fish ~/.config/fish/completions/nub.fish
```

## Updating

Edit `nub.usage.kdl`, then run:

```bash
mask generate
```

This lints the spec and regenerates all completion files in `completion/`.
