If you followed and successfully completed the [installation instruction for installing JPM, and the other dependencies](https://github.com/mozilla/all-aboard/wiki/Installing-JPM-and-Other-Dependencies), you should now have the command prompt opened to `cd c:\testing\all-aboard-all-aboard-1-6`, and be ready to start testing.

Let's get right to it.

To start a test session, simply copy, paste and run the following command from the root of the All Aboard folder:

```
jpm run -b "C:\Program Files (x86)\Firefox Developer Edition\firefox.exe" --binary-args www.mozilla.org/en-US/firefox/46.0/firstrun/
```

> NOTE: The above, as most of the rest of the documentation, is Windows specific for now.

The above will build a XPI, create a new Firefox profile, open the browser, and load the firstrun page. All you have to do is, choose a scenario below, and test away.

One thing to note. Once you have completed a specific test scenario, press `ctrl+c` to close the browser and end the test session. When you are ready to test the next scenario, simply run the above command again.

> Note: As soon as the browser opens, before doing any testing, open a new tab and type `about:config` in the address bar. Click "I accept the risk", and paste the following string into the search field `browser.newtab.preload`. Double click on the preference noting that it changes from `true` to `false`. You need to perform these steps each time you close and restart the browser.

## What To Test

* [Firstrun - Opt-out](https://github.com/mozilla/all-aboard/wiki/Testing--firstrun,-opt-out-flow)
* [Firstrun](https://github.com/mozilla/all-aboard/wiki/%5BJPM%5D-Testing--firstrun)
* [Notifications](https://github.com/mozilla/all-aboard/wiki/Notifications)
* [Values Flow](https://github.com/mozilla/all-aboard/wiki/Values-Flow)

## Utility Flow

Complete all steps under First Run**(be sure to select the answer “Do it yourself”)**, then:

1. Once you receive the first notification, click on either the chrome icon or, the notification dialog. (Note: As you interact with follow on notifications, alternate between clicking the chrome icon, and clicking the notification dialog)
2. Ensure that the copy of the toaster notification reads as follows: "Search how you want with Firefox."
3. Once you receive the first notification, click on either the chrome icon or, the notification dialog. (Note: As you interact with follow on notifications, alternate between clicking the chrome icon, and clicking the notification dialog)
4. The sidebar should open and present the user with content with the following heading: **Don’t settle when searching**
5. Click on the "Try it now" button.
6. This should activate the search field in the browser, and also show the associated drop down displaying the various search provider options.
7. Close the sidebar or, wait for it to auto close.
8. Confirm that the active/highlighted search field and drop down, is closed as well.
9. Confirm that the user has been awarded the first star.
10. Also, confirm that the copy "Look for another tip tomorrow" is now visible below the stars.
13. After completing the above,wait for the next notification.
14. Ensure that the light bulb in the chrome light up
15. Confirm that the notification copy reads "Browse privately with Firefox."
16. Trigger the sidebar by interacting with either the chrome icon or, the notification dialog.
17. The sidebar should open and present the user with content with the following heading: **Outfox the trackers**
18. Click the "Try Private Browsing" button.
19. This should open the top-right, hamburger menu with the Private Browsing icon highlighted.
20. Close the sidebar or, wait for it to auto close.
21. Confirm that the expanded menu, is also closed.
22. Confirm that the user has been awarded the second star.
23. Also, confirm that the copy "Look for another tip tomorrow" is now visible below the stars.
26. After completing the above, wait for the next notification.
27. Ensure that the light bulb in the chrome light up
28. Confirm that the notification copy is "Take Firefox with you."
29. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
30. The sidebar should open and present the user with content with the following heading: **Put the fox in your pocket**
31. Confirm that the user has been automatically awarded the third star.
32. Also, confirm that the copy "Look for another tip tomorrow" is now visible below the stars.
33. Click on the Play store button.
34. Ensure that a new tab is opened and the Firefox play store page is loaded.
35. Close the tab.
36. Click on the Apple store button.
37. Ensure that a new tab is opened and the Firefox app store page is loaded.
31. After completing the above, wait for the next notification.
32. Ensure that the light bulb in the chrome light up
33. Confirm that the notification copy is "Make your Firefox your own."
34. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
35. The sidebar should open and present the user with content with the following heading: **Make it your own**
36. Click on the "Try Add-ons" button.
37. Ensure that a new tab opens and loads the [AMO](https://addons.mozilla.org/firefox/) website.
38. Also, confirm that the user has been awarded the fourth and final star.
39. After completing this sidebar there should be no further notifications.
