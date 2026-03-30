# Selflify Deploy Preview Action

Build a site, upload it to a Selflify preview server, and optionally write metadata for pull request comments.

## What it does

- checks out the repository
- installs dependencies
- runs the build command you provide
- uploads the output directory to the preview server
- optionally writes a preview metadata artifact when a PR number is present

## Usage

```yaml
- id: deploy_preview
  uses: Selflify/deploy-preview-action@v1
  with:
    node-version: "20"
    install-cmd: yarn install --immutable
    build-cmd: yarn build
    site: marketing
    path-name: ${{ needs.prepare.outputs.path_name }}
    output: dist
    preview-base-domain: ${{ secrets.PREVIEW_BASE_DOMAIN }}
    preview-root-dir: /var/www
    preview-server-host: ${{ secrets.PREVIEW_SERVER_HOST }}
    preview-ssh-private-key: ${{ secrets.PREVIEW_SSH_PRIVATE_KEY }}
    pr-number: ${{ needs.prepare.outputs.pr_number }}
```

## Marketplace-style repository layout

- `action.yml` defines the composite action contract.
- `README.md` documents inputs, outputs and example usage.
- `LICENSE` keeps the repo ready for public publishing and reuse.
- the moving major tag `v1` is what workflows should reference

## Publishing flow

1. push changes to the default branch
2. move or create the `v1` tag for the latest compatible release
3. create a GitHub Release if you want a visible release page
4. publish the repo in GitHub Marketplace from the repository settings/UI when needed
