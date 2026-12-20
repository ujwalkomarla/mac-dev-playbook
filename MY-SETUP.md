# My Mac setup (notes for future me)

This is my fork of [geerlingguy/mac-dev-playbook](https://github.com/geerlingguy/mac-dev-playbook).
Jeff's `README.md` still describes the generic playbook. This file covers **what I changed, why, and how to use it**.

> This repo is public. Nothing work-specific lives in it (see [Private values](#private-values)).

## TL;DR

```bash
git checkout main
# first time only: install roles/collections
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml   # needs community.general + geerlingguy.mac

# dry run, then apply (pick the machine)
ansible-playbook main.yml --limit work-mac     --check --diff
ansible-playbook main.yml --limit personal-mac
ansible-playbook main.yml --limit studio --ask-become-pass     # remote, from my laptop
```

`main.yml` **refuses to run without a single-host `--limit`**, so one Mac's config can't land on another.

## Branches

| Branch | Purpose |
|---|---|
| `master` | Pure mirror of Jeff's upstream. Never commit here. |
| `main` | **My config. Work here.** One branch for all three machines. |
| `personal`, `mac-studio` | Old per-machine branches, kept for history only. Superseded by `main`. Delete once `main` is proven on each Mac. |

Keep `master` in sync by hand:
```bash
git fetch upstream
git push origin upstream/master:master        # fast-forward my master
git checkout main && git merge master         # pull upstream changes into my config
```

## Layout

```
inventory                  one host per Mac; each sets playbook_profile (work / personal / studio)
main.yml                   the playbook (Jeff's, plus my task imports and a config loader)
config/common.yml          everything shared by all Macs
config/work.yml            work-only additions
config/personal.yml        personal-only additions
config/studio.yml          Mac Studio (inference server) additions
config/private.example.yml template for values kept OUT of git
tasks/load-config.yml      loads common + profile + private, merges lists
tasks/osx-defaults.yml     shared macOS defaults (same on every Mac)
tasks/zshrc-local.yml      writes ~/.zshrc.local from the profile
tasks/work-dev.yml         work: SSH config (Secretive), git signing, Colima start
tasks/case-sensitive-volume.yml   work: optional case-sensitive APFS volume
tasks/studio.yml, studio-daemon.yml   studio: LLM services, power settings, Dock, keys
templates/                 ssh_work.conf.j2, zshrc_local.j2, litellm.yaml.j2, llama-router.ini.j2, studio-daemon.plist.j2
```

### How the config merges

Ansible **replaces** lists instead of merging them, so `load-config.yml` builds the final lists itself:

```
final = <name>_common  +  <name>_add   minus  <name>_remove
```

Applies to `homebrew_taps`, `homebrew_installed_packages`, `homebrew_cask_apps`, `dotfiles_files`, and `zshrc_local_lines`.
Order is preserved (matters for zsh lines). Example, in `config/studio.yml`:

```yaml
homebrew_installed_packages_add: [llama.cpp, postgresql@17]
dotfiles_files_remove: [.bashrc, .bash_profile]
```

**To add a package to every Mac:** edit `config/common.yml` only. **To add to one Mac:** its `config/<profile>.yml`.

Useful tags: `homebrew`, `dotfiles`, `osx-defaults`, `zshrc-local`, `work-dev`, `case-sensitive-volume`, `post`.
Example: `ansible-playbook main.yml --limit work-mac --tags osx-defaults`.

## The three machines

| | work-mac | personal-mac | studio |
|---|---|---|---|
| Container runtime | Colima + docker CLI | Colima + docker CLI | OrbStack (alternative to Colima) |
| Keys | Secretive (Secure Enclave) | YubiKey + GPG (`gnupg`, `pass`, `ykman`) | none |
| Language toolchains on host | none (use per-repo dev containers) | none | only what inference needs |
| Extra | AI agents, Wireshark, VNC viewer | Firefox, VLC, Signal, Steam | llama.cpp, LiteLLM, Postgres, daemons |

Shared on all: `git gh tmux tree wget tealdeer uv bash-completion` + three zsh plugins, and casks
`iterm2 rectangle obsidian visual-studio-code hermes-desktop`.

Deliberately **not** installed anywhere: `openssl`, `jq`, `httpie`, `gettext`, `node`, `go`, `ffmpeg` (except Studio).
Reason: Homebrew pulls in dependencies anyway; toolchains belong in containers.

## Design decisions (and why)

- **Containers over host toolchains.** Per-repo dev containers keep the Mac clean. Colima (free, CLI) rather than Docker Desktop (licensing) or OrbStack (paid for commercial use). *Devcontainer definitions are not written yet — see TODO.*
- **Secure Enclave keys for work (Secretive).** Keys are P-256, tied to that Mac, Touch ID per use, can't be copied. GitHub and the lab hosts I tested accept ECDSA P-256. Unattended/automation keys must stay as file keys. YubiKey remains for personal and as the portable fallback. Git signing uses SSH signing (`gpg.format=ssh`) once `secretive_public_key` is set.
- **SSH hostnames.** `work_ssh_hosts` holds short names; the template appends `work_domain` and enables `CanonicalizeHostname`, so `ssh <short>` works. An `~/.ssh/config.d/work.conf` is included from `~/.ssh/config`; my own config stays untouched.
- **Shell: zsh, not fish.** zsh ships with macOS and vendor/bash-style tooling just works. Fish-like behaviour comes from `zsh-autosuggestions`, `zsh-syntax-highlighting`, `zsh-history-substring-search` (load order matters: highlighting after autosuggestions, substring-search last).
- **Dotfiles in their own repo** (`ujwalkomarla/dotfiles`), symlinked by `geerlingguy.dotfiles`. Clone goes to the role default `~/Development/GitHub/dotfiles` on every Mac. Per-machine shell differences are **not** in that repo — see next section.
- **Secure Enclave ≠ GPG.** It can't hold OpenPGP keys, so `pass`/GPG stays on personal.

## Shell config: `.zshrc`, `.zshrc.local`, `.zshrc.secrets`

The dotfiles `.zshrc` ends with:
```zsh
[ -r ~/.zshrc.local ]   && source ~/.zshrc.local     # written by this playbook per machine
[ -r ~/.zshrc.secrets ] && source ~/.zshrc.secrets   # hand-made, chmod 600, never in git
```
Per-machine lines go in `zshrc_local_lines_add` in `config/<profile>.yml`
(e.g. Studio sets `LLM_DIR`, `HF_HOME`, `ll-logs`). **Never put tokens in the playbook** — use `~/.zshrc.secrets`.

First run on an existing Mac: the dotfiles role replaces `~/.zshrc` with a symlink. **Back it up first** and diff against the repo.

## macOS defaults (`tasks/osx-defaults.yml`)

One shared list for all Macs, applied with `community.general.osx_defaults` (idempotent), then Finder/Dock/SystemUIServer restart.
Highlights: fast key repeat (2 / delay 15), press-and-hold off, tap to click, Finder list view + path/status bar + hidden files,
Dock auto-hide + no recents + tile size 80, smart quotes/dashes/auto-correct off, expanded save/print panels,
screenshots to `~/Downloads` as PNG without shadow, Stage Manager off.
Hot corners: top-left and top-right off, bottom-left Mission Control (2), bottom-right App Windows (3).
Caps Lock -> Control is done by `tasks/capslock.yml` (a `hidutil` LaunchAgent, all keyboards).
Per-machine additions: `osx_defaults_extra` in a profile. Corner codes are listed at the top of the task file.

Gotchas I hit: `AppleShowAllFiles` is stored as a *string*, `tilesize` as a *float*, trackpad `Clicking` as an *int*.
`osx_defaults` fails on a type mismatch, so check with `defaults read-type`.
The work Mac is MDM-managed: some values may be reverted. Run `--check` and see.

## Private values

Work email, internal domain, lab hostnames and the volume name are **not in git**. They live in:

```
~/.config/mac-dev-playbook/private.yml      (mode 600, folder 700)
```
Template: `config/private.example.yml`. Override the path with `-e private_config_path=...`.
It is loaded last, so it overrides `config/*.yml`. `tasks/work-dev.yml` and `case-sensitive-volume.yml` **stop with a clear error** if the values are missing.
**Back this file up somewhere private** (it is not recoverable from GitHub).

Also: set a personal `user.email` for commits in this repo. Commits made with the work email leak it.

## Mac Studio (inference server)

Runs from my laptop: `ansible-playbook main.yml --limit studio --ask-become-pass`. It needs sudo for daemons, `pmset`, the GPU wired-memory limit.
`tasks/studio.yml` + `studio-daemon.yml` set up: llama.cpp router (`llama serve`), mlx-audio, LiteLLM proxy, Postgres 17,
LaunchDaemons (`local.studio.*`), power/sleep settings, wired limit (112 GB of 128 GB), Dock layout, and the models layout under `~/LLM`.

**API keys:** created once, never overwritten by a normal run.
- `~/LLM/router.keys` (router key) and `~/LLM/litellm.env` (`LITELLM_MASTER_KEY`, `ROUTER_API_KEY`, `DATABASE_URL`, `LITELLM_SALT_KEY`).
- `~/LLM/litellm.salt` is the salt for values LiteLLM encrypts in Postgres. It is seeded from the existing master key on the first run (LiteLLM used the master key as salt before), then never changes. **Back it up.** Losing it makes stored values unreadable.
- Rotate keys: `ansible-playbook main.yml --limit studio --ask-become-pass -e studio_rotate_keys=true`. Deletes `router.keys` + `litellm.env` (not the salt), regenerates, restarts router + LiteLLM. Every client then needs the new keys.
- I never put real keys in the repo.

Cleanup done on the Studio: removed unused formulae and apps (`go node httpie gnupg jq nmap iperf pv btop mosh restic yq ssh-copy-id`, Llama menu-bar app, ansible uv tool). `hermes-desktop` was adopted into Homebrew with `brew install --cask --adopt`. Ansible runs from my laptop, not the Studio.

## Setting up a brand-new work Mac

**0. Before you start.** Copy `~/.config/mac-dev-playbook/private.yml` from the old Mac to somewhere private (it is not on GitHub).
Let IT finish MDM (Jamf) enrollment first; it may install managed apps and revert some defaults.

**1. Bootstrap**
```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install pipx git
pipx install ansible-core && pipx ensurepath     # open a new terminal afterwards
```

**2. Get the playbook** (roles are gitignored, so install them on every fresh clone or worktree)
```bash
mkdir -p ~/Development/GitHub && cd ~/Development/GitHub
git clone git@github.com:ujwalkomarla/mac-dev-playbook.git     # use https:// if no SSH key yet
cd mac-dev-playbook && git checkout main
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```
Skipping the role install gives: `role 'elliotweiser.osx-command-line-tools' was not found`.

**3. Restore private values**
```bash
mkdir -p -m 700 ~/.config/mac-dev-playbook
cp /path/to/backup/private.yml ~/.config/mac-dev-playbook/ && chmod 600 ~/.config/mac-dev-playbook/private.yml
```
If lost, rebuild from `config/private.example.yml`.

**4. Dry run, then apply**
```bash
ansible-playbook main.yml --limit work-mac --check --diff
ansible-playbook main.yml --limit work-mac
```
On a Mac with an existing `~/.zshrc`, back it up first (the dotfiles role replaces it with a symlink).
The case-sensitive volume task may ask for a password. The work-dev task starts Colima.

**5. Secure Enclave key (Secretive)**
1. Open Secretive and create a Secure Enclave key (Touch ID required).
2. Put the **public** key in `secretive_public_key` in the private file, then re-run the playbook (writes git signing config).
3. Register it on GitHub (authentication + signing) and in `authorized_keys` on the lab hosts. Secretive keys can't be backed up, so every new Mac needs new registrations.
4. Test one host (`ssh wrightsville`) before retiring the YubiKey.

**6. Verify**
`ssh -T git@github.com-extr`; `git commit -S` in a work repo; `colima status` and `docker run hello-world`; `tldr`, `tree` and the zsh plugins in a new shell; a second `--check` run reports no changes.

**7. Stays manual:** VPN, IT-managed Office/Teams, `~/.zshrc.secrets` (hand-made, `chmod 600`), per-repo devcontainers (not written yet).

## History / how we got here

1. Compared this Mac's Homebrew state to Jeff's playbook (formulae, casks, drift).
2. Reset `master` to upstream; created `personal`, `work`, `mac-studio`, and trimmed each package list by hand.
3. Moved dotfiles to my own repo, added zsh plugins, split per-machine lines into `.zshrc.local`.
4. Added the shared macOS defaults task.
5. Collapsed three branches into one (`main`) with `config/common.yml` + per-machine profiles.
6. Moved work-specific values out of git; deleted the `work` branch and rewrote `personal` / `mac-studio` history to drop the work email.

A pre-rewrite backup bundle may exist at `~/mac-dev-playbook-backup-YYYYMMDD.bundle` (**contains the old work details; keep it local, delete when done**).

## Known caveats

- Force-pushing and deleting a branch doesn't make GitHub forget old commits: they can still be fetched by hash until GitHub garbage-collects. To really purge, contact GitHub Support or recreate the repo.
- `ansible-playbook --check` against the Studio needs the become password, otherwise it fails in the Homebrew role before comparing anything.
- Some roles still emit `INJECT_FACTS_AS_VARS` deprecation warnings (harmless, from the upstream roles).
- The `duckduckgo` cask may not exist in Homebrew; if the run fails there, remove it from the profile.
- Studio's inventory has a LAN IP and username (private network, but still in the public repo).

## TODO

- [ ] Write per-repo dev-container definitions (keep them under `files/devcontainers/<repo>/`), validate with one repo, then trim the work package list further.
- [ ] Rewrite `ujwalkomarla/dotfiles` history to remove the work email, then re-sync the Studio's clone.
- [ ] Decide on a single container runtime (Colima everywhere vs. OrbStack on personal/Studio).
- [ ] Run `main` for real on each Mac, then delete the old `personal` and `mac-studio` branches.
- [ ] Move Studio's IP and username into the private file if I want the inventory fully scrubbed.
- [ ] Apply the macOS defaults for real and check what MDM reverts on the work Mac.
- [ ] Decide on `calabash` / `baldhead` / `snickers` ECDSA support (only some lab hosts were checked).
