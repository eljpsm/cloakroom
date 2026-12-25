# cloakroom

Context-dependent Git identities compiled to native Git conditional includes.

## Install

```bash
# Straight from GitHub:
cargo install --locked --git https://github.com/eljpsm/cloakroom

# With Nix:
nix profile add github:eljpsm/cloakroom

# From a clone (installs to ~/.cargo/bin):
make install
```

Prebuilt Linux binaries are on the [releases
page](https://github.com/eljpsm/cloakroom/releases). Remote (`remotes`) rules
use Git's `hasconfig` condition, which needs Git `2.36` or newer. Programs built
on libgit2 ignore remote rules. Path rules work on any Git with conditional
includes. `status` and `doctor` need Git `2.26` or newer.

## Usage

```bash
# Create ~/.config/cloakroom/config.toml unless it exists, apply it, and add one
# include to the global gitconfig. Needed once per machine, safe to run again.
cloakroom init

# Validate the config and regenerate the gitconfig files.
cloakroom apply

# Explain which identity Git resolves here and which profile provided it.
cloakroom status

# Check config, generated files, the managed include, and the identity in
# the current repository.
cloakroom doctor
```

| Exit code | Description                                                  |
| --------- | ------------------------------------------------------------ |
| `0`       | Clean.                                                       |
| `1`       | Issues found.                                                |
| `2`       | Operational failure, or an invalid config in `init`/`apply`. |

## Configuration

`~/.config/cloakroom/config.toml` (or `$XDG_CONFIG_HOME/cloakroom/`):

```toml
[profiles.personal]
name = "Your Name"
email = "you@example.com"

[profiles.work]
name = "Your Name"
email = "you@work.example.com"

# The default identity. / matches every repository, and later rules override it.
[[rules]]
profile = "personal"
path = "/"

# Select by repository location. Git expands a leading ~. End the path with /,
# also for a single repository. If a parent folder is a symlink, write the real
# path. A linked worktree counts as its main repository. Set case_insensitive =
# true to match case-insensitively (gitdir/i).
[[rules]]
profile = "work"
path = "~/src/work/"

# Select by remote URL, SSH or HTTP(S). Patterns are Git wildmatch globs,
# matched against the URL as stored, before insteadOf.
[[rules]]
profile = "work"
remotes = [
  "git@github.com:example/**",
  "https://github.com/example/**",
]
```

- A rule has either `path` or `remotes`, never both.
- When several rules match a repository, the last one in the file wins,
  mirroring Git's own last-include-wins order.
- A profile with no rules is allowed. Nothing selects it.
- Keep any `[user]` section in your global gitconfig above cloakroom's include.
  Git uses the last value it reads.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
