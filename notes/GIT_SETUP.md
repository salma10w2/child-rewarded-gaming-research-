# GitHub upload steps

## Create repository
1. Sign in to GitHub and select **New repository**.
2. Name it `child-reward-gaming-research`.
3. Set visibility to **Private** while the research is in progress.
4. Do not initialize with another README (this folder already has one).

## Install and verify Git
Install Git: https://git-scm.com/downloads
```bash
git --version
```

## Initialize and commit
Open Terminal/PowerShell in the extracted project directory:
```bash
git init
git add README.md data docs notes .gitignore
git status
git commit -m "Add research workbook and extraction documentation"
```

## Link and push
Copy the HTTPS URL of your GitHub repository and run:
```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/child-reward-gaming-research.git
git push -u origin main
```
Authenticate through GitHub's browser/credential prompt. Never share a password or token in chat.

## Next workbook version
Replace the workbook in `data/`, update `README.md` and `notes/CHANGELOG.md`, then:
```bash
git add data README.md notes/CHANGELOG.md
git commit -m "Update extraction workbook to v18"
git push
```

## Useful commands
```bash
git status
git log --oneline
git diff --stat
git checkout -- <file>
```

Git preserves file history; it does not validate research. Continue workbook and source QA before commits. Keep copyrighted PDFs, participant data, credentials and API keys out of the repository.
