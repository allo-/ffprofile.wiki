Lists of settings and tweaks:
- https://github.com/jamielinux/securemymozilla many!, also for **Thunderbird**
- https://github.com/Narga/user.js/blob/master/user.js many!, with **docu**
- https://github.com/slosd/guiconfig many!, with **GUI**
- https://github.com/pyllyukko/user.js many!, with **docu**
- https://github.com/allo-/firefox-profilemaker many!, with **GUI**, by issue opener @allo-
- https://github.com/schomery/privacy-settings many!, with **GUI**
- https://github.com/dfkt/firefox-tweaks many!, with **docu**
- https://github.com/TheCreeper/PrivacyFox with **GUI**
- https://github.com/gunnersson/my_Mozilla_about-config_settings by issue opener @gunnersson
- https://github.com/privacytoolsIO/privacytools.io https://www.privacytools.io/#webrtc mostly covered elsewhere
- https://github.com/privacytoolsIO/privacytools.io https://www.privacytools.io/#about_config mostly covered elsewhere
- https://gist.github.com/haasn/69e19fc2fe0e25f3cff5 mostly covered elsewhere
- https://github.com/webcore-it/firefox-profile mostly covered elsewhere
- https://github.com/phette23/firefox-settings rather specific settings, not needed yet
- https://github.com/j127/Better-Firefox mostly covered elsewhere

Mozilla lists and docu:
- http://kb.mozillazine.org/Category:Security_and_privacy-related_preferences URL tells by name 
- http://kb.mozillazine.org/Category:Preferences URL tells by name
- http://kb.mozillazine.org/About:config_entries URL tells by name
- http://kb.mozillazine.org/Category:Configuration general info

Testing facilities:
- https://www.ssllabs.com/ssltest/viewMyClient.html mostly SSL/TLS and other network capabilities
- https://www.howsmyssl.com/ mostly SSL/TLS capabilities
- https://cc.dcsec.uni-hannover.de/ mostly cipher suites capabilities
- http://browserspy.dk/browser.php main browser info
- http://browserspy.dk/headers.php main headers
- http://browserspy.dk/ much other stuff
- https://panopticlick.eff.org/ tracking test, footprint test

Groups:
- [Website Tracking](Website_Tracking) (Beacons, Pings, different techniques used for evercookie, ...)
- [Firefox Tracking](Firefox_Tracking) (Healthreport, Addon Metadata)
- [Security Settings](Security_Settings) (TLS-Features, WebGL, etc.)
- [Privacy Settings](Privacy_Settings) (Referer, etc.)
- [Unwanted Features (optional)](Unwanted_Features_Optional) (Pocket, Geo-Location, ...)
- [Unwanted Features (obstrusive)](Unwanted_Features_Obstrusive) (Phishing Protection, etc.)

How to categorise, what to categorise?
- Opt-In vs. Opt-Out
- previous default vs. recommended default
- focus on security and/or comfort (security resp. comfort may be devided up)
- could/will break some/many connections/sites or actually not
- actually built-in vs. additional subscriptions (who would provide subscriptions?)

Some TODO (no order of priority yet):
- collect lists of settings
- review them
- make a master list with categories and priority
- think about [Firefox Profilemaker](https://ffprofile.com/): should it stay this way as a service website, become a Firefox add-on, etc.?
- what about subscriptions: generally yes/no? who/where?
- research and review docu for settings (so many settings, so few helpful docu...)
- is it needed to test every case?
- how to test/what to test?
- ask the guys mentioned above if willing to help or share
- if [Firefox Profilemaker](https://ffprofile.com/) becomes a **[Firefox add-on](addon)**: I have seen some useful add-ons before. Haven't saved them, what a pitty. Do research.
- if [Firefox Profilemaker](https://ffprofile.com/) stays a service website: what if there is much more access than before? willing to share and announce?
- feature request: some easy way to import and export settings
- look for duplicates (I mean not just settings, also project work)
- try to make order of priority (project work)
- er, just got this idea at last: is it really worth everything to make it that big? ... more people using Chrome, less people using Firefox (even some former fans "hating" Firefox now) - I still like Firefox for OpenSourceSoftware, community project, highly adjustable and extensible - but other people? (doing the work: PRO Mozilla provides that many settings, CON there's just few info/docu available, not easy...)

Look into:
- Meta Referer: https://bugzilla.mozilla.org/show_bug.cgi?id=704320 is it already fine or can we even improve with this? How does it affect the referer settings?