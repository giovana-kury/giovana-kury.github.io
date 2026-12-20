# How to edit your website

Everything you'd want to change is in one file: **`_data/content.yml`**.

## Change any text
1. On github.com, open `_data/content.yml`.
2. Click the pencil icon (top right of the file).
3. Change the words inside the quotes `"like this"`. Don't change the spaces at the start of lines.
4. Click **Commit changes**. The site updates in about a minute.

If something is wrong (a missing quote, for example), the site keeps showing the last good version and GitHub emails you. Undo your change and try again.

Inside quotes, if you need a quote mark, write it as `\"`.

## Add a story
1. In `_data/content.yml`, find `stories:`.
2. Copy one whole block, from `- title_en:` down to its `beats:` list.
3. Paste it at the top of the list (newest first) and change the details.
4. `original_language` is `"pt"` for Brazilian stories or `"en"` for English ones.
5. `beats` can be: `politics`, `rights`, `environment`, `indigenous`, `data`.

## Add or change a picture
1. Open the `img` folder, click **Add file > Upload files**, and upload a JPG (landscape, under 300 KB if possible).
2. In the story, set `image: "img/your-file-name.jpg"`.

## Change the video
In the `video:` section, change `youtube_id` (the part after `v=` in a YouTube link), `link`, the titles, and `image`.

## Update the CV
- The text in the "View CV" window is in the `cv:` section.
- The **Download PDF** button uses `cv.pdf`. To replace it, upload a new file called exactly `cv.pdf`.

## Change the colour
Change `colour: "#6e2232"` at the top to any colour code.
