# Shokr Browser

A Chrome-style browser for Android, built on the system WebView. No engine of its own: it drives Android's WebView, so it stays small (about 100 KB) and uses the WebView your phone already keeps up to date.

**Install:** download `shokr-browser-1.1.apk` from [Releases](https://github.com/ahmedshokr2/shokr-browser/releases/latest) and open it on the phone. Android will ask you to allow installing from this source.

## What it does

- Multiple tabs, a tab switcher, and a new-tab page with shortcuts. A tab keeps its page loaded when you switch away and back.
- Address bar that doubles as Google search.
- Back, forward, reload, home, and a page progress bar.
- Bookmarks and history, stored on the device in SQLite.
- Downloads list (files go to the phone's Downloads folder).
- Private tabs: pages opened there are not added to history, form data is not saved, and cookies are blocked while the tab is open. It is not an isolated session: private tabs run on the same profile as your normal tabs, so sites can still see what they already stored on the device.
- Three-dot menu: find in page, share, desktop site, dark theme.
- Dark theme follows the system or can be forced.

## Build

Needs a JDK 17 and an Android SDK with build-tools 34 and platform 34. No Gradle, no third-party libraries:

```bash
./build.sh
```

It compiles resources with aapt2, Java with javac, dexes with d8 and signs with `apksigner`. The signing key is expected at `../keystore.jks` (alias `shokr`); keep the same key for future builds so updates install over the old app.

The full source is in `shokr-browser-src.zip` in this repository, and in the release assets.
