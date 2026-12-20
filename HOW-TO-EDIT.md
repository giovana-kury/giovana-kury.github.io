# How to edit your website

Everything you'd want to change is in one file: **`content.yml`**.

## Change any text
1. On github.com, open `content.yml`.
2. Click the pencil icon (top right of the file).
3. Change the words inside the quotes `"like this"`. Don't change the spaces at the start of lines.
4. Click **Commit changes**. The site updates in about a minute.

If the page shows "The site content could not load", something is off in the file (usually a missing quote mark). Open the file's History, compare with the last version, and fix it.

Inside quotes, if you need a quote mark, write it as `\"`.

## Add a story
1. In `content.yml`, find `stories:`.
2. Copy one whole block, from `- title_en:` down to its `beats:` list.
3. Paste it where you want it in the list and change the details. The first story in the list is shown big at the top of the page; keep the rest newest first.
4. `original_language` is `"pt"` for Brazilian stories or `"en"` for English ones.
5. `beats` can be: `politics`, `rights`, `environment`, `indigenous`, `data`.

## Add or change a picture
1. On the repo's main page, click **Add file > Upload files** and upload a JPG (landscape, under 300 KB if possible).
2. In the story, set `image: "your-file-name.jpg"`.

## Change the video
In the `video:` section, change `youtube_id` (the part after `v=` in a YouTube link), `link`, the titles, and `image`.

## Update the CV
- The text in the "View CV" window is in the `cv:` section.
- The **Download PDF** button uses `cv.pdf`. To replace it, upload a new file called exactly `cv.pdf`.

## Change the colour
Change `colour: "#6e2232"` at the top to any colour code.

## Maranhão Independente archive

The `archive` folder holds 21 stories recovered from the Internet Archive after maranhaoindependente.com.br went offline. Each page links to its archived original. To remove a story, delete its file and its line in `archive/index.html`.
