# coder-templates

Templates for a self-hosted [Coder](https://coder.com) server (v2.39.6) in a
homelab. The server and its Docker host are set up by the `coder-host` role in
[markhougaard/dotfiles](https://github.com/markhougaard/dotfiles)
(`ubuntu/roles/coder-host.md`).

## docker

Each workspace is a Docker container on the Coder host, with its home on a
Docker volume that is kept when the workspace stops.

Based on Coder's Docker starter template (`examples/templates/docker` at v2.39.6),
with two changes:

- The image is built from `docker/build/Dockerfile`: `codercom/example-base:ubuntu-resolute`
  (Ubuntu 26.04) plus zsh, gpg, git-lfs, tmux, ripgrep, gh and fzf, the tools the
  dotfiles expect. zsh is the login shell. The image tag is a hash of `build/`, so
  a change there gives a new image on the next workspace start.
- No JetBrains module. The code-server module (VS Code in the browser) stays.
- The dotfiles module (1.4.2) applies
  [markhougaard/dotfiles](https://github.com/markhougaard/dotfiles) on every start:
  its `install.sh` sets up the shell and links the config. The URI and branch are
  fixed, so creating a workspace asks for nothing.
- No `GIT_AUTHOR_*`/`GIT_COMMITTER_*` env on the agent: the git identity comes from
  the dotfiles.

The workspace user is `coder` (uid 1000) with passwordless sudo, from the base image.

## Push a change

From a machine with the `coder` CLI, logged in to the server:

```sh
coder templates push docker -d docker --yes
```

Running workspaces show as outdated until they are restarted on the new version
(`coder update <workspace>`).

## License

`docker/main.tf` is a modified copy of Coder's Docker starter template from
[coder/coder](https://github.com/coder/coder), which is licensed under the GNU
Affero General Public License v3.0. The changes are listed above. This repository
is under the same license: see `LICENSE`.
