# Plugin for Godot

It's possible to use the Dialogue Creator as a plugin for your own games. 
Just follow instructions below to succeed.




## Installation
* Create a Godot 4.2+ project.
* Copy [dialoguecreatorgame](https://github.com/mifth/Dialogue-Creator/tree/main/addons) folder to your "MyProject/addons" folder.
* Enable the dialoguecreatorgame plugin in Project->ProjectSettings->Plugins.    

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/944886a7-b3d6-4f87-b81d-286612aada94)




## Create Dialogue
Open the Dialogue Creator application and create such a setup and save to DialogueTest.json:    
![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/cb7ee7f3-d6e1-410b-aecf-21c1aeb05f10)

Or you can just save [this text](https://github.com/mifth/Dialogue-Creator/blob/main/Wiki/PluginForGodotExamples/DialogueTest.json) to DialogueTest.json file.




## Run Dialogue in Your Godot Project

Create a scene and add such [a Script](https://github.com/mifth/Dialogue-Creator/blob/main/Wiki/PluginForGodotExamples/DialogueTest.gd):


Then run the scene and as a result you will get such a log:
````
Start Node: StartNode
Start Name: Start Quest
Inputs: []
Outputs: [{ "Type": 0 }]
 
NEXT NODE: DCDialogueNode
CharacterID: 0
Main Text: 
Hi there! Are you looking for a job?
Text SLots: 
Yes, what can you propose?
Nevermind
Inputs: [{ "Type": 0 }, { "Type": 1 }, { "Type": 1 }, { "Type": 1 }]
Outputs: [{ "Type": 0 }, { "Type": 0 }, { "Type": 0 }]
 
NEXT NODE: DCActionNode
ActionName: MyAction
ActionText: 
{
"HasLevel": 8
}
Ports Names: 
Choice 1
Choice 2
Choice 3
````



