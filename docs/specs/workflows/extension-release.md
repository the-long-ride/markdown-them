# VS Code Extension Release

**Spec ID:** `workflow.extension-release`

A GitHub `v*` tag builds one Markdown Them VSIX when the release change detector selects the extension variant. Both registry jobs publish that same artifact independently using short-lived GitHub Actions OIDC credentials. No registry PAT is read by the workflow. GitHub Release assets, npm, GitHub Packages, and desktop and web release jobs keep their existing behavior.

## One-time setup before the first OIDC release

1. In [GitHub repository environments](https://github.com/the-long-ride/markdown-them/settings/environments), create `vscode-marketplace` and `open-vsx`. For each, use **Selected branches and tags**, add a **tag** rule for `v*`, and leave branches unlisted. Use required reviewers if your release process calls for approval.
2. Add a [VS Code Marketplace Trusted Publishing policy](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#publish-with-github-actions-and-trusted-publishing) under the `the-long-ride` publisher. In [Open VSX Trusted Publishers](https://open-vsx.org/user-settings/trusted-publishers), register the existing `the-long-ride/markdown-them` extension as the verified namespace owner.

| Policy field      | VS Code Marketplace  | Open VSX        |
| ----------------- | -------------------- | --------------- |
| GitHub owner      | `the-long-ride`      | `the-long-ride` |
| GitHub repository | `markdown-them`      | `markdown-them` |
| Workflow filename | `release.yml`         | `release.yml`   |
| Environment       | `vscode-marketplace` | `open-vsx`      |

For Open VSX, see the [Eclipse setup requirements](https://blogs.eclipse.org/post/tamas-cservenak/trusted-publishing-open-vsx). If a policy already exists, check these fields rather than creating another.

## Verify the next intended release

- After pushing the intended release tag, check both registry jobs and verify the exact version on [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=the-long-ride.markdown-them) and [Open VSX](https://open-vsx.org/extension/the-long-ride/markdown-them). A successful GitHub Release does not prove either registry published.
- The CLIs can skip an already-published version on retry. If OIDC fails, check the exact policy fields and tag rules, then rerun the failed job on the intended release after correcting the setup. Verify both registry listings before retiring the old `VSCE_PAT` and `OVSX_PAT` secrets, if no other workflow uses them.
