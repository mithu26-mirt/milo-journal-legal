# milo

The public website for **Milo Journal**, a mood journal for iPhone and Android.

The app's own source lives in a separate private repo. This one exists so the
app has a public landing page and — more importantly — a stable privacy policy
URL, which Google Play and the App Store both require.

| Page | URL |
|---|---|
| Landing | https://mithu26-mirt.github.io/milo/ |
| Privacy policy | https://mithu26-mirt.github.io/milo/privacy/ |

## Contents

| File | Purpose |
|---|---|
| `index.html` | Landing page |
| `privacy/index.html` | Privacy policy — **this URL is registered with Google Play** |
| `milo.png` | Hero image, also used as the favicon |
| `.nojekyll` | Serve the files as-is; no Jekyll build |

Both pages are self-contained: inline CSS, no dependencies, no build step.

## Keeping the policy in sync

The source of truth is `docs/privacy-policy.md` in the private app repo, and
`privacy/index.html` here is the published copy. **A change to one needs the
same change to the other**, plus a bumped "Last updated" date in both.

The policy is written to match what the app's code actually does. In particular
it discloses that the free-text "Other" journaling-intent answer is sent with
analytics — the only free text that leaves the device. If that behaviour is ever
removed from the app, remove the paragraph here too and update the Play Console
Data safety declaration.

## Don't move the privacy page

`/privacy/` is registered in Play Console. Changing that path means updating it
there as well, or the store listing ends up pointing at a dead link.
