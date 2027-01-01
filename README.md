# Bjoern Oest Hansen GitHub Pages site

Personal professional website for Bjoern Oest Hansen, served at https://bjoernoest.dk via GitHub Pages.

- HTML and CSS with no external requests (system fonts only), built by GitHub Pages
- Schema.org Person structured data, including name spelling variants
- Light and dark mode

## Files

- `index.html`: Main website
- `style.css`: Styling
- `robots.txt`: Search engine crawling settings
- `publications/`: Publications, patent and talks
- `agentic-ai/`: Page on agentic AI in life science
- `knowledge-graphs/`: Page on knowledge graphs in plant breeding and life science R&D
- `_posts/`: Notes, one Markdown file each
- `_layouts/`: Page templates for the notes
- `sitemap.xml`, `feed.xml`, `llms.txt`: Sitemap, RSS feed and summary for AI tools; new notes are added automatically
- `assets/og-image.png`: 1200×630 social link preview image
- `assets/favicon.svg`, `assets/favicon.png`: Site icon
- `assets/projects/`: Images for the Projects section
- `CNAME`: Custom domain

## Add a note

1. **[Start a new note](https://github.com/bjoernoest/bjoernoest.github.io/new/main/_posts?filename=YYYY-MM-DD-short-title.md&value=---%0Atitle%3A%20One%20clear%20sentence%20that%20states%20your%20point%0Adescription%3A%20One%20or%20two%20sentences%20for%20Google%20and%20the%20notes%20list.%20Under%20160%20characters.%0Atopics%3A%20%5BAI%20agents%2C%20knowledge%20graphs%5D%0Alinkedin%3A%20%0A---%0APaste%20your%20LinkedIn%20post%20here.%20Leave%20an%20empty%20line%20between%20paragraphs.%0A%0A-%20A%20list%20item%0A-%20Another%20list%20item%0A%0AA%20link%20looks%20like%20this%3A%20%5Blink%20text%5D%28https%3A%2F%2Fexample.com%29%0A)**. This opens a ready-made template on GitHub, and works on a phone too.
2. Rename the file with today's date and a short title, for example `2027-01-05-graphrag-in-production.md`. The title part becomes the web address.
3. Fill in the title and description, and paste the text of your LinkedIn post.
4. Commit. The note is live at bjoernoest.dk/notes/ after a minute or two.

Good to know:

- `linkedin:` is optional. Add the post's address to show a "Discuss this on LinkedIn" link.
- Put the title or description in "double quotes" if it contains a colon.
- A note dated in the future stays hidden until the site is next built after that date.
- This repository is public, so don't put anything confidential in a draft here.

## Custom domain

The site is served from the custom domain `bjoernoest.dk` (configured via `CNAME`). The canonical URL,
Open Graph tags, Schema.org URL, `robots.txt` and `sitemap.xml` all point to this domain. If the domain
ever changes, update all of those in one pass.
