# Git Configuration

## 1. What is Git?

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

It helps developers:
- Track code changes.
- Maintain project history.
- Create branches.
- Collaborate with team members.
- Restore earlier versions of files.

## 2. Check Git Installation

```powershell
git --version
```

## 3. Configure Git Identity

Git stores the author's name and email with commits.

```powershell
git config --global user.name "Jaydeep Rathore"
git config --global user.email "your-github-email@example.com"
```

Replace the email with the email you want associated with your commits.

## 4. Verify Configuration

```powershell
git config --global user.name
git config --global user.email
git config --list --global
```

## 5. Global vs Local Configuration

| Configuration | Scope |
|---|---|
| `--global` | Applies to the current Windows user across repositories |
| `--local` | Applies only to the current repository |
| `--system` | Applies system-wide |

Local configuration overrides global configuration for the same setting.

## 6. Useful Commands

```powershell
git config --list
git config --show-origin --list
git config --global --edit
```

## 7. Real Company Scenario

When a developer joins a company, they configure Git identity so commits can be associated with the correct author.

Before making a commit, verify the identity:

```powershell
git config user.name
git config user.email
```

## 8. Common Mistakes

- Forgetting to configure Git identity.
- Using an incorrect email.
- Confusing global and local configuration.
- Assuming Git identity and GitHub authentication are the same thing.

**Important:** Git identity identifies the commit author. SSH authentication verifies access to GitHub. They are separate concepts.

## 9. Security

Never store SSH private keys, passwords, access tokens or other credentials in Git repositories.