# Turn a Studio news scan into a reviewable draft

<!-- adc-guide-date=2026-12-26 -->

If you maintain a developer blog or release newsletter, use Studio to build a shortlist of recent releases, then check the evidence before drafting. This guide adapts Ace Data Cloud's entertainment-news walkthrough to developer-tool releases.

## Prerequisites

- Access to [Ace Data Cloud Studio](https://studio.acedata.cloud/chatgpt/conversations?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_news_drafts_readme_studio).
- A reviewer who can open the original sources. A connected WeChat Official Account is only needed for the optional save-to-drafts step.
- Python 3 for the offline exercise. No API key is needed for this exercise or the UI instructions.

## 1. Make a shortlist before drafting

In a Studio conversation, paste the prompt below. Replace the time bounds with ISO 8601 timestamps including an offset or `Z`.

```text
Find up to five developer-tool releases announced between <start> and <end>.
Return: tool/version | announcement time with offset | primary release notes URL |
what changed | why it matters to maintainers.
Distinguish release time from the date of secondary coverage. Mark missing
fields UNVERIFIED. Return fewer rows if necessary. Do not draft yet.
```

Open the release notes yourself. Confirm the version, release status (stable versus preview), timeline, and any compatibility claim. Choose a release with a clear consequence for your audience. Hold the item if you cannot find a primary source.

## 2. Draft from a list of verified claims

For each claim, record the primary URL, a short note explaining what it supports, and your review status. Paste the reviewed rows into the same Studio conversation and ask:

```text
Write a short release update for maintainers from the verified rows below.
Lead with what shipped, then explain who is affected and what to check before
upgrading. Link factual claims to their sources. Omit unverified claims from
publishable copy. Do not invent benchmarks, quotes, commands, or compatibility
guarantees. Return a headline, a summary, and Markdown.

<insert reviewed rows>
```

Compare the result with your evidence. Ask for targeted revisions in the same conversation and request a short list of changes so you know what to recheck. Confirm rights and attribution for any cover image; public visibility does not imply permission to reuse it.

### Offline exercise: hold a draft with an unresolved claim

This is a local editorial check, not a Studio response schema. The data is fictional and the script makes no network calls. Only a reviewer who checked the evidence should set `verified` to `True`.

```python
claims = [
    {"text": "Version 2.4 is available", "verified": True},
    {"text": "Existing plugins work unchanged", "verified": False},
]
blocked = [row["text"] for row in claims if row["verified"] is not True]
if blocked:
    for claim in blocked:
        print(f"HOLD: {claim}")
else:
    print("READY FOR EDITORIAL REVIEW (not approved for publication)")
```

Expected output: `HOLD: Existing plugins work unchanged`. Remove the claim or corroborate it. A clean list advances the draft to editorial review; it does not approve publication.

## 3. Save a draft and check the destination

If your WeChat Official Account is connected, ask Studio to **save to drafts only** and confirm the entry in the destination's draft box. Otherwise, retain the Markdown for your own CMS. The expected output is a reviewable draft, not a public article. Check the title, mobile layout, cover crop, rights, and cited links. Look for source corrections since the initial scan. Publish manually after approval, even if you later schedule the research step.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Results are stale or repeat syndicated copies | Tighten the date window, compare timestamp offsets, and deduplicate by the primary announcement URL. |
| A link is dead or does not support the claim | Find the original release notes or remove the claim. Do not guess a citation. |
| A revision introduces facts you did not approve | Compare it against the reviewed rows again and remove unsupported statements. |
| Studio reports a draft but it is not in WeChat | Check which account is connected and inspect its draft box before retrying. Keep the Markdown as a fallback. |

## Source

Adapted from Ace Data Cloud's [How I Used Studio to Track News and Draft an Article](https://platform.acedata.cloud/blog/track-global-news-with-ace-data-cloud-studio?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=studio_news_drafts_readme_source_blog).
