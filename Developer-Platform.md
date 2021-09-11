# Introduction

In addition to the base set of Flash controls included with the There client, several members have created custom controls.

There are two ways to migrate these to the ThereEdge platform.

* [Ruffle](https://ruffle.rs/) is a Flash emulator written in Rust and compiled into WebAssembly.  This is the quickest way to bring an existing Flash control into ThereEdge.
* Rewrite the control in HTML5/CSS/JavaScript.  Although this takes more work, it is generally a better experience and much easier to debug.

# Guidelines

In either case, there are some basic guidelines for creating the custom controls.

* As of ThereEdge 1.0.2, controls should not overwrite the base set.  Instead, they should have "2" suffix (e.g., "compass2.html", "compass2.css", "compass2.js").  This allows the custom control to persist when updating ThereEdge.
* Custom toolbars must remain the same height as the base set.
* If you contact an API, you'll need to add a [Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) header to the web server.  For Apache, the [syntax](https://httpd.apache.org/docs/current/mod/mod_headers.html#Header) is `Header Set Access-Control-Allow-Origin http://127.0.0.1:9999`.
* A developer build of FlashProxy.dll allows the use of the developer console.  Contact me if you need this.

# Migration Options

## Ruffle

This options uses a [modified](https://github.com/Molanda/ruffle/tree/setvariable) version of Ruffle which implements the `SetVariable` function.  This is included with the ThereEdge platform.

The following are the Ruffle wrapper files for an example custom compass control.

### compass2.html
```
<!DOCTYPE html>
<html lang="en-US">
<head>
<title>Compass</title>
<meta http-equiv="content-type" content="text/html; charset=utf-8">
<link rel="stylesheet" type="text/css" href="compass2.css">
<script src="../js/jquery-3.5.1.min.js"></script>
<script src="../js/framework.js"></script>
<script src="../js/ruffle.js"></script>
<script src="compass2.js"></script>
</head>
<body>
</body>
</html>
```

### compass2.css
```
body {
  margin:0px;
  font-family:sans-serif;
  font-size:16px;
  color:#000;
  user-select:none;
  text-size-adjust:none;
  overflow:hidden;
}

ruffle-player {
  width: 220px;
  height: 315px;
}

ruffle-player:not([data-ready="1"]) {
  display:none;
}
```

### compass2.js
```
There.init({
  data: {
    queue: [],
    isReady: false,
  },

  onReady: function() {
    There.fsCommand('setStageWidthHeight', {
      width: 220,
      height: 315,
    });

    There.fsCommand('setWidthHeight', {
      width: 220,
      height: 315,
    });

    There.fsCommand('setTextureBitDepth', {
      depth: 32,
    });
  },

  onVariable: function(name, value) {
    There.data.queue.push({name: name, value: value});
    if (There.data.player == undefined) {
      if (name != 'there_ready') {
        return;
      }
      const ruffle = window.RufflePlayer.newest();
      There.data.player = ruffle.createPlayer();
      There.data.player.config = {
        autoplay: 'on',
        unmuteOverlay: 'hidden',
        contextMenu: false,
        backgroundColor: '#0000',
      };
      There.data.player.onFSCommand = function(command, query) {
        There.fsCommand(command, query);
        if (There.data.isReady == false) {
          There.data.isReady = true;
          setTimeout(There.forwardRuffleVariables, 0);
        }
      };
      $('body').append(There.data.player);
      There.data.player.load({
        url: `http://${There.variables.there_resourceshost}/resources/compass/compass2.swf`,
        allowScriptAccess: true,
      }).then(function() {
        $('ruffle-player').attr('data-ready', '1');
      });
      return;
    }
    There.forwardRuffleVariables();
  },

  forwardRuffleVariables: function() {
    if (There.data.isReady) {
      while (There.data.queue.length > 0) {
        const entry = There.data.queue.shift();
        There.data.player.instance.set_variable(`_root.${entry.name}`, entry.value);
      }
    }
  },
});
```

* The initial width and height should be modified to the correct values in the CSS and JavaScript files.
* The background color must be opaque.
* There is currently an issue with text entry.  The user must click in the text box with the left button followed by the right button.  I haven't had any success faking the right button click with a [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent), but will update this if someone finds a solution.

## HTML5/CSS/JavaScript

Although this seems like the more terrifying option, it's probably easier than debugging Flash running in an Emulator running in a browser control.

There is a [Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler) that can be helpful if the original source to the custom control is no longer available.

### Getting Started

For a custom compass, create a "compass2.html" file that is similar to the following:

```
<!DOCTYPE html>
<html lang="en-US">
<head>
<title>Compass</title>
<meta http-equiv="content-type" content="text/html; charset=utf-8">
<link rel="stylesheet" type="text/css" href="compass2.css">
<script src="../js/jquery-3.5.1.min.js"></script>
<script src="../js/framework.js"></script>
<script src="compass2.js"></script>
</head>
<body>
<div class="compass">
Hello World!
</div>
</body>
</html>
```