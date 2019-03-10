Debugging extensions can be a great learning experience.

## Debugging issues with sites:

If you're having issues with a specific website, you may be able to identify the errors caused by Chameleon by opening the Developer Console (CTRL/COMMAND+SHIFT+K). Please paste or screenshot the relevant errors (the messages in red, example below) if you're creating an issue.

![image](https://user-images.githubusercontent.com/14242625/54090537-90a74400-434b-11e9-87cc-f3f88a716559.png)

## Debugging issues with Chameleon:

1. Download the source code from the repository page or by cloning the repo. You can also visit this [link](https://github.com/sereneblue/chameleon/archive/master.zip). Extract this contents of this file to a folder.
2. Visit `about:debugging#addons` in Firefox.
3. Click the checkbox next to `Enable add-on debugging`
4. Click `Load Temporary Addon` and select the `manifest.json` file in the `src` directory of the extracted folder.

You can now make edits to the code and view the changes after clicking reload.

![image](https://user-images.githubusercontent.com/14242625/54090666-e0d2d600-434c-11e9-8634-7a78fa007dcd.png)

Click debug and reload the addon. If there are any errors from `background.js`, you may have found a bug! You can also view errors in the popup window by clicking the icon in the toolbar and viewing the debug console for any new errors.

Please open an issue if you've found something or feel free to submit a pull request.