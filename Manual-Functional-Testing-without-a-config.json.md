So you want to do some manual functional testing but, you have no config.json? What the heck does that even mean anyway? Don't fret, it will all be fine. Just follow the steps below, and btw. Thank you for testing!

There are a couple of flows we need to test to ensure that this add-on is all it can, and should be. Let us start with the most simple, to give you a feel for how this all works.

With the add-on installed, copy and paste the following URL into your browser's address browser:
https://www.mozilla.org/en-US/firefox/46.0/firstrun/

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
12. [Adjust your system clock](https://github.com/mozilla/all-aboard/wiki/Adjust-your-system-clock) to be two hours in the future.
13. Once you have completed the previous step, opened the browser, and ~60 seconds have elapsed, ensure that:
14. the light bulb icon in the chrome "lights up"
15. A system(toaster) notification is displayed.

## Three Notifications

Complete all steps under First Run, then:

1. After having received the first notification, do not interact with either the chrome icon, nor the notification dialog.
2. Ensure that the icon used in the dialog is the Firefox logo
3. There should be a total of three notifications
4. After the third notification, wait to ensure that a fourth is not triggered.
