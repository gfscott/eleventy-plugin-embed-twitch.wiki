If you’re on this page, it might be because you saw this message:

![Screenshot reading “Error embedding Twitch video: Eleventy plugin eleventy-plugin-embed-twitch requires a `parent` option to be set.”](https://user-images.githubusercontent.com/547470/87831346-3aa4b380-c851-11ea-8013-85594e06ae35.png)

This error is the result of a new requirement by Twitch, introduced on [March 18, 2020](https://dev.twitch.tv/docs/change-log). Twitch now **requires** you to specify the domain of the site where you’re embedding the stream. I agree this is annoying! Unfortunately, it’s a design decision by Twitch that complicates everyone else’s life. Luckily, the fix is relatively easy.

## How to fix the error

1. Make sure you’re running eleventy-plugin-embed-twitch at version 1.1.0 or higher.
1. Edit your [Eleventy configuration file](https://www.11ty.dev/docs/config/), wherever you [installed](https://github.com/gfscott/eleventy-plugin-embed-twitch#installation) this plugin.
1. Add an options object to the `addPlugin` function, with the value `parent: 'example.com'` — substituting your own domain, of course.
  - The value of `parent` must be a string.
  - The string must match the domain where the embed will appear.
  - Use only the domain, without the protocol or "www" (Example: "https://www.example.com would become "example.com").
  - If the embed will appear on a subdomain, then you need to include the full subdomain as well as the main domain.

### If you’re using [eleventy-plugin-embed-twitch](https://www.npmjs.com/package/eleventy-plugin-embed-twitch) on its own:

#### Before:
```javascript
const embedTwitch = require("eleventy-plugin-embed-twitch");
eleventyConfig.addPlugin(embedTwitch);
```
#### After:
```javascript
const embedTwitch = require("eleventy-plugin-embed-twitch");
eleventyConfig.addPlugin(embedTwitch, {
  parent: "example.com"
});
```

### If you’re using the bundle [eleventy-plugin-embed-everything](https://www.npmjs.com/package/eleventy-plugin-embed-everything):

#### Before:
```javascript
const embedEverything = require("eleventy-plugin-embed-everything");
eleventyConfig.addPlugin(embedEverything);
```
#### After:
```javascript
const embedEverything = require("eleventy-plugin-embed-twitch");
eleventyConfig.addPlugin(embedEverything, {
  twitch: {
    options: {
      parent: "example.com"
    }
  }
});
```

## References
- [Twitch embed reference](https://dev.twitch.tv/docs/embed/video-and-clips/#non-interactive-inline-frames-for-live-streams-and-vods)
- [Twitch changelog](https://dev.twitch.tv/docs/change-log)