# Plugin for Godot

It's possible to use the Dialogue Creator as a plugin for your own games. 
Just follow instructions below to succeed.




## Installation
* Create a Godot 4.2+ project.
* Copy [dialoguecreatorgame](https://github.com/mifth/Dialogue-Creator/tree/main/addons) folder to your "MyProject/addons" folder.
* Enable the dialoguecreatorgame plugin in Project->ProjectSettings->Plugins.    
![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/944886a7-b3d6-4f87-b81d-286612aada94)




## Create Dialogue
1 Open the Dialogue Creator application and create such a setup and save to DialogueTest.json:    
![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/cb7ee7f3-d6e1-410b-aecf-21c1aeb05f10)

Or you can just save this text to DialogueTest.json file:
````
{
   "Connections": [
	  {
		 "from_node": "StartNode",
		 "from_port": 0,
		 "to_node": "DialogueNode",
		 "to_port": 0
	  },
	  {
		 "from_node": "DialogueNode",
		 "from_port": 1,
		 "to_node": "ActionNode",
		 "to_port": 0
	  }
   ],
   "Nodes": {
	  "DCActionNode": [
		 {
			"ActionName": "MyAction",
			"ActionPorts": {
			   "Texts": [
				  "Choice 1",
				  "Choice 2",
				  "Choice 3"
			   ]
			},
			"ActionText": {
			   "Text": "{\n\"HasLevel\": 8\n}"
			},
			"Inputs": [
			   {
				  "Type": 0
			   },
			   {
				  "Type": 1
			   }
			],
			"Name": "ActionNode",
			"Outputs": [
			   {
				  "Type": 0
			   },
			   {
				  "Type": 0
			   },
			   {
				  "Type": 0
			   }
			],
			"Position": [
			   1830,
			   420
			],
			"Size": [
			   353,
			   434.000061035156
			]
		 }
	  ],
	  "DCDialogueNode": [
		 {
			"Character": {
			   "Id": 0
			},
			"Inputs": [
			   {
				  "Type": 0
			   },
			   {
				  "Type": 1
			   },
			   {
				  "Type": 1
			   },
			   {
				  "Type": 1
			   }
			],
			"MainText": {
			   "Text": "{\"Eng\": \"Hi there! Are you looking for a job?\",}"
			},
			"Name": "DialogueNode",
			"Outputs": [
			   {
				  "Type": 0
			   },
			   {
				  "Type": 0
			   },
			   {
				  "Type": 0
			   }
			],
			"Position": [
			   1200,
			   420
			],
			"Size": [
			   469.999633789063,
			   366.999816894531
			],
			"TextSlots": [
			   {
				  "Text": "{\"Eng\": \"Yes, what can you propose?\",}"
			   },
			   {
				  "Text": "{\"Eng\": \"Nevermind\",}"
			   }
			]
		 }
	  ],
	  "DCStartNode": [
		 {
			"Inputs": [],
			"Name": "StartNode",
			"Outputs": [
			   {
				  "Type": 0
			   }
			],
			"Position": [
			   768,
			   420.399993896484
			],
			"Size": [
			   280.000122070313,
			   121.000030517578
			],
			"StartID": 0,
			"StartName": "Start Quest"
		 }
	  ]
   },
   "PlaySettings": {
	  "LangName": "Eng",
	  "StartID": 0
   },
   "Version": [
	  0,
	  1
   ]
}
````




## Run Dialogue in Your Godot Project

Create a scene and add such a script to it:
````
extends Node

var dc_data: DCGDialogueData  # Main dialogue data
var live_nodes_js: Dictionary = {}  # nodes_js which can be modified during a dialogue

var current_dialogue: DCGDialogueData.NodeData

@export var json_file = "res://Test/DialogueTest.json"


func _ready():
	var text_js = FileAccess.get_file_as_string(json_file)

	self.dc_data = DCGDialogueData.new()  # New main data
	self.dc_data.parse_js(text_js)

	# Start
	var start_node = self.dc_data.get_startnode_by_id(0) as DCGDialogueData.NodeData

	if start_node:
		self.current_dialogue = start_node
		var start_node_js = self.dc_data.get_node_js(start_node)
		
		print("Start Node: ")
		print_start_node(start_node_js)

		var port_to_get = 0
		# Do 10 iterations to get a dialogue node and print its values
		for i in range(10):
			# Next Dialogue Node
			var next_dialogue_node = self.dc_data.get_next_dialogue_node(self.current_dialogue, port_to_get, self.live_nodes_js)
			port_to_get = 0

			if next_dialogue_node:
				self.current_dialogue = next_dialogue_node

				print("NEXT NODE: ", next_dialogue_node.node_class_key)
				
				# Live nodes are DCActionNode and DCDialogueNode. See DCGUtils.live_nodes
				var live_node_js
				
				# Print Dialogue Node
				if next_dialogue_node.node_class_key == DCGUtils.DialogueNode:
					live_node_js = self.dc_data.get_live_node_js(next_dialogue_node, self.live_nodes_js)
					print_dialogue_node(live_node_js)
					
					# Port 0 can be unused if we have some answers
					if "Outputs" in live_node_js and live_node_js["Outputs"].size() > 1:
						port_to_get = 1
					else:
						port_to_get = 0
				
				# Print Action Node
				elif next_dialogue_node.node_class_key == DCGUtils.ActionNode:
					live_node_js = self.dc_data.get_live_node_js(next_dialogue_node, self.live_nodes_js)
					print_action_node(live_node_js)
					
	else:
		print("No StartNode with port index 0!")


func print_start_node(node_js):
	print("Start Name: ", node_js["StartName"])
	print_ports(node_js)


func print_action_node(node_js):
	if "ActionName" in node_js:
		print("ActionName: ",node_js["ActionName"])
	
	if "ActionText" in node_js:
		var action_text_str = self.dc_data.get_text_of_text_slot(node_js["ActionText"])
		print("ActionText: ")
		print(action_text_str)
	
	if "ActionPorts" in node_js:
		print("Ports Names: ")
		for text in node_js["ActionPorts"]["Texts"]:
			print(text)


func print_dialogue_node(node_js):
	if "Character" in node_js:
		print("CharacterID: ", node_js["Character"]["Id"])
	
	# Get Main Text
	var main_text_js = node_js["MainText"]
	var main_text_str = self.dc_data.get_text_of_text_slot(main_text_js)
	var main_text = self.dc_data.get_text_by_lang(main_text_str, "Eng")
	if main_text:
		print("Main Text: ")
		print(main_text)
	else:
		print(main_text_str)
	
	if "TextSlots" in node_js:
		print("Text SLots: ")
		for text_slot_js in node_js["TextSlots"]:
			var text_str = self.dc_data.get_text_of_text_slot(text_slot_js)
			var text_slot_text = self.dc_data.get_text_by_lang(text_str, "Eng")
			
			if text_slot_text:
				print(text_slot_text)
			else:
				print(text_slot_text)

	print_ports(node_js)


# node_js or live_node_js!!!
func print_ports(node_js):
	if "Inputs" in node_js:
		print("Inputs: ", node_js["Inputs"])
	
	if "Outputs" in node_js:
		print("Outputs: ", node_js["Outputs"])

````

Then run the scene and as a result you will get such a log:
````
Start Node: 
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



