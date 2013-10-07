In my own use of this plugin I've found it useful to add the shortcode to my portfolio template so I don't have to enter it on each post. At the most basic level you could add this code to automatically embed any videos attached to the current post:

`<?php echo do_shortcode('[KGVID]'); ?>`

Or add attributes to override any of the plugin settings:

`<?php echo do_shortcode('[KGVID width="800"]'); ?>`