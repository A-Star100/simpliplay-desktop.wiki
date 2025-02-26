## What is Electron?
[Electron](https://electronjs.org) is a cross-platform desktop app development tool that lets you use HTML, CSS, JavaScript, or your favorite web framework, along with Node.js to control the native sections of your program, to create a cross-platform desktop app that can do whatever you want it to. It relies on Chromium to display the web-based code, and relies on Node.js for native code, like reading and writing from the file system by using the `fs` module for direct access.

## How and why does SimpliPlay use Electron?
SimpliPlay uses Electron because of the SimpliPlay web app. To save time and efforts but still make the app cross-platform, the web app was ported to desktop using Electron. At first, the desktop app was just a standalone port with no extra functionality, but now you can take snapshots of videos natively (thanks to Electron's Node.js), in-app, and even take advantage of DevTools without knowing the hotkey to toggle it.

Chromium, what Electron uses to display the web-based code, boasts support for many media codecs out-of-the-box, including H.264 and H.265/HEVC (for licensing issues, they both rely on the device's support), VP8 and VP9 (codecs included with Chromium with enhanced, native GPU acceleration), Matroska video (a side thing but nice for multimedia), AAC, M4A, QuickTime movies (Apple-only), MP3, WAV, OGG, Theora, Opus, and more. 

It uses FFmpeg, just like popular media players [VLC](https://www.videolan.org/vlc/) and [MPV](https://mpv.io/) do so they don't have to create their own decoders and hardware acceleration support. But all three softwares (VLC, MPV, *and* Chromium), add to what FFmpeg offers. They *all* offer a basic GUI for playback, in which Chromium allows the developer to modify with HTML, CSS, and JavaScript, or by using Node.js in Electron to overlay a web-based UI in a more native-like scope.

SimpliPlay uses Electron like most platforms do, cross web-and-native interaction and all. To learn more about *that*, go to [Electron's docs](https://www.electronjs.org/docs/latest/).

## How is this useful for us developers?
Good question! It means that you only need to know one *real* language, and two other web standards!

These are:
1. JavaScript
2. HTML
3. CSS

So that's *all* you need to know modify the desktop app. Not a lot, right? I mean, you don't have to delve into native just yet!

## How do I use Electron?
Take a look at [Electron's documentation](https://www.electronjs.org/docs/latest/).



