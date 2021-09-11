# Background

The stock [There](https://www.there.com/) client uses two ActiveX controls for the UI:

* The [Microsoft Internet Explorer WebBrowser](https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/platform-apis/aa752127(v=vs.85)) control which is used within the client to browse the [webapps](https://www.hmph.us/there/to/#/therecentral/there_central.xml).
* The [Adobe Shockwave Flash](https://helpx.adobe.com/shockwave/shockwave-end-of-life-faq.html) control which is used for most of the toolbars, game huds, ChangeMe, etc...

This project includes two new controls which replace the above. Both use the [Microsoft Edge WebView2](https://docs.microsoft.com/en-us/microsoft-edge/webview2/) control, which uses the open source Chromium for rendering.

* BrowserProxy - Proxies the IWebBrowser2 interface to the WebView2 control. Also proxies the ThereVoiceTrainer control and fixes the teleport links, both of which normally require Internet Explorer.
* FlashProxy - Proxies the IShockwaveFlash2 interface to the WebView2 control. Requests to the internal http<nowiki/>://127.0.0.1:9999/ address and [fscommand](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/system/package.html#fscommand()) calls are forwarded to the client. Flash variables from the client are forwarded to the web controls.


In addition, the following Flash controls have been ported to HTML5.

* Teleport
* Compass
* VolumeControl (Opens the Settings panel with the Qt version of the volume control)
* FunFunder
* ShortcutBar
* EmotionsBar
* MessageBar
* ChangeMe
* ChangeMe Message Dialog
* Communicator (Opens the IM dialog)
* Trade
* Spades
* Hearts
* Gin
* Motu Motu
* Habanero Holdem