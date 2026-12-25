---
name: post-review
description: Proofread a blog post in _posts — fix grammar, spelling and awkward phrasing only, keeping the author's content and direction. Use when the user types /post-review [file] or asks to review/proofread a post.
argument-hint: [post file, optional]
---

Proofread a post. Do it right away: do not ask questions first.

## Which file
- If `$ARGUMENTS` names a file, use it.
- Otherwise use the most recently modified file in `_posts/`.

## What to change
- Grammar, spelling, punctuation, capitalization.
- Awkward or unclear sentences: rephrase minimally so they read naturally, keeping the same meaning.
- Correct spelling of technical names (e.g. `Cloudtail` → `CloudTrail`, `Asure` → `Azure`).
- Clear factual slips in a term or name: fix only the word, and list it in the reply.
- Formatting that breaks the CLAUDE.md rules (e.g. text placed after `{: .notice--info}` falls outside the callout; Obsidian `> [!info]` callouts).
- Leftover template placeholder text (e.g. "one-line takeaway of this post") when the author wrote the real text nearby: replace it with theirs.

## What NOT to change
- Do not add new content: no new sentences, sections, examples, explanations or bullet points.
- Do not delete the author's content or change their opinions, structure, heading order or tone.
- Do not rewrite sentences that are already correct, just to sound better.
- Do not fill empty sections. Leave them empty.
- Do not touch the front matter except obvious typos in `title`.
- If a sentence is missing a word that only the author knows (e.g. "Represently, is using for ..."), do not guess: leave it and mention it in the reply.

## Reply
Edit the file in place, then reply briefly in Korean:
1. The file link.
2. A short list of notable fixes (group small typo fixes into one line, do not list every comma).
3. Things left for the author: unclear sentences, missing words, possible factual errors.

Do not commit.
