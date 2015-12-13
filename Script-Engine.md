With the integrated script engine, you can create a bot using the [C# programming language](https://en.wikibooks.org/wiki/C_Sharp_Programming) and execute it right away.

# Features #
* **[coding tools](#coding-tools)**: the script editor highlights syntax errors as you type and displays a list of commands available in the current context.
* **[debugging tools](#debugging-tools)**: when running a script, the IDE shows you the currently executed statement at any time and lets you execute the script statement by statement to help you track down problems.
* **[[API Explorer|Bot API]]**: the API Explorer makes it easy to explore eve online memory contents to find exactly the data you need for your script. (The API commands available in the script engine are described on the [[Bot API|Bot API]] page.)

## coding tools ##
### recommendations and auto-completions ###
Press CTRL+SPACE anywhere in the script to display a list of symbols available in the current context. The recommendations not only contain API commands but also variables and functions which have been declared in your own  script.
Insert the item currently selected in the list into the script by pressing TAB to save [keystrokes](http://keysleft.com).
You can filter the recommendation list by entering parts of a symbols name or just its uppercase letters.

![recommendations](image/IDE.recommend.gif)

### assistance with c# syntax ###
In case the script contains syntax errors, the editor will underline the offending portion of the script and display a description of the error in a tooltip. In addition, a list with all C# errors and warnings is displayed in the "static diagnostic" section.

![recommendations](image/IDE.staticerror.png)

## debugging tools ##
The next statement to be executed is highlighted in the editor when the script is running or pausing. The statement is also displayed together with a clickable link in the "current / last run"->"current state" section.
Pause the script using the "pause" button and advance through the script step by step with the "step" button.

![single stepping through script](image/IDE.singlestep.gif)

