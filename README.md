# Classic Connected Tabs for Firefox

A compact, square Firefox browser-chrome style inspired by the pre-Proton tab layout. Horizontal tabs touch one another, and the selected tab uses the toolbar background so it appears connected to the toolbar below. The tab and toolbar separators are removed.

This is a `userChrome.css` customization, not a Firefox Add-ons theme. Standard static themes change browser colors and images; they cannot change tab geometry. Firefox's theme manifest documents the supported color and image properties: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/theme

## Install

1. In Firefox, open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Set `layout.css.color-mix.enabled` to `true` if it is not already enabled.
3. Open `about:support`, find **Profile Folder**, and open it.
4. Create a `chrome` folder if needed. Put this file in it as `userChrome.css`. If you already have a `userChrome.css`, back it up and append this file's contents to the end so the rules take precedence.
5. Restart Firefox.

The upstream base style recommends loading `compact_proton.css` first for the closest match, but says it is not strictly required. This package includes its own compact geometry overrides and does not bundle that optional stylesheet.

The stylesheet is designed for Firefox 162 and later, with horizontal tabs. Firefox changes its internal UI selectors over time, so future versions may need updates. The rules only change Firefox's browser interface; they do not affect website pages.

## Source and license

The tab-connection base is adapted from [MrOtherGuy's `non_floating_sharp_tabs.css`](https://github.com/MrOtherGuy/firefox-csshacks/blob/master/chrome/non_floating_sharp_tabs.css), available under the Mozilla Public License 2.0. This package adds square compact chrome and removes the tab and navigation-bar divider lines.

See [LICENSE](LICENSE).

## Optional dark palette

`dark-palette.css` makes the active tab and navigation toolbar a little lighter (`#393842`) and the tab strip/frame a little darker (`#18171E`). To use it, append its contents after the connected-tabs rules in your `userChrome.css`. It only applies to dark browser themes.
