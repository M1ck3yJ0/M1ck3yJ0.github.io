# milcahjoseph.com

This repo is Milcah Joseph's portfolio site. GitHub Pages publishes the `main` branch to https://milcahjoseph.com (custom domain in `CNAME`) within minutes of any change. Pages are plain HTML, CSS and JavaScript, with D3 for charts. Pages runs its default Jekyll build: folders starting with a dot or underscore are not published, and any other Markdown file becomes a public page.

## How to make changes

- Work directly on `main`: pull the latest version before starting, and push once the task is done and any changed page passes the checks below.
- Commit as Milcah: before your first commit, run `git config user.name "Milcah M. Joseph"` and `git config user.email "98636311+M1ck3yJ0@users.noreply.github.com"`. End each commit message with a Co-Authored-By line naming the Claude model, such as `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Add no session link.
- Work on one task at a time and change only what it asks for. Ask Milcah before changing anything else, such as `index.html`, the portfolio cards or images.
- Make each commit one logical change: a fix, a feature, a reworded card. Commit generated files, such as the data file, shards or heaps, together with the change that produced them. Keep unrelated changes in separate commits.
- Give each commit a concise title, under 50 characters, and at most one line of description.
- Write rules in this file as plain instructions, without reasons. Never put Milcah's reasons in files or commit messages.
- After pushing, give Milcah a clear list in the chat of what changed. Keep it out of commit messages.
- Don't edit `CNAME` or delete files unless she asks.

## Where things live

- `index.html`: the home page, including the portfolio grid of project cards.
- `projects/<project>/`: one folder per project page.
- `assets/`: images and videos. Each card uses `<name>_thumb.webp` (lossless WebP, keeping any color profile) and a hover video, `<name>_hover.mp4` (H.264, no audio, fitting within 1036 x 640), linked through the video tag's `data-src`, not `src`. Link preview images are `<name>_meta_thumb.png`, 1200 x 630.

## Before committing a page

- Render it at phone (390 px) and desktop (1280 px) widths with `_tools/check_page.py` (usage at the top of the file) and look at the screenshot sheets it saves: charts drawn, text readable, nothing cut off or overflowing.
- Give it a title, a meta description and an `og:image` set to the full URL of an image file in `assets/`.
- Check that every link works.
- Use American spelling and no em or en dashes in page text.
