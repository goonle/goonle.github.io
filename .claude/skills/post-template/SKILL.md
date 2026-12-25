---
name: post-template
description: Create a new blog post skeleton in _posts for today's date. Use when the user types /post-template <title> or asks for a new post template.
argument-hint: <post title>
---

Create a new post skeleton for the title `$ARGUMENTS`. Do it right away: do not ask questions, do not explain first.

1. Title: use `$ARGUMENTS` as given. If it is empty, use `New Post`.
2. Date: run `date +%Y-%m-%d` for the file name and `date +%Y-%m-%dT00:00:00%:z` for front matter. Keep the time at 00:00 so Jekyll does not treat the post as future-dated and hide it.
3. File name: `_posts/<date>-<slug>.md`. The slug is the title in lowercase, spaces and punctuation replaced with `-`, repeated `-` collapsed (e.g. `System Design-1` → `system-design-1`).
4. If that file already exists, stop and tell the user. Do not overwrite it.
5. Tags: make one or two lowercase tags from the title (e.g. `system-design`). Category is always `blog`.
6. Write the file with exactly this structure, filling in title, date, and tags:

```md
---
title: "<title>"
date: <date with time and offset>
categories:
  - blog
tags:
  - <tag>
---

Intro: what this post covers and why.

**Summary:** one-line takeaway of this post
{: .notice--info}

## Background

## Main topic

### Point 1

### Point 2

## Trade-offs

<div class="notice--warning" markdown="1">
**Watch out**

Common pitfall or limitation.
</div>

## Wrap-up

## References
<!-- add links here -->
```

7. Reply with one line: the path of the created file as a markdown link. Nothing else.

Follow the callout rules in CLAUDE.md: never use Obsidian `> [!info]` callouts. Do not commit.
