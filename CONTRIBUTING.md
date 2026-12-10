# CONTRIBUTING

Thank you for showing interest in improving this repository.

## What we accept

- Legitimate Tor (.onion) services run by a known organisation, with the
  onion address published by that organisation itself on its own website.
- News, privacy tools, email, search, archives, and other lawful,
  useful services.
- Corrections: dead links, changed addresses (with a source), wrong
  descriptions, and NSFW labels.

## What we do NOT accept

- **Do NOT submit illegal, scam, or harmful sites.**
- No marketplaces, no stolen-data leak sites, no ransomware sites,
  no hacking-for-hire, no drugs or weapons sites, no child sexual
  abuse material in any form.
- No sites that sell access to stolen personal data.
- No v2 onion links (16-character addresses — Tor no longer accepts them).
- No address you cannot show is published by the site's owner.

A pull request that adds any of the above will be closed without merging.

## Formatting

| Site | Description | NSFW |
|:---|:---|:---|
| Site Name (Link to the site) | Short and neutral description | Is it NSFW? (Yes/No) |

Example entry:

```markdown
| [BBC News](https://www.bbcnewsd73hkzno2ini43t4gblxvycyac5aw4gnv7t2rccijh7745uqd.onion/) | International news site, including World Service language editions | No |
```

For new entries, also add a source for the onion address where possible —
for example, the organisation's own announcement page — so a reviewer can
verify it without guessing.

## Pull Request Guidelines

* Do **NOT** submit illegal, scam, harmful sites.
* Avoid submitting v2 onion links.
* Make sure to label NSFW sites.
* Never submit a site that is listed already, unless the site address is
  officially changed — and include the source for the change.
* Avoid trailing forward slashes (`/`) in links, except where the
  organisation itself publishes the address with one.
* Follow alphabetical order within each section.
* Follow the [formatting rules](#formatting).
* Have a short and clear commit message.
* **Verify the address first** — see [How to verify](README.md#how-to-verify)
  in the README and [SAFETY.md](SAFETY.md). If you cannot verify it from
  the owner's own site, do not submit it.
