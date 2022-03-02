# Background

The stock [There](https://www.there.com/) client uses two ActiveX controls for the UI:

* The [Microsoft Internet Explorer WebBrowser](https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/aa752127(v=vs.85)) control which is used within the client to browse the [webapps](https://www.hmph.us/there/to/#/therecentral/there_central.xml).
* The [Adobe Shockwave Flash Player](https://helpx.adobe.com/shockwave/shockwave-end-of-life-faq.html) control which is used for most of the toolbars, game huds, ChangeMe, etc...

This project includes two new controls which replace the above. Both use the [Microsoft Edge WebView2](https://docs.microsoft.com/en-us/microsoft-edge/webview2/) control, which uses the open source [Chromium](https://www.chromium.org/Home) for rendering.

* [BrowserProxy](https://github.com/hmphus/there-edge/tree/main/BrowserProxy) - Proxies the IWebBrowser2 interface to the WebView2 control. Also proxies the ThereVoiceTrainer control and fixes the teleport links, both of which normally require Internet Explorer.
* [FlashProxy](https://github.com/hmphus/there-edge/tree/main/FlashProxy) - Proxies the IShockwaveFlash2 interface to the WebView2 control. Requests to the internal http<nowiki/>://127.0.0.1:9999/ address and [fscommand](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/package.html#fscommand()) calls are forwarded to the client. Flash variables from the client are forwarded to the web controls.


In addition, the following Flash controls have been ported to HTML5.

* [Teleport](https://github.com/hmphus/there-edge/tree/main/Resources/guiman)
* [Compass](https://github.com/hmphus/there-edge/tree/main/Resources/compass)
* [Volume](https://github.com/hmphus/there-edge/tree/main/Resources/volumecontrol)
* [FunFunder](https://github.com/hmphus/there-edge/tree/main/Resources/funfinder)
* [ShortcutBar](https://github.com/hmphus/there-edge/tree/main/Resources/shortcutbar)
* [EmotionsBar](https://github.com/hmphus/there-edge/tree/main/Resources/emotionsbar)
* [MessageBar](https://github.com/hmphus/there-edge/tree/main/Resources/messagebar)
* [ChangeMe](https://github.com/hmphus/there-edge/tree/main/Resources/changeme)
* [ChangeMe Dialog](https://github.com/hmphus/there-edge/tree/main/Resources/changeme)
* [Communicator](https://github.com/hmphus/there-edge/tree/main/Resources/communicator)
* [Trade](https://github.com/hmphus/there-edge/tree/main/Resources/trade)
* [Spades](https://github.com/hmphus/there-edge/tree/main/Resources/sg)
* [Hearts](https://github.com/hmphus/there-edge/tree/main/Resources/sg)
* [Gin](https://github.com/hmphus/there-edge/tree/main/Resources/sg)
* [Motu Motu](https://github.com/hmphus/there-edge/tree/main/Resources/sg)
* [Habanero Holdem](https://github.com/hmphus/there-edge/tree/main/Resources/sg)
* [Cracked](https://github.com/hmphus/there-edge/tree/main/Resources/sg)

# FAQ

## Was this software created by Makena?
No, in the same way that Makena didn't create the Shockwave Flash Player or Internet Explorer WebBrowser controls.

Modern software is often a mix of custom built code, open source projects, and commercial libraries.

## What is the goal of this project?
Adobe, Microsoft, Google, Apple, and many other companies have recommended uninstalling Flash due to security issues.  The Shockwave Flash Player was [discontinued on April 9, 2019](https://helpx.adobe.com/shockwave/shockwave-end-of-life-faq.html).  At the end of 2020, Adobe asked Microsoft to [remove the Shockwave Flash Player from Windows](https://support.microsoft.com/en-us/topic/kb4577586-update-for-the-removal-of-adobe-flash-player-october-27-2020-931521b9-075a-ce54-b9af-ff3d5da047d5) and [enabled a kill switch](https://www.adobe.com/products/flashplayer/end-of-life.html) to prevent the player from operating.

In addition, [Internet Explorer will be retired in 2022](https://blogs.windows.com/windowsexperience/2021/05/19/the-future-of-internet-explorer-on-windows-10-is-in-microsoft-edge/).

This project was designed to provide an alternative to these technologies by using a more secure, modern, and supported platform as a base.

Since this project is open source, everyone has an opportunity to review the code to ensure that it meets their expectations for security.

## Which operating systems are supported?
Windows 8.1, 10, and 11 have been thoroughly tested.  Windows 8 might work, but has not been tested.  [Windows 7](https://support.microsoft.com/en-us/windows/windows-7-support-ended-on-january-14-2020-b75d4580-2cc7-895a-2c9c-1466d9a53962) is functional as of version 1.0.2, but has some limitations.

## Do I need to change my browser?
No, you can continue using your favorite browser outside of the There client.

## Why is a patch needed for the There client?
ActiveX controls are all identified by UUIDs.  For example, the UUID for the Shockwave Flash Player is D27CDB6B-AE6D-11CF-96B8-444553540000.

Since this project includes two replacement ActiveX controls, different UUIDs are required.

Without support from Makena, the only options is to [patch the client](https://github.com/hmphus/there-edge/blob/main/SetupThereEdge/SetupThereEdge.py) to replace these UUIDs.

## How do I install an update?
A system message will be displayed when an update is available.  Close the client, download the archive, and run setup.exe to install the update.  As of version 1.0.2, controls created by other developers will persist after updates.

## Can I switch between the Flash/IE and Edge clients?
As long as Flash and IE are still installed, you can choose between the original and patched clients as necessary.

## Can I uninstall the Adobe Shockwave Flash Player?
Yes, it is recommended that the Shockwave Flash Player be uninstalled to secure your system.  Adobe has provided [instructions](https://helpx.adobe.com/flash-player/kb/uninstall-flash-player-windows.html) on how to do this.

## Can I uninstall Internet Explorer?
Yes, Microsoft has provided [instructions](https://docs.microsoft.com/en-us/troubleshoot/browsers/disable-internet-explorer-windows) how to disable Internet Explorer on Windows 10.  Other versions of Windows have similar instructions.

## How do I change the start page for the client browser?
With version 1.0.6 or higher installed, visit https://webapps.prod.there.com/edge using the client browser.  Note that this is a virtual URL and doesn't work outside the client.

## Will this fix all of the crashes and issues in There?
The testing team has consistently noted that the There experience seems more stable since many of the crashes were caused by Flash memory issues.  However, this project only covers a portion of the user interface and doesn't change how the client operates overall.

## Malwarebytes is freaking out... What should I do?
Please report it to them in the "[ThereEdge installer false positive](https://forums.malwarebytes.com/topic/277421-thereedge-installer-false-positive/)" thread.  Follow their [instructions](https://forums.malwarebytes.com/topic/3228-please-read-before-reporting-a-false-positive/) on how to save a log to attach to the report.

## I'm experiencing slow performance and rubberbanding... What should I do?
Since this project uses a copy of the There executable with a different name, firewalls may consider it new software and limit the outgoing ports.

There is a help article on "[How to configure firewalls to allow There to work](https://www.hmph.us/there/to/#/help/kb37.xml)" that may be useful.  Use "ThereEdge.exe" instead of "There.exe" when following the steps.

## When I try to invoke a web command I created in "bedican.xml", I end up at "https<nowiki/>://undefined"... What should I do?

The Flash player allows XML that is invalid, while Ruffle parses it according to the [spec](https://www.w3.org/TR/xml/).

In particular, `&`, `<`, and `>` must be escaped as `&amp;`, `&lt;`, and `&gt;`, respectively.

For example, the URL for a group IM should be entered as follows:

`<url>https://webapps.prod.there.com/clubs/clubs?op=im&amp;id=123456</url>`