#### FFMPEG and LIBAV (avconv) generate a lot of text that can be difficult to understand.

**Successful operations usually end with lines like `[libx264 @ 0x7f852283c800]kb/s:27.79` or `video:0kB audio:0kB global headers:0kB muxing overhead 308.383234%`**

If you're using qt-faststart to fix encoded H.264 headers for streaming, you'll see this:
```
patching stco atom...
writing ftyp atom...
writing moov atom...
copying rest of file...
```

If you're using MP4Box, you'll see something like this:
`ISO File Writing: |=================== | (98/100)`

***
**These are some common error messages:**

* **`Unrecognized option 'b:a'` or `Unrecognized option 'b:v'`**

    You have an older version of FFMPEG that doesn't support the newer b:a and b:v options. Try "Enable legacy FFMPEG '-b' and '-ba' bitrate flags."

* **`Error while opening encoder for output stream #0.0 - maybe incorrect parameters such as bit_rate, rate, width or height`**

    This is most likely related to an older version of FFMPEG. Try "Enable legacy FFMPEG parameters."

* **`Error while opening encoder for output stream #0.1 - maybe incorrect parameters such as bit_rate, rate, width or height`**

    Stream 0.1 is audio. Most likely your source audio has a very low sample rate. If you reduce the audio bitrate to a very low value it should solve this problem.

* **`Unable to parse option value "baseline": undefined constant or missing (
Invalid value 'baseline' for option 'profile'`**

    Again, old version of FFMPEG. Set the H.264 profile to "none."

* **`Unrecognized option 'movflags'`**

    The movflags faststart option is very new. Change the "Method to fix encoded H.264 headers for streaming" setting to one of the other applications you might have on your server, or set it to "none."

* **`ret 0, stream_spec v:0`**

    Enable the legacy FFMPEG rotation method.

* **`Unrecognized option 'filter_complex'`**

    Your FFMPEG version is too old to add watermarks. Clear the "Add watermark to encoded files" field.
