# Filter hooks for modifying the Video Embed & Thumbnail Generator WordPress plugin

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

### Default
array("libfdk_aac", "libfaac", "aac", "libvo_aacenc");