So, you want to JPM your own XPI? Well, alrighty then.

Below follow the steps you need to get all of the dependencies set-up in order to test the add-on using `jpm`. A lot of the instructions are cross platform applicable but, as mentioned in other areas, we are focused on testing on the Windows platform and so, the steps below will be Windows focused.

## Install Firefox Dev Edition

Ensure that you have the latest version of [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) installed.

## Install Nodejs

It used to be quite the thing to get Nodejs up and running on Windows but, thankfully nowadays, it is drop dead easy. Simply head over to the [Nodejs website](https://nodejs.org/), download the installer, run it, and you are good to go.

> NOTE: At the time of writing, `jpm` does not play nicely with versions of Nodejs greater than 6.x so, I would suggest that for the purposes of testing, download version 6.9.5

Once you have Nodejs installed, we can move on to installing JPM.

## Install JPM

JPM, or Jetpack Manager, is a tool for developing, testing and packaging SDK based add-ons. Although you really do not need to know any more than that, feel free to [look over the Github repo to learn more](https://github.com/mozilla-jetpack/jpm/).

To install JPM, open a [command prompt(probably best to run this as administrator)](http://www.intowindows.com/command-prompt-as-administrator-in-windows-10/) and type the following:

```
npm install -g jpm
```

Pressing enter should cause NPM(Node Package Manager) to jump into action and start downloading, compiling and configuring all the things you need to use JPM. When it is done, you can test that everything worked, by typing:

```
jpm -v
```

If all went well, this should print out some version information on the command line. At the time of writing, it is probably going to be `1.3.0`. Great, now we just need to get the code, and we are of to the races.

## Getting the All Aboard code

If you are comfortable using Git, or have installed the [Git for Windows](https://git-for-windows.github.io/) graphical user interface, you can find the [repository information here](https://github.com/mozilla/all-aboard/).

If you are not comfortable with the above, no problem, simply follow the steps below to download a copy of the code to your machine.

1. Head to [https://github.com/mozilla/all-aboard/](https://github.com/mozilla/all-aboard/) [If you are testing the 1.6 release, [use this link](https://github.com/mozilla/all-aboard/tree/all-aboard-1-6).]
2. Click on the green "Clone or Download" button.
3. Click on "Download ZIP"
4. Once the download has completed, you should have a file called `all-aboard-all-aboard-1-6.zip` on your local machine.
5. Go to it's location, and move it to a folder closer to the root of your computer. Maybe something like, `C:\testing`
6. Paste the ZIP file there, right click the file, and select "Extract All"
7. Inside the `testing` folder from step 5, you should now have a new folder called `all-aboard-all-aboard-1-6`
8. While you are downloading and unzipping things, [download the config.json file](https://gist.github.com/schalkneethling/3c12fee85b60be964940c5ee20f4337e/archive/6a4484f4133e0f7f3e05e6221ec005e93e538057.zip) you will need a little later.
9. Once the above completes, unzip it as you did above.
10. Next copy the config.json file that will be inside the extracted folder, and paste it at the root of `c:\testing\all-aboard-all-aboard-1-6`
11. Open the command prompt utility from before and type: `cd c:\testing\all-aboard-all-aboard-1-6`
12. You are now at the root of the project folder, and are [ready to move on to testing](https://github.com/mozilla/all-aboard/wiki/Manual-Functional-Testing-with-JPM).