---
title: "How the weekly reading list gets published"
date: 2026-12-26T10:45:00+01:00
draft: false
slug: how-the-weekly-reading-list-gets-published
aliases:
  - /posts/how-the-weekly-reading-list-gets-published/
categories:
  - meta
  - workflow
tags:
  - ai
  - agents
  - automation
  - raindrop.io
  - github
  - hugo
---

In November 2025 I wrote down [how I put the weekly reading list together](/my-current-workflow-for-weekly-reading-posts/): export the bookmarks as a text file on Sunday, feed them to Gemini, edit the result and commit it through the GitHub web editor. The export step is gone. Since September 2026 an agent builds the post on Saturday morning, and the only steps left for me are the ones that need a person: deciding what to save during the week, and reading the preview before merging. This is how the current process works.

## Raindrop is the inbox and the source of truth

The [Raindrop.io](https://raindrop.io) collection `00-Current` is the default destination for the browser extension and the mobile app, so saving a link takes one click and I never think about the post while doing it.

The post lists **only** what is in those bookmarks. The agent never adds a link on its own, however big the story is. If the week feels thin and I missed something worth sharing, I have to bookmark it myself, because the alternative is a model deciding what belongs in my reading list.

After the post is merged, the bookmarked links move from `00-Current` to `99-old` and stay there as an archive of what I read that week. An unmerged PR leaves its links in `00-Current`.

## Two cron jobs and a state file

Two scheduled jobs do the work. They run in [Hermes Agent](https://github.com/NousResearch/hermes-agent) on my own Linux machine, on a DeepSeek model with a Gemini fallback. The job steps live in a written skill the agent loads at the start of every run, and the editorial and formatting rules live in `content/reading-list/AGENTS.md` in the repository, next to the posts they govern.

- **Saturday, 07:30.** Fetch the bookmarks, write the post, push a branch and open a pull request, wait for the preview build, run a self-review pass, and hand me the result together with the social copies.
- **Merge watcher, every three hours while a PR is open.** It reminds me to merge the PR, and once I do, it moves the links to `99-old`, verifies that none are left in `00-Current` by re-reading both collections, checks that the post is live on the public site, and then stops.

The watcher is paused by default and the Saturday job resumes it right after opening the PR. It sleeps through the rest of the week and pauses itself again after a merge, so there are no idle runs and no API calls for a job with nothing to watch.

The only shared state is a small JSON file with the PR number, the bookmark ids that went into the post, the slug and a `pending` or `done` status. That file is the handshake between the jobs: a retry skips any bookmark id it already records, so a failed run cannot post the same link twice.

## Reading the pages instead of guessing

The summaries follow one rule: read the page.

For every link the agent fetches the URL with a browser user agent and takes the real title from `og:title` or `<title>`, and the subject from `og:description` and the first paragraphs. When a page is hard to fetch there are fallbacks: the GitHub API and the raw README for repositories, Reddit's `.json` endpoint for threads, and the excerpt Raindrop saved when I bookmarked the link, which is usable text even when the article is behind a paywall. What is never allowed is inferring the topic from the URL slug, the domain or the title wording.

That rule exists because of one specific failure. An article about the maintainers behind the time zone database, xz, sudo and core-js was described as being about NTP servers, a topic that appears nowhere on the page. The title read like a dataviz piece, the guess was plausible, and the whole bullet was wrong. It took one review round to catch and it was enough to codify the rule.

A second, mechanical pass catches the rest: a checker script downloads every linked page again and prints the bullets whose wording it cannot find in the source, worst first. It is advisory only, because a correct paraphrase gets flagged as often as an invented fact does, so the flagged bullets get read one by one rather than trusted to a score. An invented topic is easy to spot on that list: most of the description is missing from the page.

## The writing rules

The format is deliberately boring, since the interesting part is the links:

- A one or two sentence introduction with the week's themes, no exaggerated wording.
- H2 headers per theme, adjusted to what the week actually holds.
- One bullet per link: `* [**Title**](url) - description`, and related links grouped on a single bullet with a `/` between them.
- No blank lines between bullets. This one is a rendering rule: a blank line makes Hugo wrap each item in its own paragraph, and the theme then prints the `*` marker on a line of its own above the link. The post is checked from the repository root with `grep -lPzr '(?m)^[*-] [^\n]*\n\n+[*-] ' content/reading-list/2026`, which has to print nothing.
- No featured image. The post is one text file, and the diff is the whole change.
- Front matter with the slug, an alias under `/posts/`, the `Reading` category and tags for the week. The date is 07:00 of the run day: the site builds without future posts, so anything later than the build time would hide the post.

## Preview, review, merge

The job pushes a branch named `reading-list/YYYY-MM-DD` and opens a pull request. GitHub Actions builds the site for the PR with the base URL set to `https://www.underkube.com/pr-preview/pr-<N>/` and deploys it to the `gh-pages` branch, so the PR has the rendered post to look at before anything goes live.

Before I see it, the job runs its own verification. The mechanical part confirms that the preview returns 200, that the title and intro are rendered, that every external link in the markdown appears in the built HTML and that the bullet spacing check returns nothing. Then the checker script above runs, and finally the whole post gets one editorial read for tone, grouping and front matter. Failures are fixed on the same branch and force-pushed, and the checks run again on the rebuild.

Then I read the preview on my phone, ask for changes if needed, and merge. One detail worth remembering if you run a preview setup like this: the workflow used to cancel the production deploy when a PR closed, because the PR event and the push to main shared a concurrency group. Including the event name in the group fixed it, and the watcher still confirms the published URL on underkube.com afterwards.

## Three social copies, three different texts

The post is not the only output: each run also produces three ready-to-paste posts, and they are not the same text:

- **X and Bluesky**, under 280 and 300 characters: one sentence with the highlights and the post URL.
- **Mastodon**, under 500 characters: the same idea expanded into bullet highlights with hashtags.
- **LinkedIn**: two or three sentences, then five to seven bullet highlights, then the URL.

They arrive as three separate chat messages because I paste them from my phone and a single message would be useless for that. The rules for the highlights are the rules I would apply by hand: nothing archived or abandoned, no filler, the "N links" figure matched to the real count of the post, and the week's biggest story in all three copies even when it is the least technical item of the week. The URL is always the canonical one, `https://www.underkube.com/<slug>/`: the `/posts/<slug>/` path is a client-side redirect marked `noindex` with no Open Graph metadata, so the card renders empty on social platforms.

## What stays human

The agent does not merge, does not publish and does not post anywhere. It opens a PR, it waits, and it reports what it checked. Everything editorial still comes from me: what I bookmark is the entire input, the preview is the gate, and the merge is a decision I make by hand.

Nothing in this setup is clever. It is a checklist, a preview build and two jobs that stop when they have nothing to do. What it buys me is that the reading list stays a habit instead of a Saturday morning chore: I read during the week, and the post is already sorted, described and rendered when I sit down with a coffee. The part that decides whether the post is worth reading is still the part I do by hand, choosing what to link in the first place.

If you want to read the rules instead of my description of them, they are in the repo:

- [The reading list archive](https://www.underkube.com/reading-list/): every weekly post for the last year.
- [content/reading-list/AGENTS.md](https://github.com/e-minguez/underkube/blob/main/content/reading-list/AGENTS.md): the spec the agent follows, writing rules included.
- [The site repository](https://github.com/e-minguez/underkube): the Hugo sources and the GitHub Actions workflow that builds the preview.
- [My November 2025 post](/my-current-workflow-for-weekly-reading-posts/): the manual version of this same process, for comparison.
