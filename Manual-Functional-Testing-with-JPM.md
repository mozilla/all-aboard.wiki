If you followed and successfully completed the [installation instruction for installing JPM, and the other dependencies](https://github.com/mozilla/all-aboard/wiki/Installing-JPM-and-Other-Dependencies), you should now have the command prompt opened to `cd c:\testing\all-aboard-all-aboard-1-6`, and be ready to start testing.

Let's get right to it.

To start a test session, simply copy, paste and run the following command from the root of the All Aboard folder:

```
jpm run -b "C:\Program Files (x86)\Firefox Developer Edition\firefox.exe" --binary-args www.mozilla.org/en-US/firefox/46.0/firstrun/
```

> NOTE: The above, as most of the rest of the documentation, is Windows specific for now.

The above will build a XPI, create a new Firefox profile, open the browser, and load the firstrun page. All you have to do is, choose a scenario below, and test away.

One thing to note. Once you have completed a specific test scenario, press `ctrl+c` to close the browser and end the test session. When you are ready to test the next scenario, simply run the above `jpm` command again.

> Note: As soon as the browser opens, before doing any testing, open a new tab and type `about:config` in the address bar. Click "I accept the risk", and paste the following string into the search field `browser.newtab.preload`. Double click on the preference noting that it changes from `true` to `false`. You need to perform these steps each time you close and restart the browser.

## What To Test

* [Firstrun - Opt-out](https://github.com/mozilla/all-aboard/wiki/Testing--firstrun,-opt-out-flow)
* [Firstrun](https://github.com/mozilla/all-aboard/wiki/%5BJPM%5D-Testing--firstrun)
* [Notifications](https://github.com/mozilla/all-aboard/wiki/Notifications)
* [Values Flow](https://github.com/mozilla/all-aboard/wiki/Values-Flow)
* [Utility Flow](https://github.com/mozilla/all-aboard/wiki/Utility-Flow)