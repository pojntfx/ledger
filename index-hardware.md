---
title: Interim RSA-4096 Token2 OpenPGP and SSH Setup Before PQC Hardware
date: 2026-12-14T23:51:01+01:00
updated: 2026-12-14T23:51:01+01:00
excerpt: Set up a Token2 card with RSA-4096 OpenPGP keys, GnuPG SSH authentication, public-key exports, and offline recovery.
keywords:
  - token2
  - openpgp
  - gnupg
  - ssh
  - rsa-4096
  - smartcard
draft: true
---

> This should be safe to use for SSH authentication (if keys are revoked before attacks on 4096-bit RSA are possible, assuming the SSH agent upgrades to temporary pqc keys) but not for GPG or SSH signing (since signatures can be forged and, without the agents upgrading to pqc, traffic is vulnerable to store and decrypt later) after that RSA breakage event

> I'd recommend using this for now (since the alternative is trivially phishable non-hardware keys) and then switching to pqc hardware once it becomes available

- Use two Token2 cards. Repeat this procedure for the primary and secondary cards.
- Insert one card.
- Check that no existing OpenPGP data is needed. The factory reset erases all OpenPGP keys and data.
- Open the working directory:

```bash
cd ~/Téléchargements
```

- Start the card editor:

```bash
gpg --card-edit
```

- At the `gpg/card>` prompt, run:

```text
admin
factory-reset
```

- Confirm both warnings. Enter `yes` when requested.
- Run `quit`.
- Reconnect the card if GnuPG requests it.
- Check the card:

```bash
gpg --card-status
```

- The factory-reset OpenPGP PINs are:
  - User PIN: `123456`
  - Admin PIN: `12345678`
- Open the card editor again:

```bash
gpg --card-edit
```

- Enable admin commands and open the PIN menu:

```text
admin
passwd
```

- Select `1` to change the User PIN.
- Enter `123456` as the current PIN.
- Enter and confirm the new User PIN.
- Select `3` to change the Admin PIN.
- Enter `12345678` as the current Admin PIN.
- Enter and confirm the new Admin PIN.
- Optional: select `4` to set a Reset Code for User PIN recovery.
- Select `Q`.
- At the `gpg/card>` prompt, run:

```text
key-attr
```

- Complete all three prompts:
  - Signature key: select `1` for RSA, then enter `4096`.
  - Encryption key: select `1` for RSA, then enter `4096`.
  - Authentication key: select `1` for RSA, then enter `4096`.
- Run `quit`.
- Verify the attributes:

```bash
gpg --card-status
```

- Check for:

```text
Key attributes ...: rsa4096 rsa4096 rsa4096
```

- Open the card editor again:

```bash
gpg --card-edit
```

- Generate the keys:

```text
admin
generate
```

- Answer `n` to `Make off-card backup of encryption key? (Y/n)`.
- Confirm replacement if GnuPG asks about existing keys.
- Enter `1y` for the expiry.
- Enter this identity:
  - Real name: `Felicitas Pojtinger`
  - Email: `felicitas@pojtinger.com`
  - Comment: `Personal key on my home Token2 smartcard`
- Select `O` to confirm.
- Enter the OpenPGP PINs when requested.
- Run `quit` after generation finishes.
- Copy the full 40-character fingerprint from the `pub` output.
- Use that fingerprint instead of `PASTE_THE_FULL_FINGERPRINT_HERE` below.
- Export the OpenPGP public certificate:

```bash
gpg --armor --export PASTE_THE_FULL_FINGERPRINT_HERE > fels-token2-smartcard-home.asc
```

- Export the SSH authentication public key:

```bash
gpg --export-ssh-key PASTE_THE_FULL_FINGERPRINT_HERE > fels-token2-smartcard-home.pub
```

- Enable GnuPG’s SSH agent:

```bash
grep -qxF 'enable-ssh-support' ~/.gnupg/gpg-agent.conf || printf '%s\n' 'enable-ssh-support' >> ~/.gnupg/gpg-agent.conf
gpgconf --kill gpg-agent
```

- Configure the current shell:

```bash
export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"
```

- Preserve that setting for future Bash shells:

```bash
grep -qxF 'export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"' ~/.bashrc || printf '%s\n' 'export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"' >> ~/.bashrc
```

- Detect the card and check the agent:

```bash
gpg --card-status
ssh-add -L
```

- Check that the agent exposes the RSA-4096 key:

```bash
ssh-add -L | ssh-keygen -lf -
```

- Install the single line from `fels-token2-smartcard-home.pub` in the target user’s `~/.ssh/authorized_keys` file.
- For user `pojntfx`, use `/home/pojntfx/.ssh/authorized_keys`, not `/root/.ssh/authorized_keys`.
- Test the connection:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no pojntfx@vsock/3
```

- Enter the OpenPGP User PIN when requested.
- Upload the public OpenPGP certificate to keys.openpgp.org:

```bash
gpg --keyserver hkps://keys.openpgp.org --send-keys PASTE_THE_FULL_FINGERPRINT_HERE
```

- Complete the email verification.
- Construct the public certificate URL:

```text
https://keys.openpgp.org/vks/v1/by-fingerprint/PASTE_THE_FULL_FINGERPRINT_HERE
```

- This endpoint returns the ASCII-armored public certificate.
- Do not use the `/verify/...` URL on the card.
- Open the card editor:

```bash
gpg --card-edit
```

- Store the public certificate URL:

```text
admin
url
```

- Enter the complete `by-fingerprint` URL.
- Run `quit`.
- Verify the stored URL:

```bash
gpg --card-status
```

- Check the `URL of public key` line.
- To import the public certificate on another machine, insert the card and run:

```bash
gpg --card-edit
```

- At the `gpg/card>` prompt, run:

```text
fetch
quit
```

- The card stores only the URL. Keep the public certificate available at that URL.
- Add `fels-token2-smartcard-home.asc` through the OpenPGP or GPG key settings on GitHub and Forgejo/Codeberg.
- Add `fels-token2-smartcard-home.pub` through the SSH key settings on GitHub, Tangled, and Forgejo/Codeberg.
- Do not upload the SSH `.pub` file to OpenPGP keyservers.
- Print this revocation certificate for offline backup:

```text
~/.gnupg/openpgp-revocs.d/PASTE_THE_FULL_FINGERPRINT_HERE.rev
```

- Store the printed certificate separately from the card. Do not publish it.
- The public output files are:
  - `fels-token2-smartcard-home.asc`
  - `fels-token2-smartcard-home.pub`
- Repeat the procedure for the second card. Use `-mobile` and `-home` filenames and distinct card comments.
- Enrol at least two hardware keys on every service every time. Enrol both the primary and secondary keys.
- Hardware private keys cannot be exported or backed up. The second enrolled hardware key is the backup.
