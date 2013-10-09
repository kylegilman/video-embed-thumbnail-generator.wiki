FFMPEG and LIBAV (avconv) generate a lot of text that can be difficult to understand. Here are a few common messages and solutions:

* **`Unrecognized option 'b:a'` or `Unrecognized option 'b:v'`**

You have an older version of FFMPEG that doesn't support the newer b:a and b:v options. Try "Enable legacy FFMPEG '-b' and '-ba' bitrate flags."

* **`Error while opening encoder for output stream #0.0 - maybe incorrect parameters such as bit_rate, rate, width or height`**

This is most likely related to an older version of FFMPEG. Try "Enable legacy FFMPEG parameters."

* **`Unable to parse option value "baseline": undefined constant or missing (
Invalid value 'baseline' for option 'profile'`**

Again, old version of FFMPEG. Set the H.264 profile to "none."

* **`Unrecognized option 'movflags'`**

The movflags faststart option is very new. Change the `Method to fix encoded H.264 headers for streaming` setting to one of the other applications you might have on your server, or set it to "none."