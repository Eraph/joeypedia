# Joeypedia

Joeypedia is a curated slice of Wikipedia for young readers, published as
[ZIM](https://wiki.openzim.org/wiki/ZIM_file_format) files for offline reading with
[Kiwix](https://www.kiwix.org/). A scheduled pipeline rebuilds the collection from live
Wikipedia, so the published files stay current without anyone hand-maintaining them.

See [AUDIENCE.md](AUDIENCE.md) for who this is for and where the content line is drawn.

## How an edition is built

The collection decisions are made in one place and the output is reproducible from this
repository. The pipeline has four stages.

**1. Curation.** An article list is assembled and committed to this repository. It starts
from a human-vetted seed (the Wikipedia for Schools selection) and is extended with
curated categories. A denylist removes material judged unsuitable, and article-level
overrides fine-tune the edges. The committed list is the single source of truth: every
change is a reviewable diff, and the history of the list is a readable record of the
collection's evolution.

**2. Per-edition projection.** Each edition gets its own article list. The English list is
the curated core. The Simple English list is derived from the same core through Wikidata
sitelinks, which map each English article to its Simple counterpart where one exists.
Articles without a Simple counterpart are a policy question handled per edition, not a
global rule.

**3. Scrape.** Each article list is handed to [mwoffliner](https://github.com/openzim/mwoffliner),
the openZIM MediaWiki scraper. It fetches each article's live HTML, applies the edition's
media policy (the baseline build excludes images), and packs the result into a ZIM file.
One invocation serves one wiki; a two-edition build is two invocations from the same
lists.

**4. Release.** Finished ZIMs are published on a steady rhythm. The working position is a
monthly published release, with timer-driven rebuilds guarding against upstream drift:
articles change constantly, and a build must re-check live content against the curation
criteria even when the list itself has not moved. Changes to the committed lists can also
trigger builds ahead of the calendar.

## Running it yourself

Self-hosted deployments live under [`deploy/`](deploy/). The supported variant today is
a rootless Podman build driven by a user-level systemd timer; see
[`deploy/systemd-rootless-podman/`](deploy/systemd-rootless-podman/) for units and
install notes. The scraper contacts Wikimedia with an identifying User-Agent
(`ADMIN_EMAIL` in the deployment config); builds run politely and slowly by design.

## Status

The deployment tooling is in place. The curation lists are the current work, and the
first builds will come from the seeded selection before any category expansion.

## Licence

Code in this repository is MIT-licensed. Wikipedia article text and media carry their own
licences (largely CC BY-SA, with variation on Wikimedia Commons); redistributed ZIM files
inherit those obligations. The attribution requirements are being documented and will be
spelled out here as the first public build approaches.
