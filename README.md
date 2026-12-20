# Shokr Browser

A Chrome-style browser for Android, built on the system WebView. No engine of its own: it drives Android's WebView, so it stays small (about 100 KB) and uses the WebView your phone already keeps up to date.

**Install:** download `shokr-browser-1.2.apk` from [Releases](https://github.com/ahmedshokr2/shokr-browser/releases/latest) and open it on the phone. Android will ask you to allow installing from this source.

> **Upgrading from 1.1:** 1.2 is signed with a new key, so Android will refuse to install it over 1.1. Uninstall 1.1 first, then install 1.2. Bookmarks, history and open tabs live in the app's storage and are lost with the uninstall.

## What it does

- Multiple tabs, a tab switcher, and a new-tab page with shortcuts. A tab keeps its page loaded when you switch away and back.
- Address bar that doubles as Google search.
- Back, forward, reload, home, and a page progress bar.
- Bookmarks and history, stored on the device in SQLite.
- Downloads list (files go to the phone's Downloads folder).
- Private tabs: pages opened there are not added to history, form data is not saved, and cookies are blocked while the tab is open. It is not an isolated session: private tabs run on the same profile as your normal tabs, so sites can still see what they already stored on the device.
- Three-dot menu: find in page, translate to Arabic, share, desktop site, dark theme.
- Fullscreen video: the player fills the screen with the address bar and the bottom bar hidden, taps go to the video, the screen stays on, and rotation keeps it fullscreen. Pressing back leaves fullscreen instead of leaving the page.
- Popups (`window.open`, `target=_blank`) open as a normal tab, which some video players need.

## Translate

There is no translator inside a WebView, so "Translate to Arabic" does not translate the page in place. It reloads the page through Google's `translate.goog` proxy, which serves the same page already translated into Arabic, and the address bar shows the proxy address. Choosing "Show original page" goes back to the real address.

What this means in practice:

- It works on pages that are ordinary HTML: news sites, blogs, articles, Wikipedia. Tested and translating: bbc.com, edition.cnn.com, theguardian.com, en.wikipedia.org, youm7.com, aljazeera.net.
- It does not work on sites that build the page almost entirely in JavaScript: youtube.com and github.com come back essentially untranslated. Sites behind a login, or that block the proxy, also fail or show an error page.
- Because the page is served from `translate.goog`, links, cookies and logins on that page belong to the proxy, not to the site. For anything where you are signed in, use "Show original page" and translate the specific text instead.
- The menu item is greyed out on the new-tab page and other local pages, which have nothing to translate.

## Build

Needs a JDK 17 and an Android SDK with build-tools 34 and platform 34. No Gradle, no third-party libraries:

```bash
./build.sh
```

It compiles resources with aapt2, Java with javac, dexes with d8 and signs with `apksigner`. The signing key is expected at `../keystore.jks` (alias `shokr`); keep the same key for future builds so updates install over the old app. 1.2 was signed with a newly generated key because the 1.1 key was not available, which is why 1.2 does not install over 1.1.

The full source is in `shokr-browser-src.zip` in this repository.
