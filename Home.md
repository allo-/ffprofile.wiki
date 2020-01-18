## On using this Wiki
Linked lists below are fine, but it's hard to read them all and to filter for relevant stuff. If you wrote some of the lists or saw something interesting in it, please add it as issue and not in the wiki. If possible with some link to more information and some short description what it does (and maybe why this is relevant).

To collect and discuss settings, try adding them to the groups in the next section. We can then try to cleanup what's needed and extract them into commits issues.

## Contributing
- [[Contribute settings]]
- Help with the Website design
- Help to improve the text and instructions
- Help translating the website

## Groups:
- [Website Tracking](Website_Tracking) (Beacons, Pings, different techniques used for evercookie, ...)
- [Firefox Tracking](Firefox_Tracking) (Healthreport, Addon Metadata)
- [Security Settings](Security_Settings) (TLS-Features, WebGL, etc.)
- [Privacy Settings](Privacy_Settings) (Referer, etc.)
- [Unwanted Features (optional)](Unwanted_Features_Optional) (Pocket, Geo-Location, ...)
- [Unwanted Features (obstrusive)](Unwanted_Features_Obstrusive) (Phishing Protection, etc.)

## Lists of settings and tweaks:
1. https://github.com/jamielinux/securemymozilla also for **Thunderbird**  
2. https://github.com/Narga/user.js with **docu**  
3. https://github.com/pyllyukko/user.js with **docu**  
4. https://github.com/dfkt/firefox-tweaks with **docu**  
5. https://github.com/slosd/guiconfig with **GUI**  
6. https://github.com/schomery/privacy-settings with **GUI**  
7. https://github.com/TheCreeper/PrivacyFox with **GUI**  
8. https://github.com/allo-/firefox-profilemaker with **GUI**, by issue opener @allo-  
9. https://github.com/gunnersson/my_Mozilla_about-config_settings by issue opener @gunnersson  
10. ( https://github.com/privacytoolsIO/privacytools.io https://www.privacytools.io/#webrtc mostly covered elsewhere )  
11. ( https://github.com/privacytoolsIO/privacytools.io https://www.privacytools.io/#about_config mostly covered elsewhere )  
12. ( https://gist.github.com/haasn/69e19fc2fe0e25f3cff5 mostly covered elsewhere )  
13. ( https://github.com/webcore-it/firefox-profile mostly covered elsewhere )  
14. ( https://github.com/phette23/firefox-settings rather specific settings, not needed yet )  
15. ( https://github.com/j127/Better-Firefox mostly covered elsewhere )  
16. ( https://privacy-handbuch.de/handbuch_21u.htm )
17. ( http://configfox.sourceforge.net/ addon with about:config settings )
18. https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections (check how much of it is already covered)
19. https://github.com/Hunter-Github/awesome-firefox
20. https://github.com/Luis-Hebendanz/nix-configs/blob/master/overlays/firefox-with-config.nix

## My @gunnersson Mozilla settings
Me @gunnersson took 1. - 9. from above and tried to merge them.  
Please note:
- haven't restricted every phoning home to Mozilla, but it's covered at @allo-  
- haven't touched fonts settings yet, need reasonable compromise comfort<>fingerprint  
- haven't touched WebGL settings yet, need reasonable compromise comfort<>fingerprint  
- haven't touched most network speedups, too much stuff and too much research needed, up to user if he/she wants  
- haven't listed some entries I don't use, but are covered at @allo-

https://github.com/gunnersson/my_Mozilla_settings/tree/master/Firefox  
https://github.com/gunnersson/my_Mozilla_settings/tree/master/Thunderbird

## Testing facilities:
- please refer to https://github.com/gunnersson/my_Mozilla_settings/blob/master/FYI.md

## Notes:
- if [Firefox Profilemaker](https://ffprofile.com/) becomes a [Firefox add-on](addon): I have seen some useful add-ons before. Do research.

## Look into:
- Meta Referer: https://bugzilla.mozilla.org/show_bug.cgi?id=704320 is it already fine or can we even improve with this? How does it affect the referer settings?
Seems fine. TODO: Remove this section here later or add it as issue, if it's not already fine.