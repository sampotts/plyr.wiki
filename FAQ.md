## FAQ

If your question isn't listed here, and your problem doesn't happen without Plyr (see [#1](https://github.com/sampotts/plyr/wiki/FAQ#1-does-plyr-work-with--)) (when applicable), you may want to report an issue or ask us on Slack. Regardless of which, follow the instructions in our [contribution guidelines for reporting issues](https://github.com/sampotts/plyr/blob/master/CONTRIBUTING.md#reporting-issues). We need good information or it's not possible to help you.

### 1. Does Plyr work with ... ?
Plyr is primarily a HTML5 media players, and hence doesn't directly handle any media formats. It relies on your browser to do it. It's up to you to find out what formats you can use. Recommended resources for this is [Can I Use](https://www.caniuse.com/) and [MDN](https://developer.mozilla.org/en-US/docs/Web/) (in particular [HTML5 video](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video) and [Supported media formats](https://developer.mozilla.org/en-US/docs/Web/HTML/Supported_media_formats#Browser_compatibility)). If the media format is supposed to work in your browser but doesn't, it's likely that you configured your server incorrectly. Check the console for errors such as incorrect mime-type or CORS. Either way, it's not a Plyr issue.

For media streams, Plyr works with [dash.js](https://github.com/Dash-Industry-Forum/dash.js/wiki) (for MPEG-Dash streams), [hls.js](https://github.com/video-dev/hls.js/) (for HLS streams) and [Shaka Player](https://github.com/google/shaka-player) (for both formats). Read their documentation for more information and use our [templates](https://github.com/sampotts/plyr/#try-plyr-online) to try them out with Plyr.

Plyr also supports YouTube and Vimeo via built in plugins.

### 2. Can you support video provider ... ? (Twitch, Dailymotion etc)
Plyr supports YouTube and Vimeo besides HTML5 media. We won't add more providers to Plyr directly since that will slow down the core development as well as make Plyr bigger for people who don't need the extra providers. Instead we plan to add support for plugins.
 
### 3. How can I add custom functionality ... to Plyr?
When applicable, find out how to solve it without Plyr (using stack overflow or  search engines), then add Plyr. If you think it's something that should be supported by Plyr, you could create a feature request as a github issue if there isn't already one.

### 4. What's the status on ... ?
Unless someone has explicitly said in an issue that it's work in progress, most likely that means no one is working on it, and that it isn't a top priority for us.

### 5. Autoplay, scripted play and/or the preload attribute doesn't work in some browsers.
This is correct. It's a browser feature, and not something Plyr can solve for you (see [#1](https://github.com/sampotts/plyr/wiki/FAQ#1-does-plyr-work-with--)). Muting the audio usually works.
For more information see [Chrome autoplay policy changes](https://developers.google.com/web/updates/2017/09/autoplay-policy-changes) and Safari autoplay policies for [macOS](https://webkit.org/blog/7734/auto-play-policy-changes-for-macos/), [iOS](https://webkit.org/blog/6784/new-video-policies-for-ios/)