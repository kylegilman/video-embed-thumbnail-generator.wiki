# Filter hooks for modifying the Video Embed & Thumbnail Generator WordPress plugin

## apply_filters('kgvid_video_formats', $video_formats, $return_replace, $return_customs, $return_dontembeds);

### Used for
Adding, removing, or modifying video formats that the plugin encodes.

### Parameters
**$video_formats** an array of video formats with structure
```
"unique_format_identifier" => array(
	"name" => 'Display name in settings',
	"label" => 'Label if embedded in a source-selectable video player',
	"width" => maximum width (integer),
	"height" => maximum height (integer),
	"type" => 'video format' (h264, ogv, webm, vp9),
	"extension" => "file extension",
	"mime" => "mime type",
	"suffix" => "text appended to filename including extension",
	"vcodec" => "video codec used by ffmpeg to encode this format",
	"default_encode" => "on" or false, does this format get encoded by default when the plugin is initialized,
	"dont_embed" => "on" or false, should this format be skipped when generating a video player
)
```

Example:
```
"720" => array(
	"name" => "720p H.264",
	"label" => '720p',
	"width" => 1280,
	"height" => 720,
	"type" => "h264",
	"extension" => "mp4",
	"mime" => "video/mp4",
	"suffix" => "-720.mp4",
	"vcodec" => "libx264",
	"default_encode" => "on",
	"dont_embed" => false
)
```

**$return_replace** boolean, whether the 'replace original video with another format' format is returned

**$return_custom** boolean, whether custom formats are returned

**$return_dontembeds** boolean, whether formats that aren't used in video players are returned

## apply_filters('kgvid_aac_encoders', array $aac_array);

### Used for
Setting the order of preference for FFMPEG/LIBAV aac encoding libraries.

### Parameters
**$aac_array** an array of aac_encoders

### Default
`array("libfdk_aac", "libfaac", "aac", "libvo_aacenc");`

## apply_filters('kgvid_encodevideo_info', array $encodevideo_info, string $movieurl, int $postID);

### Used for
Determining path, url, and existence of the various formats that can be generated from a given video file.

### Parameters
**$encodevideo_info** array keys:

* **moviefilebasename** _string_ base name of video file. awesomevideo.mp4 would be `awesomevideo`
* **encodepath** _string_ path to the folder on the server where new videos should be encoded
* **sameserver** _boolean_ true if the video file is on the same server as the plugin
* **[resolution]** _string_ iterates through the resolutions defined by `kgvid_video_formats`
    + **exists** _boolean_ true if the video format already exists
    + **writable** _boolean_ true if the filepath is writable
    + **url** _string_ url of the video format
    + **filepath** _string_ path to the video format

**$movieurl** url of the original video file

**$postID** WordPress post ID of the video file if it is in the database