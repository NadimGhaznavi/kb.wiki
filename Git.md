# Table of Contents

* [Create a new local repository and sync it with a GitHub repository](#create-a-new-local-repository-and-sync-it-with-a-github-repository)
* [Clone a repository](#clone-a-repository)
* [Clone the Wiki site for a repository](#clone-the-wiki-site-for-a-repository)
* [Configure a local repository to use SSH authentication with GitHub](#configure-a-local-repository-to-use-ssh-authentication-with-github)
* [Print a list of repository changes](#print-a-list-of-repository-changes)
  * [Undo Git changes](#undo-git-changes)

# Print a list of repository changes
```
git log --oneline
```
This shows the commit message and the commit tag.

## Undo Git changes
```
git checkout COMMIT-TAG
```
E.g.
```
git checkout a1e8fb5
```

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

Another example, cloning the Monero XMR's P2Pool software by SChernykh, but this time we also
clone any *3rd Party* software which the build depends on. In the case of P2Pool, that's a significant amount of additional software and having the exact versions is critical for a 
successful build. If you don't use `--recursive` when cloning this repository your build will
complain about missing dependencies in the *external* directory.
```
git clone --recursive https://github.com/SChernykh/p2pool
```
# Clone the Wiki site for a repository
```
git clone git@github.com:YOUR_USERNAME/YOUR_REPOSITORY.wiki.git
```

# Configure a local repository to use SSH authentication with GitHub

```
git remote set-url origin git@github.com:NadimGhaznavi/kb.wiki.git
```
