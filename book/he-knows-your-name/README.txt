He Knows Your Name: An Easter Story. Files for the page everycornerfaith.com/he-knows-your-name/

page.html   the page (served as /he-knows-your-name/index.html)
a/          page pictures made by the print engine (book.py) with the fixed words and no name; p03_A..Z and p03_heart are the star letters; og.jpg is the share picture
f/          the book's own fonts (Fraunces, SIL Open Font License, see OFL.txt)
site.zip    all of the above in one file, plus manifest.json (the sitemap address and three small text patches). The site build downloads ONLY this file.

How it gets on the site: the Vercel build runs get_book.py, which downloads site.zip from ONE pinned commit of this
repo, checks its SHA-256 and unpacks it. To change the page: edit page.html (or the pictures), then
  python3 /home/claude/bookpage/pack.py zip      (rebuilds site.zip)
  commit and push this folder
  python3 /home/claude/bookpage/pack.py deploy   (writes get_book.py with the new commit and hash)
and deploy get_book.py to Vercel (preview first).
Why one file: on Dec 25, 2026 a build that fetched the 40 files one by one was slowed by "503 Backend.max_conn reached".
The name is drawn in the visitor's browser with the engine's own numbers. If book.py changes a size, colour or place,
change page.html to match and run /home/claude/bookpage/shot.py to compare with the engine.
