# Table of Contents

* [Print a List of Repository Changes](#print-a-list-of-repository-commits)
* [See the Details of a Commit](#see-dthe-details-of-a-commit)
* [Undo a Git Commit](#undo-git-commit)
* [Checkout by Commit Tag](#checkout-by-commit-tag)
* [Clone a repository](#clone-a-repository)
* [Clone the Wiki site for a repository](#clone-the-wiki-site-for-a-repository)
* [Setup SSH Authentication with GitHub](#configure-a-local-repository-to-use-ssh-authentication-with-github)

---

# Print a List of Repository Changes

Changes in git are *commits*, the command below shows the *commit tag* and *commit message*.

```
git log --oneline
```


---

# See the Details of a Commit

Use the Git *commit tag*
```
git show f814dd7
```

---

# Undo a Git Commit

TBD

---

# Checkout by Commit Tag


```
E.g.
```
git checkout a1e8fb5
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

---

# Clone the Wiki site for a repository

```
git clone git@github.com:YOUR_USERNAME/YOUR_REPOSITORY.wiki.git
```

---

# Setup SSH authentication with GitHub

```
git remote set-url origin git@github.com:NadimGhaznavi/kb.wiki.git
```
