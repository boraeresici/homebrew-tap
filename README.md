# boraeresici/homebrew-tap

Homebrew formulas for [security-audit-kit](https://github.com/boraeresici/security-audit-kit):
local, pinned security scanning for any git repo, from git hooks.

```bash
brew install boraeresici/tap/security-audit-kit
cd your-repo
security-audit-kit init      # vendor the release into tools/security-audit-kit, pinned, and wire the hooks
security-audit-kit check     # is this repo's pinned kit behind?
security-audit-kit scan all  # the repo's own pinned scan
```

The formula installs a launcher and `uv`. The scanners stay pinned by the kit itself
(digest-pinned images, versioned `uvx`), so the installed version never changes what a repo's hooks
and CI run. The secret, container and sbom scans need Docker.

`Formula/security-audit-kit.rb` is generated for each release by
[`scripts/brew_formula.py`](https://github.com/boraeresici/security-audit-kit/blob/main/scripts/brew_formula.py)
(the release tarball's sha256 and the tag's commit); do not edit it by hand. The first formula lands
with release 1.26.0. See the kit's [install docs](https://github.com/boraeresici/security-audit-kit/blob/main/docs/install.md#homebrew-macos-linux).
