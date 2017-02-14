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

## First Run [Opt-out]

Once the page loads:

1. Ensure that the page title reads “Welcome to Firefox”
2. Ensure that there is a sub-heading that reads "Answer a couple of questions to get set up."
3. Ensure that the question dialog is shown
4. Ensure that there is a “No thanks” link option to opt-out below the dialog.
5. Clicking the “No thanks” link, should open about:home and end the experience.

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
14. After a few seconds, the light bulb icon in the chrome should light up
15. Also ensure that a system(toaster) notification is displayed.

## Three Notifications

Complete all steps under First Run, then:

1. After having received the first notification, do not interact with either the chrome icon, nor the notification dialog.
2. Ensure that the icon used in the dialog is a light bulb with a 1 inside a little green box.
3. There should be a total of three notifications
4. After the third notification, wait to ensure that a fourth is not triggered.

## Values Flow

Complete all steps under First Run**(be sure to select the answer “Do good”)**, then:

1. Once you receive the first notification, click on either the chrome icon or, the notification dialog. (Note: As you interact with follow on notifications, alternate between clicking the chrome icon, and clicking the notification dialog)
2. Ensure that the copy of the toaster notification reads as follows: "Firefox is made for people, not profit."
3. Click on either the chrome icon or, the notification dialog. (Note: As you interact with follow on notifications, alternate between clicking the chrome icon, and clicking the notification dialog)
4. The sidebar should open and present the user with the following question: **Who stands behind Firefox?**
5. Select any of the possible answers or neither, and click the "Show Answer" button.
6. Confirm that the correct radio button is selected, and that the copy is bold.
7. Ensure that the "Show Answer" button is hidden.
8. Confirm that secondary copy is displayed.
9. Click on the "Learn more" link.
10. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/internet-health/
11. Confirm that the user has been awarded the first star.
12. Also, confirm that the copy "Look for more info tomorrow" is now visible below the stars.
13. After completing the above, wait for the next notification
14. Ensure that the light bulb in the chrome light up
15. Confirm that the notification copy reads "Firefox keeps you in control online."
16. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
17. The sidebar should open and present the user with the following question: **Why does Mozilla care about privacy?**
18. Select any of the possible answers or neither, and click the "Show Answer" button.
19. Confirm that the correct radio button is selected, and that the copy is bold.
20. Ensure that the "Show Answer" button is hidden.
21. Confirm that secondary copy is displayed.
22. Click the "Learn how to keep what’s personal private." link
23. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/firefox/private-browsing/
24. Confirm that the user has been awarded the second star.
25. Also, confirm that the copy "Look for more info tomorrow" is now visible below the stars.
26. After completing the above, wait for the next notification.
27. Ensure that the light bulb in the chrome light up
28. Confirm that the notification copy reads "Firefox relies on a healthy Internet."
29. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
30. The sidebar should open and present the user with the following question: **What keeps the Internet healthy?**
31. Select any of the possible answers or neither, and click the "Show Answer" button.
32. Confirm that the correct radio button is selected, and that the copy is bold.
33. Ensure that the "Show Answer" button is hidden.
34. Confirm that secondary copy is displayed.
35. Click on the "See what Mozilla is doing to measure and improve Internet health." link.
36. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/internet-health/ 
37. Confirm that the user has been awarded the third star.
38. Also, confirm that the copy "Look for more info tomorrow" is now visible below the stars.
39. After completing the above, wait for the next notification.
40. Ensure that the light bulb in the chrome light up
41. Confirm that the notification copy reads "Firefox is the only independent browser."
42. Trigger the sidebar by interacting with either the chrome icon or the notification dialog.
43. The sidebar should open and present the user with the following question: **What gets Mozilla out of bed in the morning?**
44. Select any of the possible answers or neither, and click the "Show Answer" button.
45. Confirm that the correct radio button is selected, and that the copy is bold.
46. Ensure that the "Show Answer" button is hidden.
47. Confirm that secondary copy is displayed.
48. Click on the "Stay informed" link.
49. Clicking the link should open a new tab and load the the following url: https://www.mozilla.org/en-US/#newsletter-subscribe 
50. Also, confirm that the user has been awarded the fourth and final star.
51. After completing this sidebar there should be no further notifications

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
