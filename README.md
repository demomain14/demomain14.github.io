# demomain14.github.io

Personal website and Cydia/Sileo package repository, published with GitHub Pages.

## Add the repository

Use this source URL in Cydia or Sileo:

`https://demomain14.github.io/repo/`

The repository is a flat APT repository. Put `.deb` packages in `repo/debs/`, then regenerate the package indexes from the repository root:

```sh
./repo/update-index.sh
```

The script requires `dpkg-scanpackages` (provided by `dpkg-dev`) and `bzip2`.

Commit and push the package files and the generated `repo/Packages` and `repo/Packages.bz2` files. GitHub Pages will then serve the packages and indexes from the source URL above.
