# Create a new local repository and sync it with a GitHub repository
```
git init
git remote add origin git@github.com:NadimGhaznavi/backups.git
git pull origin main
git push --set-upstream origin main
```

# Clone a repository

An example showing the cloning command to snap a copy of the xmrig/xmrig Github repository.
```
git clone git@github.com:NadimGhaznavi/db4e
```

# Configure a local repository to use SSH authentication with GitHub

```
git remote set-url origin git@github.com:NadimGhaznavi/kb.wiki.git
```