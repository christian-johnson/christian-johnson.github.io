# christian-johnson.github.io

This is the repo for my personal site.

## Publishing

- New posts should be placed in the `content/posts/` directory, following the pattern of the other posts.
- New publications should be added to the BibTeX file located at `assets/bib/papers.bib`; then, the script `scripts/bib2json.py` should be run to generate a formatted JSON file for display.
- Ensure you have `pre-commit` and `c2patool` installed, in order to provide provenance information on media that is put in the blog.

## Updating Blowfish and Hugo

The Blowfish theme is a git submodule in `themes/blowfish`, pinned to a release tag. After cloning, run `git submodule update --init`.

To update:

```sh
git -C themes/blowfish fetch --tags
git -C themes/blowfish checkout v2.NNN.0          # the new release
grep -A3 hugoVersion themes/blowfish/config.toml  # supported Hugo versions
```

Then set `HUGO_VERSION` in `.github/workflows/hugo.yml` to a version in that range, run `hugo serve` to check the site, and commit `themes/blowfish` and the workflow together.
