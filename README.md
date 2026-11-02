# PUG Night

A website and planning files for PUG Night (Prusa User Group) at HeatSync Labs, held the first Thursday of every month.

| File | What it is |
|------|------------|
| `index.html` | The website. It's a single file with no build step. |
| `calendar-listing.md` | Calendar text: the generic version plus the Nov and Dec themed blocks |
| `2026-11-thanksgiving-announcement.md` | November announcement: a long email version and a short Slack/social version |
| `signup-form.md` | The Design → Slice → Print signup form (mirrors the live Google Form) |

## Updating the site

- **Next date:** this updates automatically. The page works out the next first Thursday on its own.
- **Signup form:** set `SIGNUP_FORM` near the bottom of `index.html`. Every signup button uses it.
- **Themed class:** add an entry to the `MAKES` list right below it. It shows up until that night, then hides itself. With no entry, the class section stays generic.
- **TODO placeholder:** `[TIME]` (on the site and in the announcement)

## Hosting (GitHub Pages)

1. Create the repo and push.
2. Go to Settings → Pages → Deploy from branch `main` / root.
3. The site goes live at `https://tooshel.github.io/pugnight/` for free.

## Domain options (undecided)

You don't need a new domain:

- **No custom domain:** leave it at `tooshel.github.io/pugnight`. Free, with nothing to set up.
- **`pugnight.tooshel.com`:** this is free. In Cloudflare, add `CNAME pugnight → tooshel.github.io` (DNS only, gray cloud, until GitHub issues the cert). Then set the custom domain in the repo's Pages settings, which creates the `CNAME` file.
- **`pugnight.withgoogle.app`:** you own this domain, so it would work technically. But "withgoogle" in a URL for a community group reads as if Google is involved, so it's probably best avoided.
- **`pugnight.com`:** if you ever want one, most `.com` domains cost about $10–15 a **year**, not per month.
