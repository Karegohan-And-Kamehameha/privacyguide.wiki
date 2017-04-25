### Overview
This section covers about:config setting that enhance privacy. Many of these settings can be set via the browser options page/window or in the settings of privacy addons, such as uBlock Origin and Random Agent Spoofer, others can not be accessed from anywhere else. Please note that some of these settings disable certain functions of the browser that may be useful, but are usually not required for general purpose browsing, however, unlike many other guides out there, these settings are a compromise between privacy and sanity, therefore settings that don't harm privacy too much and hinder usability a lot are left unchanged. Nevertheless, you are encouraged to be mindful of what you disable. Below are the settings for Waterfox, but most of them are also relevant for Pale Moon, if a setting is not present in Pale Moon, it usually means that the feature is not implemented there and there is no need to create a new setting for it.

### Beacon
An HTML5 technique used primarily for tracking. Set `beacon.enabled` to `false`.

### Disk Cache
Disk cache is not needed in our age of fast internet speeds and large amounts of RAM. It can also be used to track you. Set `browser.cache.disk.enable` to `false`.

### Enhanced New Tab
Enhanced new tab page is used to deliver targeted advertising based on the browsing history to users. Set `browser.newtabpage.enhanced` to `false`.  
The new tab page also captures thumbnails of the pages you visit to store in the profile, therefore it is also recommended to get rid of the new tab page altogether by setting. `browser.newtabpage.enabled` to `false` and `browser.pagethumbnails.capturing_disabled` to `true`.

### Safebrowsing
Safebrowsing uses Google services to verify that links don't lead to malware and phishing sites. If you have the relevant lists active in uBlock Origin or uMatrix, or a modified hosts file, this functionality is already covered by those and sending your links to Google for verification is not a good idea. Set all of the following preferences to `false`:  
`browser.safebrowsing.blockedURIs.enabled`  
`browser.safebrowsing.downloads.enabled`  
`browser.safebrowsing.downloads.remote.block_dangerous`  
`browser.safebrowsing.downloads.remote.block_dangerous_host`  
`browser.safebrowsing.downloads.remote.block_potentially_unwanted`  
`browser.safebrowsing.downloads.remote.block_uncommon`  
`browser.safebrowsing.downloads.remote.enabled`  
`browser.safebrowsing.malware.enabled`  
`browser.safebrowsing.phishing.enabled`

### Geolocation
Geolocation is used for location aware browsing, which is an obvious threat to privacy. To disable geolocation, set `browser.search.geoip.url` to blank, `geo.wifi.uri` to blank, and `geo.enabled` to `false`.

### Tabs Crash Reporting
Reports when tabs crash. To disable crash reporting set `browser.tabs.crashReporting.sendReport` to `false`.

### Device sensors
Read [this article](https://blog.lukaszolejnik.com/stealing-sensitive-browser-data-with-the-w3c-ambient-light-sensor-api/) if you want to learn how device sensors can be used to violate your privacy. To disable device sensors set `device.sensors.enabled` to `false`.

### Battery
The battery status of your device can be used to fingerprint you. To disable the browser tracking of the battery status set `dom.battery.enabled` to `false`.

### Website monitoring of clipboard and context menu
By default, websites know when you copy parts of the page into the clipboard or open a context menu. To prevent this behavior set `dom.event.clipboardevents.enabled` and `dom.event.contextmenu.enabled` to `false`.

### WebGL
According to some sources, WebGL can be used to fingerprint your browser by generating a report hash. This technique can be tested [here](https://browserleaks.com/webgl). To disable WebGL set `webgl.disabled` to `true`.