# dotfiles

Git, [GitHub CLI](https://cli.github.com/), shell, [omp](https://omp.sh), and agent-skill setup for macOS and Linux.

```shell
./install.sh
```

The script is safe to rerun. It links or includes files from this repository and moves an existing file aside once (`*.before-dotfiles`) instead of overwriting it. Coder runs it in new workspaces through the dotfiles module.

- `git/`: shared config and SSH commit signing, plus delta where available and the 1Password signer on macOS.
- GitHub CLI (`gh`): installed if missing through Homebrew, or apt on Debian-like hosts with passwordless sudo. Otherwise, the script prints a manual-install link. Authenticate once per machine with `gh auth login`; credentials are not stored here.
- `shell/common.sh`: aliases and `PATH`, sourced from `~/.bashrc` and `~/.zshrc`.
- `omp/config.yml`: omp settings, linked to `~/.omp/agent/config.yml`. Logins are not stored here; run `omp login` once per machine.
- `bazel/bazelrc`: Bazel module registries (Bazel Central Registry and brainhive), linked to `~/.bazelrc`.
- `skills.txt`: global agent skills (repository, folder, and an optional install name when it differs from the folder), copied to `~/.agents/skills` and linked for Claude Code. Installed skills are kept on reruns; `DOTFILES_UPDATE_SKILLS=1 ./install.sh` refreshes them. Skills you keep as symlinks to a local checkout are left alone.
  Includes [HyperFrames](https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes), the video-creation router; it installs specialized workflows on demand.
  Includes [Taste Skill](https://github.com/Leonxlnx/taste-skill) as `design-taste-frontend`, for company and landing-page frontends. Its scripts need Node 22+ and Chrome, Edge, or Chromium; it adds a Claude Code Stop hook that runs its finish gate.
  Includes [awwwards and jury](https://github.com/juliobsz/skills): `awwwards` builds award-caliber sites, `jury` scores any site like an Awwwards jury. Their scripts need Node 20+; Playwright and axe-core are installed on first use (by `awwwards` in the project, by `jury` in `~/.cache/jury`).
- `skills/`: agent skills kept in this repository, linked into `~/.agents/skills` and `~/.claude/skills`.
  - `council`: multi-model review, one delegate per available frontier model (adapted from [tstack](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md)).

## SSH commit signing

`git/gitconfig` enables SSH commit signing. macOS keeps its existing 1Password-backed identity through `git/macos.gitconfig`. Linux Coder containers use the separate **Coder signing** key file instead; no SSH agent or connection to your Mac is needed when committing.

### New Coder containers

The shared key is stored in the **Berkenweg** 1Password vault, item **Coder signing**, concealed field **private key** (`private_key`). Its fingerprint is:

```text
SHA256:/GR4sz+JCgpJp8Euk4wNJotfSrBD322oJe/juvsJGO8
```

The Kubernetes-backed `brainpod-devcontainer`, `palamond-devcontainer`, and `palamond-devcontainer-k8s` templates in [berkenweg](https://github.com/jeroenrinzema/berkenweg#coder) provision it only for workspace owner `jeroenrinzema`:

1. External Secrets Operator reads 1Password into the `coder/coder-signing-jeroenrinzema` Kubernetes Secret. The read-only service-account token stays in the cluster, not in devcontainers.
2. A pod init container stages the key in memory, owned by UID/GID `1000`, and the nested devcontainer receives `/run/secrets/coder-signing/private_key` read-only.
3. The devcontainer CLI applies this dotfiles repository. `install.sh` copies the key to `~/.ssh/git-signing` with mode `0600` and sets a per-machine `user.signingkey` override after the shared Git includes.

Templates must be published from berkenweg before creating workspaces with this setup. Existing containers do not acquire new mounts automatically. The older envbuilder and plain-Docker test templates are not configured for this Kubernetes Secret.

The installer preserves a matching existing key and refuses to overwrite a different key or a symlink. A previously provisioned key remains usable when the mount is absent. Git must support SSH signing (2.34+), and `ssh-keygen` must be installed.

The local key is unencrypted so unattended signing works. Protect workspace storage and backups: anyone with the private key can sign as this identity. Never commit private keys or tokens, bake them into images, or pass them through Terraform state.

### Manual provisioning or recovery

In a Linux container with 1Password CLI installed and authenticated, retrieve the same key rather than generating a new one:

```shell
install -d -m 0700 "$HOME/.ssh"
op read \
  "op://guvyd6ukai75trq3xhf3t4bxgi/3zfokj2umt63yuljzrgd5ssiom/private_key" \
  --out-file "$HOME/.ssh/git-signing" --file-mode 0600
./install.sh
```

Do not use `op read --force` to replace an existing key blindly. A new key would need a separate GitHub registration; restoring this key does not.

Inspect the effective settings with:

```shell
git config --show-origin --get-regexp \
  '^(user\.signingkey|gpg\.format|gpg\.ssh\.program|commit\.gpgsign)$'
ssh-keygen -lf "$HOME/.ssh/git-signing"
```

`SSH_AUTH_SOCK` may be unset and `ssh-add -l` may fail; neither is required for file-backed Git signing.

### GitHub and rotation

Register the public key once on GitHub under **Settings → SSH and GPG keys → New SSH key**, with title **Coder signing** and type **Signing Key**. Derive only the public part with `ssh-keygen -y -f ~/.ssh/git-signing`; never upload the private file.

External Secrets refreshes hourly. A key change in 1Password requires pod recreation to refresh the staged file, and the installer deliberately rejects a different existing local key. Rotation therefore requires registering the new public key, deliberately replacing the old workspace copies, and revoking the old GitHub signing key. Do not restart workspaces with running terminals or agents without planning the interruption.

