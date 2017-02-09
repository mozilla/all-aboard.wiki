So you want to do some manual functional testing but, you have no config.json? What the heck does that even mean anyway? Don't fret, it will all be fine. Just follow the steps below, and btw. Thank you for testing!

There are a couple of flows we need to test to ensure that this add-on is all it can and should be. Let us start with the most simple, to give you a feel for how this all works.

With the add-on installed, copy and paste the following URL into your browser's address browser:
https://www.mozilla.org/en-US/firefox/46.0/firstrun/

## First Run [Opt-out]

Once the page loads:

1. Ensure that the page title reads “Welcome to Firefox”
2. Ensure that there is a sub-heading that reads "Answer a couple of questions to get set up."
3. Ensure that the question dialog is shown
4. Ensure that there is a “No thanks” link option to opt-out below the dialog.
5. Clicking the “No thanks” link, should open about:home and end the experience.
