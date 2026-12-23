# SSH Authentication with GitHub

## 1. What is SSH?

SSH stands for Secure Shell. It is a network protocol that provides secure communication between two computers.

Developers commonly use SSH to authenticate with GitHub without entering their GitHub password for every Git operation.

## 2. How SSH Authentication Works

SSH uses a key pair:

- **Private key:** Stored securely on the developer's computer.
- **Public key:** Added to the developer's GitHub account.

GitHub verifies authentication using the corresponding public key.

## 3. Generate an SSH Key

Open PowerShell:

```powershell
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Press Enter to use the default key location.

Set a passphrase for additional protection.

## 4. SSH Key Files

Default Windows location:

```text
C:\Users\USERNAME\.ssh\
```

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |
| `known_hosts` | Trusted server identities |

Never share your private key or passphrase.

## 5. Configure SSH Agent

Open PowerShell as Administrator:

```powershell
Get-Service ssh-agent

Set-Service -Name ssh-agent -StartupType Automatic

Start-Service ssh-agent

Get-Service ssh-agent
```

Expected service status: Running.

Open normal PowerShell:

```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

Enter the passphrase when prompted.

Verify:

```powershell
ssh-add -l
```

## 6. Add Public Key to GitHub

Copy the public key:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```

Then:

1. Open https://github.com/settings/keys
2. Select New SSH key.
3. Enter a descriptive title.
4. Select Authentication Key.
5. Paste the public key.
6. Click Add SSH key.

## 7. Test SSH Authentication

```powershell
ssh -T git@github.com
```

Successful response:

```text
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

The first connection may ask you to verify GitHub's server fingerprint. Check it against GitHub's official documentation before accepting.

## 8. Clone Using SSH

```powershell
git clone git@github.com:USERNAME/REPOSITORY.git
```

Verify remote:

```powershell
git remote -v
```

SSH remote format:

```text
git@github.com:USERNAME/REPOSITORY.git
```

## 9. Useful SSH Commands

```powershell
ssh -V
ssh-add -l
ssh-add -D
ssh -T git@github.com
Get-ChildItem $env:USERPROFILE\.ssh
```

Note: `ssh-add -D` removes all identities from the currently connected agent. Use it carefully.

## 10. Common Problems

| Problem | Possible solution |
|---|---|
| Permission denied (publickey) | Check that the correct public key is added to GitHub |
| SSH agent not running | Start the ssh-agent service |
| Key not loaded | Run ssh-add again |
| Wrong GitHub account | Verify the registered SSH key and account |
| Repository access denied | Check organization and repository permissions |
| Passphrase prompt appears | Unlock the key with its passphrase |

## 11. Security Best Practices

- Never upload a private SSH key to GitHub.
- Never share your passphrase.
- Add only the public key to GitHub.
- Use a passphrase to protect private keys.
- Remove old keys from GitHub when devices are retired.
- Verify server fingerprints when connecting for the first time.

## 12. Practical Verification Checklist

- [ ] SSH key generated.
- [ ] SSH agent configured.
- [ ] Private key loaded into SSH agent.
- [ ] Public key registered with GitHub.
- [ ] GitHub SSH authentication successful.
- [ ] Repository cloned using SSH.
- [ ] Git push tested successfully.

**Learning outcome:** A developer can configure SSH authentication on Windows and securely connect to GitHub.