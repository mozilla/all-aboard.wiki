So you want to do some manual functional testing but, you have no config.json? What the heck does that even mean anyway? Don't fret, it will all be fine. Just follow the steps below, and btw. Thank you for testing!

There are a couple of flows we need to test to ensure that this add-on is all it can, and should be. Let us start with the most simple, to give you a feel for how this all works.

With the add-on installed, copy and paste the following URL into your browser's address browser:
https://www.mozilla.org/en-US/firefox/46.0/firstrun/

> Note: As soon as the browser opens, before doing any testing, open a new tab and type `about:config` in the address bar. Click "I accept the risk", and paste the following string into the search field `browser.newtab.preload`. Double click on the preference noting that it changes from `true` to `false`. You need to perform these steps each time you close and restart the browser.

## First Run [Opt-out]

Once the page loads:

1. Ensure that the page title reads “Welcome to Firefox”
2. Ensure that there is a sub-heading that reads "Answer a couple of questions to get set up."
3. Ensure that the question dialog is shown
4. Ensure that there is a “No thanks” link option to opt-out below the dialog.
5. Clicking the “No thanks” link, should open about:home and end the experience.

After completing the above steps, you will have to [reinstall the add-on](https://github.com/mozilla/all-aboard/wiki/Reinstalling-The-Add-On-From-A-XPI) to wipe it's current state and start over.

## First Run

Once the page loads:

1. Ensure that the page title reads "Welcome to Firefox"
2. Ensure that there is a sub-heading that reads "Answer a couple of questions to get set up."
2. Ensure that the question dialog is shown
3. Ensure that there is a "No thanks" link option to opt-out below the dialog.
4. Select either of the first two options
5. Confirm that the "No thanks" link is no longer present.
6. Select either of the answers to the second question.
7. Click the "Go!" button.
8. Ensure that the page title now reads "Take your Web with you"
9. Ensure that the subheading "Get your passwords, bookmarks and history on the go." is visible.
10. Confirm that the FxA sign-up form is loaded and not the sign-in form.
11. Confirm that there is a "No thanks" link below the FxA sign-up form.
12. [Adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be two hours into the future.
13. Once you have completed the previous step, opened the browser, and ~60 seconds have elapsed, ensure that:
14. the light bulb icon in the chrome "lights up"
15. A system(toaster) notification is displayed.

## Three Notifications

Complete all steps under First Run, then:

1. After having received the first notification, do not interact with either the chrome icon, nor the notification dialog.
2. Ensure that the icon used in the dialog is a light bulb with a 1 inside a little green box.
3. There should be a total of three notifications
4. After the third notification, wait to ensure that a fourth is not triggered.

## Values Flow

Complete all steps under First Run**(be sure to select the answer “Do good”)**, then:

1. After completing firstrun, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be two hours into the future.
2. Once you have completed the previous step, opened the browser, and ~60 seconds have elapsed, ensure that:
3. You receive the first notification.
4. Ensure that the copy of the toaster notification reads as follows: "Firefox is made for people, not profit."
5. Click on either the chrome icon or, the notification dialog. (Note: As you interact with follow on notifications, alternate between clicking the chrome icon, and clicking the notification dialog)
6. The sidebar should open and present the user with the following question: **Who stands behind Firefox?**
7. Select any of the possible answers or neither, and click the "Show Answer" button.
8. Confirm that the correct radio button is selected, and that the copy is bold.
9. Ensure that the "Show Answer" button is hidden.
10. Confirm that secondary copy is displayed.
11. Click on the "Learn more" link.
12. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/internet-health/
13. Confirm that the user has been awarded the first star.
14. Also, confirm that the copy "Look for more info tomorrow" is now visible below the stars.
15. After completing the above, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be 24 hours into the future.
16. Once the browser has restarted and, ~60 seconds have elapsed
17. Ensure that the next notification is triggered.
18. Ensure that the light bulb in the chrome light up
19. Confirm that the notification copy reads "Firefox keeps you in control online."
20. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
21. The sidebar should open and present the user with the following question: **Why does Mozilla care about privacy?**
22. Select any of the possible answers or neither, and click the "Show Answer" button.
23. Confirm that the correct radio button is selected, and that the copy is bold.
24. Ensure that the "Show Answer" button is hidden.
25. Confirm that secondary copy is displayed.
26. Click the "Learn how to keep what’s personal private." link
27. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/firefox/private-browsing/
28. Confirm that the user has been awarded the second star.
29. Also, confirm that the copy "Look for more info tomorrow" is now visible below the stars.
30. After completing the above, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be 24 hours into the future.
31. Once the browser has restarted and, ~60 seconds have elapsed
32. Ensure that the next notification is triggered.
33. Ensure that the light bulb in the chrome light up
34. Confirm that the notification copy reads "Firefox relies on a healthy Internet."
35. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
36. The sidebar should open and present the user with the following question: **What keeps the Internet healthy?**
37. Select any of the possible answers or neither, and click the "Show Answer" button.
38. Confirm that the correct radio button is selected, and that the copy is bold.
39. Ensure that the "Show Answer" button is hidden.
40. Confirm that secondary copy is displayed.
41. Click on the "See what Mozilla is doing to measure and improve Internet health." link.
42. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/en-US/internet-health/ 
43. Confirm that the user has been awarded the third star.
44. Also, confirm that the copy "Look for more info tomorrow" is now visible below the stars.
45. After completing the above, [adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be 24 hours into the future.
46. Once the browser has restarted and, ~60 seconds have elapsed
47. Ensure that the next notification is triggered.
48. Ensure that the light bulb in the chrome light up
49. Confirm that the notification copy reads "Firefox is the only independent browser."
50. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
51. The sidebar should open and present the user with the following question: **What gets Mozilla out of bed in the morning?**
52. Select any of the possible answers or neither, and click the "Show Answer" button.
53. Confirm that the correct radio button is selected, and that the copy is bold.
54. Ensure that the "Show Answer" button is hidden.
55. Confirm that secondary copy is displayed.
56. Click on the "Stay informed" link.
57. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/en-US/#newsletter-subscribe 
58. Also, confirm that the user has been awarded the fourth and final star.
59. After completing this sidebar there should be no further notifications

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
