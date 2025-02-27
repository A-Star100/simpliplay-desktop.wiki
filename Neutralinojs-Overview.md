# Neutralinojs Overview
To learn more about [Neutralinojs](https://neutralino.js.org/), [just read their docs](https://neutralino.js.org/docs/).

## What is Neutralinojs
Neutralinojs is a cross-platform framework like [Electron](https://electronjs.org) that embeds your web app inside a browser. But the difference is that Neutralinojs uses the built-in web browser that comes with your computer instead of packaging a fully-fledged web browser like Chromium, saving hundreds of MBs of space, but this also means a few disadvantages.

Neutralinojs starts a simple, C++ based static web server to display the web-based files that power your desktop app, and these files (to prepare for serving) are packaged inside a [NEU archive](https://neutralino.js.org/docs/distribution/overview).

This can trigger antivirus software, unlike Electron, which packages your web-based files in an [ASAR archive](https://electronjs.org/docs/latest/tutorial/asar-archives) packaged inside the app, and extracts the contents of it at runtime to display your web app. 

Electron on paper may seem a lot faster, but Neutralinojs's C++ static server is **extremely** optimized for performance, so not much of a difference is made, but once Electron's cache has ramped up, it starts up faster than Neutralinojs or at the same speed on most devices.

Neutralinojs using a web server can be disadvantageous, however, because `file://` URIs won't work (Neutralinojs adds `http://` to the start of them, but it won't work even if you remove that) and CORS will apply when accessing online resources, unlike Electron, which supports `file://` URIs because it is a trusted environment and thus CORS doesn't apply, so any online resource may load at your wish unless you specify otherwise in your Electron app's Node.js.

But Neutralinojs offers **one thing** that obliterates all of its disadvantages. The file size is less. Much less. Your average Electron app can be ~252 MB on some devices, but your average Neutralinojs app is ~2MB on those same machines!

## Why Neutralinojs
Neutralinojs is lightweight yet super efficient. It isn't very suited for things like media playback like Electron is because built-in webviews prioritize different formats, but it is a good choice for simplistic apps, and Neutralinojs too provides web-to-native and native-to-web interaction. So, especially for **Lite** versions of an app, Neutralinojs ends up being a ***very*** good choice.

## Why does SimpliPlay use Neutralinojs?
The Lite version uses it mostly for a small filesize and portability for those that want it. It lacks as much support for media formats and codecs. There aren't many other benefits to using Neutralinojs, especially since it is smaller than Electron.
