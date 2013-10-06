### FFMPEG and LIBAV (avconv) generate a lot of text that can be difficult to understand. Here are a few common messages and solutions:

**`Unrecognized option 'b:a'` or `Unrecognized option 'b:v'`**

You have an older version of FFMPEG that doesn't support the newer b:a and b:v options. Enable legacy FFMPEG '-b' and '-ba' bitrate flags in the plugin settings.