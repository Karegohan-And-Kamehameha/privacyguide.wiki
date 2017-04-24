This page contains a comprehensive list of addons that are recommended to enhance your privacy whilst browsing the internet. Alternatives for some of the addons are also provided, but for obvious reasons all of them could not be listed. By default the addons are listed for Waterfox with Pale Moon alternatives mentioned where relevant. If alternatives are listed, only use one of the addons mentioned in the section, the recommended addon is the one that starts the section.

### [uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/)  
The most efficient ad blocker and tracker blocker in existence. Be sure to activate all of the lists relevant for your region and check the additional privacy enhancing settings in the dashboard. Also works with Pale Moon.

Alternatives:  
Adblock Plus − a less efficient ad blocker that doesn't parse the lists properly before applying filters. The creators also engage in a shady policy of "acceptable ads" which is de facto blackmailing ad companies to pay them money in order to get ads whitelisted.  
Adblock Latitude − a fork of Adblock Plus for Pale Moon. Without acceptable ads, but still not efficient.  
Ghostery − a tracker blocker made by an ad company, that [tracks you](https://lifehacker.com/ad-blocking-extension-ghostery-actually-sells-data-to-a-514417864). To be avoided.  
Disconnect, Privacy Badger, Waterfox built-in tracking protection − these are good tracker blockers, but they are not needed and will only slow down your browser if you are already using uBlock Origin with all of the relevant lists.

### [uMatrix](https://addons.mozilla.org/en-US/firefox/addon/umatrix/?src=search)
A granulated script blocker and content control manager from the authors of uBlock Origin. Probably the most important addon for security and privacy. Also works in Pale Moon.  
Recommended settings: everything except css and images globally blocked by default, if websites don't load properly, unlock first party content and, if needed, other content sources one by one. Be sure to also enable blocking of hyperlink auditing and local storage deletion in the settings and activate the hosts files for blocking trackers and malware.

Alternatives:  
NoScript − a much less powerful script blocker with some additional capabilities of protection against XSS, cross-zone DNS attacks and clickjacking. It is a common misconception that these techniques are unique to NoScript, but in reality the authors just use buzzwords to conceal functionality that is already present in uMatrix.  
RequestPolicy Continued − a content source manager without diversification by types of content. It was useful before uMatrix got ported to Firefox, but has lost its uses since.  
Policeman − a powerful content control manager that has most of the functionality of uMatrix, but without the matrix interface.

### [HTTPS Everywhere](https://addons.mozilla.org/en-US/firefox/addon/https-everywhere/?src=search)  
An addon by the EFF that redirects http websites to their https versions where supported. It also contains an SSL observatory that verifies the integrity of https certificates within the browser.  
**Pale Moon alternative:** [Encrypted Web](https://addons.palemoon.org/extensions/encrypted-web/)

Alternatives:  
Smart HTTPS − unlike HTTPS Everywhere that uses a whitelist, this addon attempts to connect to every website via https and reverts back to http if the website doesn't load correctly. Despite the information mentioned in the header, this addon can be used together with HTTPS Everywhere, but it may break the functionality of websites and is therefore not recommended.

### [SSleuth](https://addons.mozilla.org/en-US/firefox/addon/ssleuth/?src=search)
This addon inspects the security of https certificates and provides a quick and easy way to see if your connection is truly secure by providing a rating. Also allows more detailed inspection of the used protocols.  
**Pale Moon alternative:** [CipherFox](https://addons.palemoon.org/addon/cipherfox/) − not as intuitive as SSleuth and requires basic knowledge of crypto to understand, but performs the same function.  
**Note:** it is possible to install an older version of SSleuth on Pale Moon, but that is not recommended, because the aforementioned version does not identify the protocols correctly and will only cause confusion.

Alternatives:  
Calomel SSL Validation − does the same thing as SSleuth, but with a less intuitive interface.

### [Decentraleyes](https://addons.mozilla.org/en-US/firefox/addon/decentraleyes/)
Decentraleyes provides local alternatives to libraries that are usually hosted on CDNs that may track you. An easy install and forget extension that protects your privacy and speeds up browsing.  
**[Pale Moon version](https://addons.palemoon.org/addon/decentraleyes/)**

### [CanvasBlocker](https://addons.mozilla.org/en-US/firefox/addon/canvasblocker/?src=search)
Blocks browser fingerprinting that uses the HTML5 canvas API by spoofing or blocking the readouts.  
**Pale Moon alternative:** no addon required, set `canvas.poisondata` to `true` in about:config.

### [Self-Destructing Cookies](https://addons.mozilla.org/en-US/firefox/addon/self-destructing-cookies/?src=search)
Deletes cookies that were set by websites which are no longer used. Has two whitelists which can keep cookies from selected websites for the session or forever.  
**Pale moon alternatives:** [Cookies Exterminator](https://addons.mozilla.org/en-US/firefox/addon/cookies-exterminator/), [Crush Those Cookies](https://addons.palemoon.org/addon/crush-those-cookies/)

### [Cookies Manager+](https://addons.mozilla.org/en-US/firefox/addon/cookies-manager-plus/?src=search)
An advanced cookie manager that allows users to find, view, edit and change the parameters of cookies. Also works in Pale Moon.

### [Flagfox](https://addons.mozilla.org/en-US/firefox/addon/flagfox/?src=search)
An addon that shows the flag of the country where the website is hosted in the address bar. Important for recognizing websites hosted in US, UK and Fourteen Eyes Countries. Also works in Pale Moon.

### [FlashHider](https://addons.mozilla.org/en-US/firefox/addon/flashhider/?src=search)
FlashHider hides the presence of Flash in your browser from websites that are not whitelisted in its settings. FlashHider does not replace a content blocker, because it doesn't block flash from running, but only hides its presence. It is useful to avoid being fingerprinted by the flash version installed and to force websites to use HTML5, if supported. Obviously, only required for those who have Flash installed. Also works in Pale Moon.

### [FoxyProxy Standard](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/)
The most advanced and feature rich proxy manager extension. Supports multiple http, https and socks proxies with advanced rules. Also works in Pale Moon.

Alternatives: there are many, many simpler proxy managers on AMO, many of which try to fetch lists automatically or are not vendor neutral, but unless the addon is made by your VPN provider, they are not recommended for use due to both lesser functionality and often privacy concerns.

### [Smart Referer](https://addons.mozilla.org/en-US/firefox/addon/smart-referer/)
Spoofs the referrer when visiting links that lead to third party websites to prevent them from knowing where you came from. Also works in Pale Moon.

Alternatives:  
RefControl − while RefControl does seem to have a more ergonomic interface, the way it handles spoofing often breaks websites with content hosted on third party servers, such as videos and requires those to be fixed manually.  
Waterfox built-in `network.http.referer.XOriginPolicy` preference − has the same problems as RefControl and does not include a whitelist, which makes fixing broken websites impossible.

### [Random Agent Spoofer](https://addons.mozilla.org/en-US/firefox/addon/random-agent-spoofer/)
An addon that allows users to spoof the useragent of their browser including additional options that can be detected via JavaScript. Comes with a ton of additional features and options, many of which save users the trouble of tweaking about:config options.  
In Pale Moon v0.9.5.5 can be installed using the Moon Tester Tool.  
**Note:** rotating the profiles too often may cause the useragent and the JavaScript parameters to not match, it is therefore recommended to limit the amount of rotations to higher time frames.
**Warning:** websites that use JavaScript will still be able to determine your real useragent via headers if additional parameters are not spoofed, which means that spoofing your useragent globally is only going to make it easier for them to fingerprint you. Luckily, Random Agent Spoofer covers this by spoofing all the other stuff too.  
**Warning 2:** spoofing the useragent to a different browser engine or OS may cause websites to display incorrectly.

Alternatives:  
User-Agent Switcher, Blender, et cetera − due to the two warnings mentioned above, these addons are not recommended because they spoof the useragent globally.  
UAControl − spoofs the useragent on a per-site basis, but doesn't have the ability to spoof JavaScript detection.  
Modify Headers − adds the ability to modify headers manually. Theoretically capable of doing what Random Agent Spoofer does, but much less convenient.