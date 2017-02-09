One of the ways you can assist in the functional testing of the All Aboard add-on, is by installing a compiled version of the add-on, also known as a XPI.

1. [Download the XPI](https://github.com/mozilla/all-aboard/releases/download/v1.6.0/all-aboard-v1-6-1.6.0.xpi)
2. Ensure that you have the latest version of [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) installed.
3. Open up the browser.
4. In the address bar type `about:config`
5. If prompted, click the button stating that you will be a good boy/girl 😄 
6. On the resulting page, in the search field, type `xpinstall.signatures.required`
7. Double click on the entry and it's value should change to false.

Now we are ready to install the XPI

1. Locate the XPI file you downloaded.
2. With developer edition running, simply drag and drop the XPI onto the browser window
3. You will be prompted to install the add-on. Click on install.
4. The browser should confirm that the add-on is successfully installed.

And now, the real testing begins. Are you ready grasshopper? [Then proceed](https://github.com/mozilla/all-aboard/wiki/Manual-Functional-Testing-With-A-XPI-or-Funnelcake).