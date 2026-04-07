---
layout: post
title: "Spyware on Android"
date: 2026-02-06 15:10 +0100
categories: arch android package-manager adb samsung
---

_Note: this article was written in the past (not published) and updated today._
So, as many more owners of Samsung smartphones, I got the pleasure of getting pestered with a notification sent by an app named "AppCloud". AppCloud? Huh? Doesn't ring a bell.
And I do not remember installing this app, nor having seen it on any of my devices, either iOS or Android. Funny. So I clicked on it. "Download great apps for your device", the title read.
Ok, so that sounds like a poor man's version of the Play Store. Just with trying to force you to download trash apps, such as "SHEIN - shopping online" and "Royal Match". Hmm. Well, I don't guess I need those. Like, ever.
Luckily, I found a tiny "skip" button in the corner. But wait - that didn't work. So I just quit the app. And I could finally devote myself to useful coding. For the moment. 
Well, about an hour later, guess what came. An AppCloud notification. But not any classic notification. One that _did **not**_ say it was from AppCloud - no sign whatsoever.
"Your device isn't fully set up. Click here to complete setup." And a large "75%" progress bar. Well, why wouldn't you have notified me earlier? During the OOBE? Oh, great. So I thought, "oh well, I must have forgot something".
I clicked on it - and the pestering AppCloud virus popped up again. Great. With even more apps, and some preselected. But first, it wanted me to read and accept some T&C or EULA, however you call it. 
And there was nothing stating "AppCloud" etc. Seemed ok. And it STILL didn't say I was in AppCloud. 
Now, I was fed up. I shut down. And I went to Settings and checked the permissions. Seems like this was spyware. **WHY** does it need root access, location access etc.? (And pretty much people in the Internet agree with me).
But _what_ was AppCloud? I went and googled it. And the Samsung forums came up with this very short summary that, well, summarizes it: 
> AppCloud is essentially a multi purpose kind-of-backdoor for bloatware and marketing apps by Samsung and the telephone companies which SAMSUNG cooperates with to get their phones sold. 
So I disabled it. No luck. "Complete device setup now!"

Oh, great. So I went to my favorite Linux PC, fired it up and typed: ```sudo pacman -Syu && sudo pacman -S adb```. Huh? No adb package? Whatever. ```yay -S adb```. What? No adb even in AUR? 
So I went and fired up my other box with my (even more) favorite OS - Solus. But they _also_ didn't have a "adb" package. An ```eopkg sr adb``` later, I had the answer. So ```sudo pacman -S android-tools``` it was.
So, now I had a working ADB, I connected my device. Nothing happened. Nil. What I needed to do was shut it down, enter "Settings", enter ADB settings, reset keys, go to the Mode settings, select File transfer, lock and THEN it worked.
All that was left was adb shell. And how nice it feels to know you're so close to deleting spyware... Until you get the answer there's none. Like, nothing. Nil. Null. Zero. 
```bash 
2|a05s:/ $ pm list packages | grep appcloud
1|a05s:/ $
```
Hmm. Let's google.
```bash
1|a05s:/ $ pm list packages | grep aura
package:com.aura.oobe.samsung.gl
```
There it was. But wait. **com.aura**.oobe.samsung.gl? So that translates to parent domain aura.com. But aura.com is "an American digital identity protection company", according to Wikipedia. What? A **DATA PROTECTION** company making spyware? That's today's world... 
But another search later, I now knew that was a company with the same name, that belonged to Israeli adtech company "ironSource". That now belongs to Unity. (Perhaps that's why I got these game recommendations?) 
Anyways, back to the removal. 
```
05s:/ $ pm uninstall -k --user 0 com.aura.oobe.samsung.gl
Success
a05s:/ $
```
Exit and remove. And now you have a bloat less. But my phone restarted. And the logs said the trigger was "AndroidTM recovery". Why? Was that a critical system part? I don't think so.
And today's article comes to an end.
