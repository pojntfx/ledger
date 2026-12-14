---
title: Forward GPG and SSH Agents into a GNOME Boxes VM
date: 2026-12-15
updated: 2026-12-15
excerpt: Use OpenSSH socket forwarding and VSOCK to share an OpenPGP smartcard with a Fedora guest.
header: ./static/header.webp
headerAlt: |
  "Cable Network" by Taylor Vick on Unsplash
keywords:
  - gnome-boxes
  - gpg
  - openpgp
  - ssh
  - smartcard
  - vsock
draft: true
---

- Full setup for GNOME OS host, Fedora 45 guest, `pojntfx@vsock/3`, and guest port `3080`.

- Host: configure `gpg-agent` for current and future Bash shells:

```bash
grep -qxF 'enable-ssh-support' ~/.gnupg/gpg-agent.conf || printf '%s\n' 'enable-ssh-support' >> ~/.gnupg/gpg-agent.conf

grep -qxF 'export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"' ~/.bashrc || printf '%s\n' 'export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"' >> ~/.bashrc

export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"
```

- Host: restart the agent with all required sockets:

```bash
gpgconf --kill gpg-agent
systemctl --user enable --now gpg-agent.socket gpg-agent-extra.socket gpg-agent-ssh.socket
gpg --card-status
ssh-add -L
test -S "$(gpgconf --list-dirs agent-extra-socket)" && printf '%s\n' 'GPG extra socket ready'
```

- Guest: allow SSH to replace stale forwarding sockets:

```bash
printf '%s\n' 'StreamLocalBindUnlink yes' | sudo tee /etc/ssh/sshd_config.d/50-agent-forwarding.conf
sudo sshd -t
sudo systemctl reload sshd
```

- Host: import both published OpenPGP certificates into the guest:

```bash
curl -fsSL https://github.com/pojntfx.gpg | ssh pojntfx@vsock/3 'gpg --import'
```

- Host: stop and mask the guest’s local agent:

```bash
ssh pojntfx@vsock/3 'systemctl --user stop gpg-agent.socket gpg-agent-ssh.socket gpg-agent.service; systemctl --user mask --runtime gpg-agent.service gpg-agent.socket gpg-agent-ssh.socket; install -d -m 700 "/run/user/$(id -u)/gnupg"'
```

- Host: determine the socket paths:

```bash
GPG_LOCAL="$(gpgconf --list-dirs agent-extra-socket)"
GPG_REMOTE="$(ssh pojntfx@vsock/3 gpgconf --list-dirs agent-socket)"
SSH_LOCAL="$(gpgconf --list-dirs agent-ssh-socket)"
SSH_REMOTE="/run/user/$(ssh pojntfx@vsock/3 id -u)/gnupg/S.gpg-agent.host-ssh"
```

- Host: open the primary forwarded session:

```bash
ssh -t \
  -o ExitOnForwardFailure=yes \
  -R "$GPG_REMOTE:$GPG_LOCAL" \
  -R "$SSH_REMOTE:$SSH_LOCAL" \
  -L 127.0.0.1:3080:127.0.0.1:3080 \
  pojntfx@vsock/3 \
  "export SSH_AUTH_SOCK='$SSH_REMOTE'; exec bash -l"
```

- Guest: configure additional Bash shells to use the forwarded SSH agent:

```bash
grep -qxF 'export SSH_AUTH_SOCK="/run/user/$(id -u)/gnupg/S.gpg-agent.host-ssh"' ~/.bashrc || printf '%s\n' 'export SSH_AUTH_SOCK="/run/user/$(id -u)/gnupg/S.gpg-agent.host-ssh"' >> ~/.bashrc

source ~/.bashrc
```

- Guest: verify both agents:

```bash
gpg-connect-agent --no-autostart 'GETINFO version' /bye
gpg --no-autostart --list-secret-keys
ssh-add -L
ssh-add -L | ssh-keygen -lf -
```

- Host: open additional guest terminals normally:

```bash
ssh pojntfx@vsock/3
```

- Host: access guest port `3080`:

```text
http://127.0.0.1:3080
```

- Keep the primary forwarded session open. All additional guest terminals depend on it.
- A guest reboot removes the runtime masks. Repeat the stop-and-mask command after each guest reboot.
