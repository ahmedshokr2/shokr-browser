# Testing status

What has actually been checked, and what has not. Keep this honest: it is the only record of how far each release was tested.

## v1.2 (current)

Verified:

- **Translation URL rewriting** — 7 unit cases on the JVM, all pass: plain host, host with a path, query strings preserved, hosts containing dashes (`my-site.com` -> `my--site-com.translate.goog`), and round-trip back to the original address. Source: `src/com/shokr/browser/Translate.java`.
- **The proxy addresses the app builds really return translated pages** — fetched over HTTP with an Android user agent, HTTP 200 with Arabic content: bbc.com, edition.cnn.com, theguardian.com, en.wikipedia.org, youm7.com, aljazeera.net. Fails (page comes back essentially untranslated): youtube.com, github.com, because their pages are almost entirely JavaScript.
- **The APK itself** — signed, 100,765 bytes, `versionName 1.2` / `versionCode 3`, and the dex contains the new `Translate` class, the fullscreen methods and the translate icon, so the published file is the build described above.
- **Installs and starts on Android 11 (x86 emulator)** — `adb install` succeeded, `MainActivity` became the focused and resumed activity, the WebView sandbox process started, and logcat showed no crash and no ANR.

Not verified:

- **Nothing in the UI has been looked at.** No screenshot of the translate menu item exists and no video has been played in the app. The emulator on the machine this was built on cannot produce a usable screen: it has no KVM, one core and 2 GB of RAM, so the guest has to be forced down to 1 GB (the emulator launcher insists on 2 GB, which the kernel OOM-kills). The light test image boots but every screenshot is solid black; the normal Android 11 image renders but stalls the host before the UI can be driven. Treat any further emulator attempt on that box as wasted time unless the box has KVM.
- **Fullscreen video, on a device** — the handler is implemented (fullscreen layer above the chrome, system bars hidden, screen kept on, flags re-applied on rotation, back leaves fullscreen) but it has never been exercised.

## If video misbehaves on a phone, look here first (v1.3)

1. Z-order of the fullscreen layer: `fsHost` is added with `addContentView` and raised with `bringToFront()`; if the player ends up behind the address bar, or the video is clipped to the page area, that is the layer to fix.
2. Immersive flags: `setFullscreenUi(boolean)` in `MainActivity` is what hides the status and navigation bars, and `onConfigurationChanged` re-applies them after a rotation. Bars reappearing over the video, or staying hidden after leaving fullscreen, are both this method.
3. Surface teardown: `Browser.attach()` no longer re-adds a WebView that is already in the container, because detaching it kills a playing video. If a video goes black when the app is backgrounded and reopened, that is the code path to check.
