# Blog posts (_posts)

Jekyll blog using the Minimal Mistakes theme (`remote_theme` in `_config.yml`).

## File name
- `_posts/YYYY-MM-DD-post-title.md` (lowercase, words joined with `-`)

## Format
- Follow [_templates/post.md](_templates/post.md): copy its front matter and use its syntax for callouts and code blocks.
- Front matter must have `title`, `date`, `categories`, `tags`.
- `_templates/` starts with `_`, so Jekyll does not publish it. Keep the template there, not in `assets/`.

## Callouts (notices)
Obsidian callouts (`> [!info]`) do NOT work here: they render as a plain quote with the literal `[!info]` text.
Use Minimal Mistakes notices instead:

- One paragraph: put the class on the line directly under the paragraph.
  ```md
  **Note:** text here
  {: .notice--info}
  ```
- Several paragraphs or lists: wrap in a div with `markdown="1"`.
  ```md
  <div class="notice--warning" markdown="1">
  **Title**

  Body text.
  </div>
  ```
- Classes: `notice` (gray), `notice--primary`, `notice--info`, `notice--warning`, `notice--success`, `notice--danger`.
