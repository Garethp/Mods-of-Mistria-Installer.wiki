# Dialogue in FoM

## Basic overview
Dialogue is stored in and used from three main files:

* Localization.json - Holds all dialogue for the game and the key (reference path) for them.

* t2_output.json - Has all the dialogue boxes and does all if statement checks. It uses the localization keys to pull dialogue and put it in the game.

* t2_input.json - Specifies all variables for the t2_output and localization file. Such as NPC name, weather, etc. Usually, it is not modified. 


Dialogue mods will have their separate files:

* mod localization file - Formatted as mod_name.language_code.json or as "template.eng.json" in the mods "localization" folder.

* mod t2_output file - Titled as "t2_output.json" and put inside the mods "conversations" folder. 

## Localization file
### Localization mod use
The localization file is generally used for every dialogue mod. But might be the only file besides the manifest depending on the mod type:
* Translations - Currently to translate the game, you replace every bit of Dialogue (not the Key) in the localization file and install it.
* Rewritings - Functions similar to translating the game. You rewrite the Dialogue in the localization and install the updated file. 

### Localization overview
Dialogue in the localization file has two parts:

* Key - The reference path for the dialogue. How the game thinks of and refers to it.

* Dialogue - The text that gets outputted and what players understand.

For example: `"Conversations/Activity Dialogue/hide_and_go_seek/dell_hgs_1/init":"One... two... three...",` 

Key = `"Conversations/Activity Dialogue/hide_and_go_seek/dell_hgs_1/init"` 

Dialogue = `"One... two... three..."` 

Dialogue of the same conversation starts with the /init (initialization) and goes up by one number, such as /1, /2, /3.

Another example: 

`"Conversations/Activity Dialogue/hide_and_go_seek/josephine_hgs_1/1":"Once they couldn't find her for hours. When they came home to dinner, Dell came out from under the dining table. I screamed, [Ari].",
"Conversations/Activity Dialogue/hide_and_go_seek/josephine_hgs_1/init":"Dell's uncanny good at hiding, so I'm always relieved when she's the one seeking."`

### Localization file example
The file is formatted to the following:
* Starts and ends with a brace { }

* Each Key is separated from the Dialogue by a colon : 

* Each Key:Dialogue is separated by a comma , unless it is the last one

For example:

`{"Conversations/Activity Dialogue/hide_and_go_seek/dell_hgs_1/init":"One... two... three...","Conversations/Activity Dialogue/hide_and_go_seek/josephine_hgs_1/1":"Once they couldn't find her for hours. When they came home to dinner, Dell came out from under the dining table. I screamed, [Ari].","Conversations/Activity Dialogue/hide_and_go_seek/josephine_hgs_1/init":"Dell's uncanny good at hiding, so I'm always relieved when she's the one seeking."}`

