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

## Utility Flow

Complete all steps under First Run**(be sure to select the answer “Do it yourself”)**, then:

1. After completing firstrun, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be two hours into the future.
2. Once you have completed the previous step, opened the browser, and ~60 seconds have elapsed, ensure that:
3. You receive the first notification.
4. Ensure that the copy of the toaster notification reads as follows: "Search how you want with Firefox."
5. Once you receive the first notification, click on either the chrome icon or, the notification dialog. (Note: As you interact with follow on notifications, alternate between clicking the chrome icon, and clicking the notification dialog)
6. The sidebar should open and present the user with content with the following heading: **Don’t settle when searching**
7. Click on the "Try it now" button.
8. This should activate the search field in the browser, and also show the associated drop down displaying the various search provider options.
9. Close the sidebar or, wait for it to auto close.
10. Confirm that the active/highlighted search field and drop down, is closed as well.
11. Confirm that the user has been awarded the first star.
12. Also, confirm that the copy "Look for another tip tomorrow" is now visible below the stars.
13. After completing the above, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be 24 hours into the future.
14. Once the browser has restarted and, ~60 seconds have elapsed
15. Ensure that the next notification is triggered.
16. Ensure that the light bulb in the chrome light up
17. Confirm that the notification copy reads "Browse privately with Firefox."
18. Trigger the sidebar by interacting with either the chrome icon or, the notification dialog.
19. The sidebar should open and present the user with content with the following heading: **Outfox the trackers**
20. Click the "Try Private Browsing" button.
21. This should open the top-right, hamburger menu with the Private Browsing icon highlighted.
22. Close the sidebar or, wait for it to auto close.
23. Confirm that the expanded menu, is also closed.
24. Confirm that the user has been awarded the second star.
25. Also, confirm that the copy "Look for another tip tomorrow" is now visible below the stars.
26. After completing the above, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be 24 hours into the future.
27. Once the browser has restarted and, ~60 seconds have elapsed
28. Ensure that the next notification is triggered.
29. Ensure that the light bulb in the chrome light up
30. Confirm that the notification copy is "Take Firefox with you."
31. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
32. The sidebar should open and present the user with content with the following heading: **Put the fox in your pocket**
24. Confirm that the user has been automatically awarded the third star.
25. Also, confirm that the copy "Look for another tip tomorrow" is now visible below the stars.
26. Click on the Play store button.
27. Ensure that a new tab is opened and the Firefox play store page is loaded.
28. Close the tab.
29. Click on the Apple store button.
30. Ensure that a new tab is opened and the Firefox app store page is loaded.
31. After completing the above, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be 24 hours into the future.
32. Once the browser has restarted and, ~60 seconds have elapsed
33. Ensure that the next notification is triggered.
34. Ensure that the light bulb in the chrome light up
35. Confirm that the notification copy is "Make your Firefox your own."
36. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
37. The sidebar should open and present the user with content with the following heading: **Make it your own**
38. Click on the "Try Add-ons" button.
39. Ensure that a new tab opens and loads the [AMO](https://addons.mozilla.org/firefox/) website.
40. Also, confirm that the user has been awarded the fourth and final star.
41. After completing this sidebar there should be no further notifications.
