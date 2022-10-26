# This has a full help menue with all the apps that come with the OS and how to use them
# Version controle for app developers
## Full releace
All apps must use a version controle that works like this. `0.0.0`
or `major`.`minor`.`bugfix` and 
## beta
if the app is in beta the version it must looks like this `0.0.0` or 0.`major`.`minor/bugfix`, or this `beta.0.0.0` `beta`.`major`.`minor`.`bug_fix` 1st number is always 0 for a beta unless using the `beta.0.0.0` also apps can not be all 0 and must have atleast one number grater then 0 wrong 0.0.0 1.0.0 right 0.0.1 0.1.0 beta.1.5.6
Beta.0.0.0 are used if your making a beta for a new full releace version. like releace 1.8 is out and beta.1.9 is in beta.
## alpha / prereleace
Alpha versions work difrent. and must be displaed like this. `alpha.000` alpha`version`or `alpha.0.0` `alpha`.`major`.`minor` or `alpha.00.00.00` or `alpha.00.00.0000`, they are both date onse `alpha`.`DD`.`MM`.`YY` or `YYYY` Alpha version are the only version that can have full 0 eg alpha.00.
## The order of develoment
non public releace -> alpha (Excclusive group in the public can vew) -> Public beta (A full test in the real world anyone can test or join to a list to try and test ) -> Full releace ( Fully releaced )

# list of apps
type

# Type
* is where you type text
> is a pramater you can add to a command. you must inclued > in the command
## Commands
### add
`add *` adds text eg `add this is text on my note pad`
`add > r` alows you to add multiple lines of text untill you type stop.
`add > line *` will add text to a pasific line. eg `add > 4 this is on line 4`
### remove
`remove` Removes the last iterm
`remove > line` removes a specified line eg `remove > 5`
`remove > all` removes evrything 
### clear
Removes evrything on the command line not in the document.
### exit
Exits the document. if you have unsaved changes it will tell you and alow you to go back to save them befor exiting
### help
Shows a help menue
### save
will save all changes made
### undo
will undo all actions since last save ( you can not undo a undo )
### about
Will show you an about menue with version its running.
## About
v 1.0.0. Type is a simple text editor to make simple notes.
## Updates 
### v 1.0.0
Added to python os added new remove and add functions and revamped the whole app.
### Alpha.000
Added all the commands. the ability to edit documents and save. 