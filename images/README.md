# Images

Place images used by the static site in this folder. Reference image files with relative paths:

- From a page in the site root: `images/photo.jpg`
- From a page in `posts/`: `../images/photo.jpg`

Example for a journal post:

```html
<img src="../images/photo.jpg" alt="Describe what is shown in the image">
```

Use meaningful alternative text for informative images, or `alt=""` for decorative images. Keep filenames simple and match their capitalization in HTML links; GitHub Pages paths are case-sensitive.

Video assets can also be stored here, optionally grouped into subfolders such as `cave-grappler/`. Embed them with the native HTML `<video autoplay muted loop controls>` element and the reusable `.video-frame` styles documented in the root [README.md](../README.md). Use relative paths from each page, such as `../images/cave-grappler/example.mp4` from a post.
