# Our Book Posters

A class booklet of student book-report posters. Open `index.html` in a browser, or publish the folder with GitHub Pages.

## Files

- `index.html`: the booklet (layout, page turns, contents, and poster text)
- `img/`: the posters. Each one has a full-size image (`name.jpg`) and a thumbnail (`name-t.jpg`) for the cover and contents page.

## Adding or changing a poster

1. Add `name.jpg` and `name-t.jpg` (about 420 px wide) to `img/`.
2. In `index.html`, add an entry to the `P` list near the bottom of the file, with `id` set to `name`, plus the title, author, genre, alt text, and the poster's text.

## GitHub Pages

In the repository, go to Settings → Pages, choose "Deploy from a branch", and select the branch and the folder that contains `index.html`.
