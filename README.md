# MangaVerse Madara-family recipe registry

Public family registry for WordPress Madara sources, plus the GitHub Pages
"Add to MangaVerse" page. It currently publishes one real provider,
**`apollcomics`** (`apollcomics.es`, Spanish, v2 recipe, GET-only), which is the
**Madara family template**: the site knobs that change per Madara site, the
porting checklist and the grammar limits hit are documented in
[`FAMILY.md`](FAMILY.md).

The registry is signed with the family key in `keys/publisher.ed25519.pub`
(private key only as the `RECIPES_SIGNING_KEY` Actions secret; never committed
or logged). The deployed `index.json` is authoritative. The provider carries
`contentFlags.nsfw: true` and `contentFlags.suggestive: true`, so the app's
review/consent flow labels it as adult content; the Pages page also shows the
flags from the descriptor.

**Platform support:** **Web (official gateway) + Desktop.** Desktop fetches
directly from the user's own IP (no account required). On the invite-only web
app, `apollcomics` is eligible for the shared Cloudflare Worker gateway
(verified 200 for search and image hosts in the 2026-12-20 live egress spike).

## Publish

1. Fork or copy the template, rename it and use `main`. In `family.json` set
   `name`, stable unique registry, publisher and key IDs, and the exact public
   HTTPS Pages `baseUrl` including the trailing slash.
2. Add SDK v1/v2 JSON recipes under `recipes/`. Use unique provider IDs and
   simple filenames. Remove `signed/<id>.json` when dropping a provider.
   Increase the family-wide `revision` on each changed release, including
   reverts; clients reject rollback and conflicting digests at the same
   revision.
3. [Generate keys and set the Actions secret](keys/README.md). Commit the
   public key.
4. With Node 24, run `npm ci --ignore-scripts` and `node scripts/validate.mjs`.
   Pull requests validate without secrets. Enable **Settings → Pages → GitHub
   Actions**, protect main, then merge or run the workflow on main. It signs,
   verifies and uploads a Pages artifact. The deployed `index.json` is
   authoritative; CI rewrites the checked-in `signed/` and `index.json` in the
   working tree before staging `dist/`.
5. Check the deployed registry and publish its fingerprint independently. Share
   the Pages URL. Users can choose **Add to web app** or **Add to desktop app**,
   compare fingerprints and review permissions before confirming. To import the
   family in a registry-capable client, use the absolute Pages `index.json` URL.
   App versions without link support can import a `signed/<id>.json` URL manually.

## Wire format

`registry-import.ts` reads `name`, `registryUrl`, `publisherKeys`, and `entries`.
Each entry has `name`, `manifestUrl` and a v2 descriptor. `manifestUrl` equals
`artifactLocator` and serves the raw recipe. For individual installs,
`recipe-install.ts` accepts `{descriptor, recipe, publisherKeys}`. The app derives
the provider manifest itself. `installUrl` (bundle), `fingerprint` (full) and
`displayFingerprint` (grouped, also used for `fp`) are Pages conventions outside
the signed descriptor. The links assume client route support. A same-site
fingerprint alone cannot establish publisher identity.

`scripts/sdk.mjs` is a generated ESM snapshot from MangaVerse
`dc7357572328262d093471a0d0ca19e0c56fc36e` (esbuild 0.28.2, Node platform,
external `zod` and `tldts`). It includes the SDK recipe schema and canonical
SHA-256 digest, plus descriptor parsing, agreement, signing bytes and fingerprint
helpers from `registry-signatures.ts`. Verify the checked-in registry with
`node scripts/sign.mjs --verify`. CI runs `node scripts/sign.mjs` with the secret
before verifying. Verification checks the local public key, signatures, recipe
digests, bundles and index; device trust and revocation remain client decisions.

## Source policy

The 2026-12-20 policy guidance calls for declaring clearance needs where supported,
GET-only web access for approved sources, and user-assisted desktop clearance once
per domain. The checked-out `docs/overhaul/05-providers.md` excludes circumvention
and spoofing. The current strict schema has no generic clearance field. Document
requirements in the family README until supported; never distribute cookies,
credentials or bypass code. Signing does not grant web approval.
