With the integrated script engine, you can create a bot using the [C# programming language](https://en.wikibooks.org/wiki/C_Sharp_Programming) and execute it right away.
You won't have to worry much about syntax even if you are new to C# since the editor helps you with that too, as you will see below.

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
In case the script contains invalid syntax, the editor will underline the offending portion of the script and display a description of the error in a tooltip. In addition, a list with all C# errors and warnings is displayed in the "static diagnostic" section, each with a link which brings you right to the relevant location.

![recommendations](image/IDE.staticerror.png)

## debugging tools ##
### current statement ###
The next statement to be executed is highlighted in the editor when the script is running or pausing. The statement is also displayed together with a clickable link in the "current / last run"->"current state" section.
### single stepping ###
when the script is paused you can use the "step" button to let the script execute statement by statement.

![single stepping through script](image/IDE.singlestep.gif)

### breakpoints ###
Using breakpoints, you can instruct the script engine to pause execution once it reaches a particular statement. This works without modifying the script code and can be done while the script is running or pausing.

To set a breakpoint on a statement, click on the editor margin right of the corresponding line number. A red circle will then appear to indicate that the breakpoint is enabled. Click on a enabled breakpoint to disable it.

When the script is about to execute a statement with breakpoint enabled, it will pause execution and create a log entry for this event. 

![setting a breakpoint](image/IDE.breakpoint.gif)