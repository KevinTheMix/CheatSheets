# Firefox

## Quick Tips

* Firefox supports full application-layer SOCKS4/SOCKS5 proxy protocol
* [Copy Link to Highlight](https://connect.mozilla.org/t5/ideas/copy-link-to-highlight/idi-p/16058) = appends `#:~:text=` URL suffix to highlight some text
* You can block requests to URL or domains, which is useful to debug OAuth callbacks and obtain a one-time authorization code without consuming it immediately
* Cannot screenshot tweets because of too long titles or special characters => either use Copy instead, or shorten title via Console `document.title = "tweet"`

## Glossary

* *.har* (HTTP Archive) = JSON-based network log format that can be exported & imported (for inspection), supported by most browsers (Network tab)
* **Brave** = FOSS Chromium-based browser marketed as privacy-focused (built-in ad block, fingerprinting protection, Tor-powered private browsing)
* **Firefox Beta** = to test about-to-be-released features
* **Firefox Developer Edition** = more features for web development (JavaScript debugger, CSS Grid virtualization, shape path editor, element font information)
* **Firefox Extended Support Release** (ESR) = for organizations who control their clients' desktops
* **Firefox Focus** = mobile device privacy browser with automatic tracking protection
* **Firefox Nightly** = for active users who volunteer to test & report bugs
* **LibreWolf** = FOSS Firefox fork with an emphasis on privacy & security
* **Opera GX** = gaming-themed-oriented alternative to Chromium-based Opera (has a mobile version)
* **Opera Air** = mindfulness-oriented browser alternative to Opera and Opera GX (includes breathing exercises, meditation, binaural beats, neck stretches features)
* **Vivaldi** = Norwegian freeware cross-platform Chromium-based browser with a built-in email client, calendar, translation
* **Zen Browser** = (2024) FOSS Firefox fork with tab organization QoL features (workspace grouping, compact mode, glance, split view)

## Menus

* Right-click > **T**ake Screenshot
* Tools
  * Browser Tools
    * Eyedropper = color picker
  * Settings
    * Privacy & Security > Logins & Passwords >
      * *Saved Logins* = view/delete saved logins & passwords
      * *Use a Primary Password* = encrypts FF stored logins & passwords
  * Help > More troubleshooting information > *Refresh Firefox…* (also when initiating Uninstall) = reset extensions & customizations
* `about:config`
  * `general.smoothScroll`
  * `browser.ctrlTab.sortByRecentlyUsed` = tabs cycling strategy (*1-2-3* or *1-2 1-2*)
  * `security.tls.version.enable-deprecated` = allow older TLS certificates

### Browser Toolbox

* (Page) Inspector
* Console
* Debugger
* Style Editor
* Performance
* Network
* ...

## Shortcuts

* `F6` or `Alt + D` or `Ctrl + L` = Go to address bar
* `F7` = Toggle Caret Browsing (displays text cursor that is usually hidden)
* `F12`== `Ctrl + Shift + I`  = Web Developer Tools

* `Backspace` = Go back (*note: this was changed in Firefox 86 to prevent loss of input data, but can be manually re-enabled*)
* `Alt + Left/Right` =  = Navigate back/forward
* `Alt + Mouse Scroll` = Navigate back/forward

* `Ctrl + {#}` = open {#}th tab
* `Ctrl + E/K` = search (bar)
* `Ctrl + U` = Page Source
* `Ctrl + Shift + J` = (master) Browser Console (able to log from all sources, eg a standalone popup page)
* `Ctrl + Shift + K` = opens Console and/or jumps focus to it
* `Ctrl + Shift + M` = Responsive Design Mode
* `Ctrl + Shift + X` = toggle left-to-right text
* `Ctrl + (Shift +) Tab` = next/previous tab
* `Ctrl + Page Up/Down` = next/previous tab

* `Shift + Del` = forget Search query (browse queries in Search bar via arrows)
* `Shift + Esc` = Process/Task Manager
* `Shift + Left/Right Mouse wheel` = scroll horizontally
* `(Shift +) Space` = (reverse) scroll

## Extensions

* [Web Developer's Toolbox](https://addons.mozilla.org/en-US/firefox/collections/4757633/webdeveloper)

* 7TV = Twitch & YouTube features, emotes
* Always Active Window (Always Visible) = prevents Facebook feed auto-refreshing (by JS spoofing visibility status)
* BetterTTV = Twitch & YouTube features, emotes
* Buster: Captcha Solver for Humans = auto captchas solving
* **Cookie AutoDelete** = delete closed tabs cookies
* Cookie Clicker Mod Manager = loads Cookie Clicker mods
* **Dark Reader** = dark mode everywhere
* **Decentraleyes** = blocks trackers
* DelayWebpage = applies a delay on distracting websites
* **Disable JavaScript** = disable JavaScript
* **DuckDuckGo Privacy Essentials** = blocks trackers
* **Facebook Container** = isolates Facebook
* Flash Player 2022 = Flash player
* FoxyProxy = open-source proxy management tool
* **Ghostery - Privacy Ad Blocker** = blocks ad trackers
* **Google Container** = isolates Google
* Honey = finds online shopping coupon codes
* Hoxx VPN Proxy = browser proxy
* HTTPS Everywhere (*discontinued*) = use HTTPS for websites that support it
* **I still don't care about cookies** = gets rid of most websites' cookie warnings
  * Avoid the original (*I don't care about cookies*) which was apparently sold to a data mining company (Avast?)
* Kee - Password Manager = KeePass
* Keep or Delete Bookmarks = clean up bookmarks
* **LeechBlock NG** = block time-wasting websites (eg `.*reddit\.com/r/pleiade.*`)
* Location Guard = hides/spoofs geolocation
* **NoScript** = protects against XSS & other web exploits
* **OneTab** = reduces memory usage & tab clutter
* **Privacy Badger** = blocks trackers
* Redirector = user-defined rules redirections
  * Facebook
    * Description = *Facebook redirect*
    * Example URL = *facebook.com*
    * Include pattern = `*facebook.com`
    * Redirect to = <https://www.facebook.com/?sk=h_chr>
    * Pattern type = Wildcard
    * Pattern Description = <https://lifehacker.com/how-to-force-a-chronological-feed-in-facebooks-new-desi-1842426847>
  * Reddit
    * Description = *Reddit front page*
    * Example URL = <https://www.reddit.com>
    * Include pattern = `*reddit.com`
    * Redirect to = <https://www.reuters.com>
    * Pattern type = Wildcard
* **Return YouTube Dislike** = displays YouTube dislikes count
* Ruffle - Flash Emulator = Flash player
* **ScrollAnywhere** = middle-click-based intertia scrolling
* SponsorBlock = skip YouTube video sponsors
* The Stream Detector = download streams
* **uBlock Origin** = blocks ads
  * Filter lists (according to [Reddit Piracy](https://old.reddit.com/r/GenP/wiki/index)), click *Update now* after checking:
    * Built-in = 5/5
    * Ads = 3/3
    * Privacy = 4/4
    * Malware protection, security = 2/2
    * Multipurpose = 1/2 (*Peter Lowe*)
    * Cookie notice = 4/4
    * (Social widgets = 0/3)
    * Annoyances = 9/9
* Video DownloadHelper = download HTTP videos (& images)
  * [DownloadHelper CoApp](https://github.com/aclap-dev/vdhcoapp) = cross-platform companion application enabling file writing, video player launcher, *ffmpeg*
* Video Scrubber for Instagram = displays Instagram video player controls
* **Video Speed Controller** = HTML5 video speed controls & keyboard shortcuts
  * `S` = faster
  * `D` = slower
  * `V` = toggle display
  * `G` = toggle 180% speed
