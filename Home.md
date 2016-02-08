## Lists of settings and tweaks:
1. https://github.com/jamielinux/securemymozilla many!, also for **Thunderbird**  
2. https://github.com/Narga/user.js many!, with **docu**  
3. https://github.com/slosd/guiconfig many!, with **GUI**  
4. https://github.com/pyllyukko/user.js many!, with **docu**  
5. https://github.com/allo-/firefox-profilemaker many!, with **GUI**, by issue opener @allo-  
6. https://github.com/schomery/privacy-settings many!, with **GUI**  
7. https://github.com/dfkt/firefox-tweaks many!, with **docu**  
8. https://github.com/TheCreeper/PrivacyFox with **GUI**  
9. https://github.com/gunnersson/my_Mozilla_about-config_settings by issue opener @gunnersson  
10. https://github.com/privacytoolsIO/privacytools.io https://www.privacytools.io/#webrtc mostly covered elsewhere  
11. https://github.com/privacytoolsIO/privacytools.io https://www.privacytools.io/#about_config mostly covered elsewhere  
12. https://gist.github.com/haasn/69e19fc2fe0e25f3cff5 mostly covered elsewhere  
13. https://github.com/webcore-it/firefox-profile mostly covered elsewhere  
14. https://github.com/phette23/firefox-settings rather specific settings, not needed yet  
15. https://github.com/j127/Better-Firefox mostly covered elsewhere  

## My @gunnersson Mozilla settings
Me @gunnersson took 1. - 9. from above and tried to merge them.  
Please note:
- haven't restricted every phoning home to Mozilla, but it's covered at @allo-  
- haven't touched fonts settings yet, need reasonable compromise comfort<>fingerprint  
- haven't touched WebGL settings yet, need reasonable compromise comfort<>fingerprint  
- haven't touched most network speedups, too much stuff and too much research needed, up to user if he/she wants  
- haven't listed some entries I don't use, but are covered at @allo-

- https://github.com/gunnersson/my_Mozilla_settings/tree/master/Firefox
- https://github.com/gunnersson/my_Mozilla_settings/tree/master/Thunderbird

## Mozilla lists and docu:
- http://kb.mozillazine.org/Category:Preferences URL tells by name
- http://kb.mozillazine.org/About:config_entries URL tells by name
- http://kb.mozillazine.org/Category:Security_and_privacy-related_preferences URL tells by name 
- http://kb.mozillazine.org/Category:Configuration general info

## Testing facilities:
- https://www.ssllabs.com/ssltest/viewMyClient.html mostly SSL/TLS and other network capabilities
- https://www.howsmyssl.com/ mostly SSL/TLS capabilities
- https://cc.dcsec.uni-hannover.de/ mostly cipher suites capabilities
- http://browserspy.dk/browser.php main browser info
- http://browserspy.dk/headers.php main headers
- http://browserspy.dk/ much other stuff
- https://panopticlick.eff.org/ tracking test, footprint test

## Groups:
- [Website Tracking](Website_Tracking) (Beacons, Pings, different techniques used for evercookie, ...)
- [Firefox Tracking](Firefox_Tracking) (Healthreport, Addon Metadata)
- [Security Settings](Security_Settings) (TLS-Features, WebGL, etc.)
- [Privacy Settings](Privacy_Settings) (Referer, etc.)
- [Unwanted Features (optional)](Unwanted_Features_Optional) (Pocket, Geo-Location, ...)
- [Unwanted Features (obstrusive)](Unwanted_Features_Obstrusive) (Phishing Protection, etc.)

## Notes:
- if [Firefox Profilemaker](https://ffprofile.com/) becomes a [Firefox add-on](addon): I have seen some useful add-ons before. Do research.

## Look into:
- Meta Referer: https://bugzilla.mozilla.org/show_bug.cgi?id=704320 is it already fine or can we even improve with this? How does it affect the referer settings?