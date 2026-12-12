# Publishing the Flatpak repository

## Updating T3 Code

The **Check for T3 Code releases** workflow checks daily and opens a draft PR
when upstream publishes a new stable release. The external data checker updates
the release tag and matching commit in `flatpak/modules/t3code.yml` and adds the
release to `flatpak/com.t3tools.t3code.metainfo.xml`. Refresh the numbered
patches in `patches/` before merging.

For packaging fixes users will notice without a new upstream release, add an
AppStream release that appends a hyphen and package revision to the upstream
version, such as `0.0.42-2`, with a note describing the fix. Increment that
revision for each such release. Changes users won't notice, such as CI or build
tweaks, don't need a release entry.

Each release gets its own branch, such as `automation/update-t3code-v0.0.43`.
The updater leaves an existing PR for that version alone, so newer releases
can open separate PRs without overwriting patch fixes under review.

Squash-merging a PR with several commits uses its title as the commit
message, so PR titles use the `type(scope): description` format, such as
`chore(flatpak): update T3 Code to v0.1.7`.

**Validate Flatpak update** runs when packaging PRs are opened, updated, or
reopened. It can also be started from the Actions tab. The updater opens PRs
as the `tbot516` GitHub App, so validation starts on its own. Install the app
on this repository and store its client ID as the Actions variable
`BOT_CLIENT_ID` and its private key as the Actions secret `BOT_PRIVATE_KEY`.
New commits cancel older validation runs for the same PR. Website-only changes
skip package validation and do not change the build cache key.
The workflow applies the patches, builds the Flatpak, runs desktop tests and
the editor launcher test, and typechecks, lints and format-checks the desktop,
the server and the files the patches change. The WSL test file is excluded
because some of its tests inspect host processes that the Flatpak build sandbox
cannot see. It then installs the build in the CI container and runs the
packaged app checks described in
[Building](building.md#testing-the-packaged-app). Failed checks upload their
screenshots and logs as a workflow artifact.

## Publishing

The **Publish Flatpak repository** workflow builds and signs the stable x86_64
package, then deploys it to `https://t3code.thomasberrios.com` with GitHub
Pages. It runs the package's tests and typechecks before publishing. It starts
when packaging or website changes reach `main`, such as a merged update PR,
and can also be started from the Actions tab.

Keep **Settings → Pages → Source** set to **GitHub Actions**. The workflow
uploads the website and Flatpak repository together as a Pages artifact.
The repository contains binary files too large to store in a Git branch.

The workflow restores and verifies the published repository before exporting
a new build. If restoration fails, publishing stops. It keeps the current
release and two parent commits, allowing users to list older builds with
`flatpak remote-info --log` and install one with
`flatpak update --commit`. Debug symbols and older unreachable objects are not
published.

All builds generate AppStream metadata, so local builds and PR validation
check the same software store metadata as publishing.

The repository and ref files are maintained as standalone templates in
`flatpak/pages/` and receive the current signing key during the workflow.

## Signing key

Create a dedicated GPG signing key without a passphrase. The workflow is
unattended, and this key should only be used for the Flatpak repository. Keep
an encrypted backup in Bitwarden.

```sh
gpg --batch --passphrase '' --quick-generate-key \
  'T3 Code Flatpak Repository <noreply@t3code.invalid>' ed25519 sign 0

gpg --list-secret-keys --keyid-format=long noreply@t3code.invalid
gpg --armor --export-secret-keys <KEY_ID> > t3code-flatpak-signing-key.asc
```

Save `t3code-flatpak-signing-key.asc` in Bitwarden, then add its complete
contents to the GitHub repository secret:

```sh
gh secret set FLATPAK_GPG_PRIVATE_KEY < t3code-flatpak-signing-key.asc
```

Delete the exported file from disk after both copies are stored.

For the first publication with `com.t3tools.t3code`, select **first-publish**
when starting the workflow. This replaces the published repository and removes
the old `io.github.TB516.T3Code` ref from GitHub Pages. Existing installations
of that ID will no longer receive updates. Leave **first-publish** off for
subsequent releases to preserve the new repository's history.
