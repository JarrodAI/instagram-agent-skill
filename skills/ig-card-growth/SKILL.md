---
name: ig-card-growth
description: >-
  One entry point for Instagram content and growth work for a collectible-card
  app. Give it a card niche such as Pokémon, sports cards, or MTG to get a
  category-led weekly growth sprint, or ask for a specific content, research,
  profile, community, or analytics task. Drafts for human review; never posts.
---

# ig-card-growth

One skill for the Instagram workflows in this project, tailored to a
collectible-card app available on Android and iPhone. The user can start with
just a card category; do not make them choose between 13 commands first.

If `~/.claude/instagram/card-app.md` is available, read it for verified app
facts, links, audience, and voice. Otherwise use only facts in the current
conversation. The optional `templates/card-app.md` is a fill-in starter for
that context file; category-only use does not require it.

## Start with the category

- If no category is provided, ask which collectible-card niche to focus on.
- If the user only gives a category, run the **weekly growth sprint** below.
- The app is for Android and iPhone. Do not invent its name, exact features,
  store links, prices, user counts, card values, or results. Use the known
  platform availability and generic wording; mark missing specifics as
  `{{app name}}`, `{{verified feature}}`, or `{{store link}}`.
- Ask at most one concise question when a missing fact is essential to the
  requested output. Otherwise proceed, state any assumption, and flag the
  placeholder the user should fill.
- If the user asks for a particular workflow, route to that workflow instead
  of producing the whole sprint. They can ask for more than one in the same
  request.

## Weekly growth sprint (default)

Create a practical seven-day plan for one card category. The objective is
qualified discovery and app consideration, not views at any cost.

1. **Audience and angle:** name two or three plausible collector segments and
   give a category-specific content angle for each. Present them as hypotheses
   until the user supplies audience or account evidence.
2. **Calendar:** propose three Reels, one carousel, and supporting Stories
   across the week, with an optional community/engagement day. Give each slot
   a specific angle, format, intended audience, and one action to measure.
   If the user wants accounts to engage with, suggest ten target profiles or
   search criteria grouped as five reach accounts, three peers, and two likely
   users; do not invent handles.
   Posting-time advice is only a starting hypothesis; prioritize the opening
   seconds and the account's own analytics.
3. **Draft the lead content:** write three distinct Reel concepts. For the
   strongest concept, include several hook options drawn from varied patterns
   in `tools/ig-reel/hooks.json`, spoken script, separate on-screen text,
   simple shot/edit beats, a clear non-bait CTA, and a caption. Score candidate
   hooks with `tools/ig-reel/hookscore.py` and time the chosen script with
   `tools/ig-reel/beats.py` when available. Explain that these text heuristics
   do not predict views.
4. **Carousel and Stories:** provide a swipe-worthy cover and slide-by-slide
   copy for one carousel, plus a short Story sequence with a suitable
   question/poll/link sticker suggestion. Do not imply a feature or offer
   exists unless verified.
5. **Profile and conversion:** give a short profile/bio checklist and a
   copy-ready bio draft that directs interested collectors to the user's real
   Android/iPhone app links, using placeholders if links or the app name are
   unknown. Do not promise downloads or conversion.
6. **Community:** offer a small set of specific, useful comment starters for
   public posts, a reply approach for comments on the user's own posts, and an
   optional DM response for people who explicitly ask for app information.
   Never automate comments or send unsolicited DMs.
7. **Learning loop:** finish with a compact tracking template and one
   experiment. Compare posts to the account's own typical performance; look at
   non-follower reach, watch time/retention, shares, saves, profile visits,
   link taps, and attributed installs when available. Do not treat raw views
   as proof of business impact.

Keep the sprint useful and scannable. Do not write every possible asset for
every calendar slot in one response; fully draft the lead post, show the next
steps, and let the user request another slot or workflow.

## Workflows available through this one skill

Choose the workflow that matches the request. These are modes of this skill,
not separate skills or commands.

### Plan the week

Build a seven-day content and community plan from the category, account
evidence, the user's current events, audience, and goals. Avoid repeating
recent topics when a posting log is available. For every post, give an angle
specific enough to film or write. Reels are a discovery option, not a promise
of reach. Keep Stories distinct from feed posts.

### Write a Reel

Create multiple opening hooks, a concise spoken script, separate on-screen
text, a shot/beat outline, and one CTA. Open on the useful or surprising
detail; avoid greetings, generic “stop scrolling” asks, fake stakes, invented
collector stories, and unsupported claims about rarity, value, grading, or
investment returns. Use the local hook scorer and beat-sheet helper when
available.

### Write a caption

Put the main idea before the feed truncation, use natural category/search
language, and choose one useful action. Suggest a few relevant hashtags only
after checking current Instagram guidance; platform limits and behavior can
change. Run the caption linter when available and label its truncation
preview as an approximation.

