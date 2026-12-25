He Knows Your Name: An Easter Story. Files for the page everycornerfaith.com/he-knows-your-name/

page.html   the page (served as /he-knows-your-name/index.html)
manifest.json  the list of files with their SHA-256, the sitemap address and three small text patches; the build reads it
a/          page pictures made by the print engine (book.py) with the fixed words and no name; p03_A..Z and p03_heart are the star letters; og.jpg is the share picture
f/          the book's own fonts (Fraunces, SIL Open Font License, see OFL.txt)

How it gets on the site: the Vercel build runs get_book.py, which downloads these files from ONE pinned commit of this
repo and checks every file's SHA-256. To change the page: edit here, commit, then put the new commit id and file list in
get_book.py (python3 /home/claude/bookpage/pack.py manifest, commit, push, then pack.py deploy) and deploy.
The name is drawn in the visitor's browser with the engine's own numbers. If book.py changes a size, colour or place,
change page.html to match and run /home/claude/bookpage/shot.py to compare with the engine.
