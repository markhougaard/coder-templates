# Workspace image for Mark's Coder workspaces on VM 103.
# Coder's example base (Ubuntu 26.04, user coder uid 1000 with passwordless sudo,
# git, curl, build-essential, vim, jq, htop, unzip), plus what the dotfiles expect
# (ubuntu/AGENTS.md item 1) that the base lacks, and zsh as the login shell.
FROM codercom/example-base:ubuntu-resolute

USER root
RUN apt-get update && \
    apt-get install --yes --no-install-recommends \
      zsh gpg git-lfs tmux ripgrep gh fzf && \
    rm -rf /var/lib/apt/lists/* && \
    chsh -s /usr/bin/zsh coder

USER coder
