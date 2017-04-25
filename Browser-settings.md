### Overview
This section covers about:config setting that enhance privacy. Many of these settings can be set via the browser options page/window or in the settings of privacy addons, such as uBlock and Random Agent Spoofer, others can not be accessed from anywhere else. Please note that some of these settings disable certain functions of the browser that may be useful, but are usually not required for general purpose browsing. Be mindful of what you disable. Below are the settings for Waterfox, but most of them are also relevant for Pale Moon, if a setting is not present in Pale Moon, it usually means that the feature is not implemented there and there is no need to create a new setting for it.

### Beacon
An HTML5 technique used primarily for tracking. Set `beacon.enabled` to `false`.

### Disk Cache
Disk cache is not needed in our age of fast internet speeds and large amounts of RAM. It can also be used to track you. Set `browser.cache.disk.enable` to `false`.

### Enhanced New Tab
Enhanced new tab page is used to deliver targeted advertising based on the browsing history to users. Set `browser.newtabpage.enhanced` to `false`.  
The new tab page also captures thumbnails of the pages you visit to store in the profile, therefore it is also recommended to get rid of the new tab page altogether by setting. `browser.newtabpage.enabled` to `false` and `browser.pagethumbnails.capturing_disabled` to `true`.

### WebGL
According to some sources, WebGL can be used to fingerprint your browser by generating a report hash. This technique can be tested [here](https://browserleaks.com/webgl). To disable WebGL set `webgl.disabled` to `true`.