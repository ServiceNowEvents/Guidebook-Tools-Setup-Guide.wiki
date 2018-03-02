# Markdownlint

To help with your Markdown formatting, install the markdownlint extension in VS Code. Click the square icon at the bottom of the left side to get to the extensions. Type "markdownlint" in the text box, and then click install. You will have to click "Reload" in order for your current window to get this. It will then show you places where you might have errors to look at. Hovering over the green squiggles will show what Markdownlint is complaining about.

![Install Markdownlint](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/mdlint-extension.png)

You probably want to turn off a few rules that our convention violates. Create a file named .markdownlint.json in the root of your project, the same level as your guidebook.md file. Inside the file add this:

```javascript
{
    "MD013": false,
    "MD024": false,
    "MD025": false
}
```

Any rule can be turned on or off by adding it to this file with a value of "true" or "false".

# Syncing 

In order to move your changes to GitHub and/or pull them down, you will use the Git Sync function of VS Code. In the Source Control section (3rd icon from the top on the left hand side), click the three dot menu, then choose **Sync**.

![Animated Gif of Sync](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/SyncGitHub.gif)
