In my own use of this plugin I've found it useful to add the shortcode to my portfolio template so I don't have to enter it on each post. At the most basic level you could add this code to automatically embed any videos attached to the current post:

`<?php echo do_shortcode('[KGVID]'); ?>`

Or add attributes to override any of the plugin settings:

`<?php echo do_shortcode('[KGVID width="800"]'); ?>`

If there's a chance you already have the video shortcode in one of your posts and you don't want to end up with duplicate videos, you can add a check for the shortcode in the post content.

```
if ( !has_shortcode( $content, 'kgvid' ) && !has_shortcode( $content, 'fmp' ) ) {
    echo do_shortcode('[KGVID]');
}
```