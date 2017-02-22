So you want to do some manual functional testing but, you have no config.json? What the heck does that even mean anyway? Don't fret, it will all be fine. Just follow the steps below, and btw. Thank you for testing!

There are a couple of flows we need to test to ensure that this add-on is all it can, and should be. Let us start with the most simple, to give you a feel for how this all works.

With the [add-on installed](https://github.com/mozilla/all-aboard/wiki/Installing-a-XPI), copy and paste the following URL into your browser's address bar:
https://www.mozilla.org/en-US/firefox/51.0/firstrun/

> Note: As soon as the browser opens, before doing any testing, open a new tab and type `about:config` in the address bar. Click "I accept the risk", and paste the following string into the search field `browser.newtab.preload`. Double click on the preference noting that it changes from `true` to `false`. If you do not uninstall and reinstall either the XPI or Funnelcake, you should only need to perform these steps the first time your open the browser, as the preference should persist between sessions.

## What To Test

* [Firstrun - Opt-out](https://github.com/mozilla/all-aboard/wiki/Testing--firstrun,-opt-out-flow)
* [Firstrun](https://github.com/mozilla/all-aboard/wiki/%5BXPI-or-Funnelcake%5D-Testing-firstrun)
* [Notifications](https://github.com/mozilla/all-aboard/wiki/%5BXPI-or-Funnelcake%5D-Testing-Notifications)
* [Values Flow](https://github.com/mozilla/all-aboard/wiki/%5BXPI-or-Funnelcake%5D-Testing-the-Values-Flow)
* [Utility Flow](https://github.com/mozilla/all-aboard/wiki/%5BXPI-or-Funnelcake%5D-Testing-the-Utility-Flow)