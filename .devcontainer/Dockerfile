# syntax=docker/dockerfile:1
# Keep the official development tools and align the complete Node.js distribution
# (runtime, headers, npm and documentation) with the runtime stage.
FROM node:26.15.0-trixie-slim@sha256:d1bc497dd8ceb2b022365a924f667bca16d1cfe64079911ede70f426a8346818 AS runtime
FROM mcr.microsoft.com/devcontainers/typescript-node:5.2.7-26-trixie@sha256:fa6520fb01b8971e78312715c39672e7299f6abdb040e4b444b42ea0b7cd44d9
COPY --from=runtime /usr/local/ /usr/local/

# The base image already ships git, openssh-client, curl, jq, less, nano, make
# and bash-completion; only the GitHub CLI is added. It comes from GitHub's own
# apt repository because Debian's gh is far behind. apt accepts that repository
# only when it is signed with this key. The key file is committed (source:
# https://cli.github.com/packages/githubcli-archive-keyring.gpg) and CI checks
# its SHA-256 against .devcontainer/apt/SHA256SUMS.
COPY --chmod=644 apt/githubcli-archive-keyring.gpg /usr/share/keyrings/githubcli-archive-keyring.gpg
RUN echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
        > /etc/apt/sources.list.d/github-cli.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends gh \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --chmod=644 shell/gitconfig /etc/gitconfig
COPY --chmod=644 shell/bashrc /etc/devcontainer/bashrc
# github.com host keys: no trust-on-first-use prompt, and no silent acceptance
# of another key. Keys of other hosts go to the user's ~/.ssh/known_hosts.
COPY --chmod=644 ssh/ssh_known_hosts /etc/ssh/ssh_known_hosts

# /commandhistory is the mount point of the shell-history volume. A new named
# volume copies this directory's mode. It is world-writable with the sticky bit
# (like /tmp) because Dev Containers may change the user's UID to match the
# host, and that change only re-owns the home directory.
# gitconfig-ssh is /etc/gitconfig without the rule that turns github.com SSH
# remotes into HTTPS; GIT_CONFIG_SYSTEM can point to it to keep SSH.
# COPY --chmod also applies to the directory it creates, hence the chmod.
RUN install -d -m 1777 /commandhistory \
    && chmod 755 /etc/devcontainer \
    && printf '\n# Dev Container shell additions (history volume, git aliases).\n[ -r /etc/devcontainer/bashrc ] && . /etc/devcontainer/bashrc\n' >> /home/node/.bashrc \
    && cp /etc/gitconfig /etc/devcontainer/gitconfig-ssh \
    && git config --file /etc/devcontainer/gitconfig-ssh --remove-section url.https://github.com/
