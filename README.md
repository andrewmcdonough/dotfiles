# Dotfiles

Personal configuration files and system setup, managed with [chezmoi](https://www.chezmoi.io/).

## What's included

- Shell configuration (zsh, with plugins managed by [znap](https://github.com/marlonrichert/zsh-snap))
- Neovim config
- tmux config
- Git config
- Homebrew packages (via Brewfile)

## How it works

[Chezmoi](https://www.chezmoi.io/) manages dotfiles by keeping a source directory (this repo) and applying it to your home directory. Files prefixed with `dot_` are placed as dotfiles in `~`. Run `chezmoi apply` to sync changes.

### Private files

Files prefixed with `encrypted_` are [age](https://age-encryption.org/)-encrypted; edit them with `chezmoi edit <target>`. The key lives in the 1Password item "chezmoi age key" in the personal account (my.1password.com), and `install.sh` fetches it to `~/.config/chezmoi/key.txt`.

`~/.unshared_env` is rendered from a 1Password item named in its encrypted template (`chezmoi edit ~/.unshared_env`): every field in the item's `env` section becomes an `export`, so neither names nor values are in this repo. To add or change a variable, edit the item and run `chezmoi apply`.

`chezmoi init` asks once whether the machine is a work machine. Work-only files (`~/.unshared_aliases`) are only applied when it is; to change the answer, edit `work` under `[data]` in `~/.config/chezmoi/chezmoi.toml`.

## Installation

Clone the repo, then run the install script:

```bash
bash install.sh
```

The script handles platform differences automatically:

- **macOS**: Installs Homebrew (if needed), installs chezmoi via Homebrew, and sets macOS defaults
- **Linux**: Installs chezmoi via its install script
- **Both**: Fetches the chezmoi age key from 1Password, applies chezmoi config and installs Claude Code (if not already present)

## Backups

Restic backs up to Backblaze B2 with client-side encryption. Credentials are stored in 1Password and fetched at runtime — no secrets in this repo.

### Per-machine setup

1. Install restic (`brew install restic` on macOS, `apt install restic` on Linux)
2. Create `~/.config/restic/paths` with one directory per line:
   ```
   /Users/you/Documents
   /Users/you/Projects
   ```
3. On the **first machine only**, initialize the repo: `restic-backup init`
4. Run a backup: `restic-backup`

### Usage

| Command | Description |
|---|---|
| `restic-backup` | Run a backup (reads paths from `~/.config/restic/paths`) |
| `restic-backup init` | Initialize the B2 repo (first machine only) |
| `restic-backup snapshots` | Show snapshots for this host |
| `restic-backup forget --keep-daily 7` | Any restic subcommand (pass-through) |

Common excludes (caches, build artifacts, `.git`, etc.) are managed in `~/.config/restic/excludes` (deployed by chezmoi). Per-machine paths in `~/.config/restic/paths` are not tracked in this repo.
