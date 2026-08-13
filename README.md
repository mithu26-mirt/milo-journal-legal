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
| `index.html` | Landing page and waitlist |
| `privacy/index.html` | Privacy policy — **this URL is registered with Google Play** |
| `assets/` | Hero Milo, the five App Store screenshots, paper texture, favicons, Open Graph card |
| `.nojekyll` | Serve the files as-is; no Jekyll build |

Both pages are self-contained: inline CSS, no dependencies, no build step. The
landing page's only network calls are Google Fonts and the waitlist POST.

## The image assets are generated, not hand-made

Everything in `assets/` is built from originals in the private app repo by
`scripts/build-site-assets.py` there, and copied over. Editing one here by hand
means the next run of that script silently reverts it. The originals are store
and print sized — 11 MB in total — so the script's whole job is resizing each
one to the largest size this page can actually display.

## The waitlist

Signups POST to a [Kit](https://kit.com) form endpoint — the same one Kit's own
HTML embed uses, which takes no API key. The form ID is the `KIT_FORM_ID`
constant in `index.html`'s script block. Every subscriber gets a `source` custom
field, taken from a `?src=` query parameter if the link carries one, so a signup
from a TikTok bio link is distinguishable from one that arrived any other way,
and from the referring hostname otherwise.

**Kit rather than Loops, and the reason is worth keeping:** Loops cannot send at
all until you verify a sending domain over DNS, and this project owns no domain
— `mithu26-mirt.github.io` belongs to GitHub. Kit's free tier sends from its own
infrastructure, so no domain is needed to start. Buying one later is still an
upgrade; it is just no longer a prerequisite for collecting a single address.

Kit's v4 API is deliberately not used here. It authenticates with a secret key,
and there is nowhere to hide one on a static page.

There is no server here. GitHub Pages is static, and nothing on this site stores
an email address itself.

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
