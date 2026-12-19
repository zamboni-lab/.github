# zamboni-lab/.github

This repository holds the GitHub organization profile for **[Zamboni Lab](https://github.com/zamboni-lab)** (Institute of Molecular Systems Biology, ETH Zurich):

- [`profile/README.md`](./profile/README.md) — organization profile page displayed at `https://github.com/zamboni-lab`.
- [`profile/assets/`](./profile/assets/) — bundled logo assets referenced by the profile README via relative `./assets/...` paths.

## Publishing to GitHub

When you are ready to make this profile live on GitHub, commit the contents and create the public `zamboni-lab/.github` repository:

```bash
git add .
git commit -m "docs: add zamboni-lab organization profile README"
gh repo create zamboni-lab/.github --public --source=. --remote=origin --push
```