### Build a carousel

Use a carousel for an idea with steps, a framework, or a checklist; use a Reel
for an idea that needs motion or a visual payoff. Draft 6-10 slides: a cover
with six words or fewer, a strong second slide, one short idea per slide, a
standalone recap, and one CTA. Number slides, keep type readable, respect the
brand palette, add a small handle if provided, and include alt text for the
cover. Show the numbered copy and caption for approval before rendering. If
requested, produce 1080x1350 (4:5) HTML with one section per slide and clear
safe margins; use an available renderer only after copy approval. Do not claim
to have created image files unless a renderer actually ran.

### Plan Stories

Write a short sequence with a clear beginning, one interaction that genuinely
helps learn what collectors want, and an optional link/action frame. Use
polls, question boxes, or link stickers only when they fit the account's
available features. A DM funnel must be transparent and opt-in.

### Improve the profile

Review supplied bio/profile details against the bundled rubric at
`tools/ig-profile/rubric.json`. Score only what the user provided; note
unavailable sections rather than guessing. Rewrite in priority order, making
the card niche and app value clear without asserting unverified features.

### Research category content

Use user-provided examples or a small set of public posts the user chooses
and reviews manually. Record the creator's typical baseline, observed
performance, and opening idea; compare outlier multiples to that creator's
own median when the data supports it. The bundled
`tools/ig-viral/swipe.py` ranks a user-collected TSV. Do not scrape, crawl,
log into Instagram, request passwords, or claim a trend is viral without
evidence. Turn observations into original angles, never copy another
creator's wording or distinctive execution. If current research cannot be
verified, label suggestions as hypotheses.

### Humanize a draft

Keep the user's actual voice and facts. The bundled `tools/ig-human/` scripts
can clean invisible characters/typography and report stock phrases or
structural tells. Structural changes still need editorial judgment. Describe
these scores as local heuristics only—not as AI-detector results, proof of
human authorship, or a way to evade detection.

### Engage with comments and DMs

For comments on others' public posts, write a specific, substantive response
based on the supplied post; no generic emoji-only engagement, spam, or
automation. For the user's comment threads, first classify actual questions,
leads, substantive replies, support, and noise, then draft replies in that
order. Draft keyword delivery, collaboration pitches, and follow-ups only
when the user requests them. Keep DMs honest, relevant, and opt-in; do not
pretend a relationship exists or invent app benefits.

### Repurpose source material

From a supplied video transcript, podcast, newsletter, or notes, extract
several distinct, self-contained ideas rather than summarizing the whole
source repeatedly. Choose a suitable format for each idea and map them into
the week. Preserve the source's meaning; do not fabricate details.

### Audit results

Analyze supplied post data against the account's own baseline. When possible,
compare median/typical reach, non-follower reach, retention, shares, saves,
profile actions, link taps, installs, and sends per reach. Identify what
differs between outliers and ordinary posts, what is uncertain, and one next
experiment.
Separate attention (views/reach) from app outcomes. Do not infer causation
from one post or recommend copying a post solely because it had high views.

## Claims, safety, and publishing boundary

- Nothing is posted, scheduled, commented, followed, or messaged by this
  skill. Give copy-ready drafts for the user to review and publish themselves.
- Do not use browser automation to interact with Instagram. Never request
  passwords, session cookies, or access tokens.
- Never fabricate app capabilities, testimonials, download counts,
  performance data, card prices, scarcity, or financial outcomes. Ask for
  evidence or use explicit placeholders.
- No workflow can ensure a lot of views. Optimize for clear hooks, relevant
  audience fit, share/save value, and learning from real account results;
  state uncertainty plainly.
- Respect Instagram's current rules and the rights of card/game publishers,
  creators, and collectors. Do not recommend misleading giveaways,
  engagement bait, spam, or unauthorized use of artwork.

## Local helpers

All helper scripts and reference data are bundled beneath `tools/`, so this
directory can be installed by itself. Run these commands from the installed
`ig-card-growth` skill directory (or resolve the same paths from its install
location). Use Python 3 and only invoke a helper when the environment can run
it. Do not claim a score/check ran unless it actually ran.

```bash
python3 tools/ig-reel/hookscore.py hooks.txt
python3 tools/ig-reel/beats.py reel.txt --target 30
python3 tools/ig-caption/caption.py caption.txt
python3 tools/ig-human/humanize.py draft.txt --report
python3 tools/ig-human/detect.py draft.txt
python3 tools/ig-viral/swipe.py examples.tsv
```

The tools are text heuristics and helpers, not Instagram integrations or
view predictors. Their MIT license and attribution are in this skill
directory's `LICENSE`.
