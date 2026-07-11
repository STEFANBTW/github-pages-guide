# Clone & Upload Repository to Your GitHub

## Step 1: Clone the Repository
```bash
git clone https://github.com/ORIGINAL-OWNER/repo-name.git
cd repo-name
```

## Step 2: Change Remote to Your GitHub Repo
```bash
git remote remove origin
git remote add origin https://github.com/STEFANBTW/your-new-repo.git
```

## Step 3: Push to Your Repo
```bash
git push -u origin main
```

When prompted:
- **Username:** STEFANBTW
- **Password:** Your PAT (get from https://github.com/settings/tokens)

Done. Your cloned repo is now on your GitHub account.
