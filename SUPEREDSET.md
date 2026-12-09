# Superedset

Superedset is Alexander's personal Superset build. It follows upstream `main`,
with one GitLab integration commit and one distribution configuration commit.
The GitLab commit is shared with PR #7018.

## Updates

Use the `superedset-update` Codex skill to fetch upstream, rebase the fork,
resolve conflicts, and verify the GitLab integration. The sync workflow is
disabled; do not run `bun run superedset:update`, which rebuilds and force-pushes
main automatically. Run the `Release Superedset` workflow manually after the
updated branch is verified.

## Shared data

Superedset uses the same data as the official Superset app:

- `~/Library/Application Support/Superset`
- `~/.superset`

Quit Superset before opening Superedset, and quit Superedset before opening
Superset. They must not write to the shared profile simultaneously.

The apps share user data but use separate updater caches. Superedset must keep
`@superedsetdesktop-updater`; using Superset's cache can install a staged
official build into the fork app.

## Apple certificate

1. Join the Apple Developer Program.
2. In the Apple Developer Certificates portal, create a **Developer ID
   Application** certificate using a CSR from Keychain Access.
3. Install the downloaded certificate on the Mac that created the CSR.
4. In Keychain Access, export the certificate and its private key as a
   password-protected `.p12` file.
5. Create an app-specific password at `appleid.apple.com` for notarization.

Configure the fork's `production` GitHub environment. Each `gh secret set`
command prompts securely for its value:

```bash
base64 -i Superedset.p12 | gh secret set MAC_CERTIFICATE --env production --repo theblondealex/superset
gh secret set MAC_CERTIFICATE_PASSWORD --env production --repo theblondealex/superset
gh secret set APPLE_ID --env production --repo theblondealex/superset
gh secret set APPLE_ID_PASSWORD --env production --repo theblondealex/superset
gh secret set APPLE_TEAM_ID --env production --repo theblondealex/superset
printf %s https://api.superset.sh | gh secret set NEXT_PUBLIC_API_URL --env production --repo theblondealex/superset
printf %s https://app.superset.sh | gh secret set NEXT_PUBLIC_WEB_URL --env production --repo theblondealex/superset
printf %s https://relay.superset.sh | gh secret set RELAY_URL --env production --repo theblondealex/superset
printf %s https://realtime.superset.sh | gh secret set REALTIME_URL --env production --repo theblondealex/superset
gh variable set SUPEREDSET_RELEASES_ENABLED --body true --repo theblondealex/superset
```

After configuring the secrets, run the `Release Superedset` workflow once from
GitHub Actions. Future updates run whenever generated `main` changes.

## Another Mac

Install the latest architecture-appropriate DMG from the fork's rolling
`desktop-superedset` release. The installed app then checks that same release
for updates.

To develop on that Mac as well:

```bash
git clone https://github.com/theblondealex/superset.git
cd superset
git remote add upstream https://github.com/superset-sh/superset.git
git fetch upstream
bun install --frozen
```

Feature branches still start from `upstream/main`; use the generated `main`
only to run and release Superedset.
