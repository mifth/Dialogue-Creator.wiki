# Start Node

Start Node is the first node from what any dialogue starts.

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/8c70d37a-8fc1-40a9-8fd7-6070a9dbf27b)

JSON:
````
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
      280.000213623047,
      121.00048828125
   ],
   "StartID": 0,
   "StartName": "First Quest"
}
````




# Dialogue Node

This is the main node which represents dialogue data. It contains a main text(MainText) and answers(TextSlots).

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/19aa680c-a906-4edc-a50f-55a623f431d9)


JSON:
````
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
      },
      {
         "Type": 1
      }
   ],
   "MainText": {
      "Text": "{\"Eng\": \"Hello, let's talk about something!\",}"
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
      },
      {
         "Type": 0
      }
   ],
   "Position": [
      1270,
      270
   ],
   "Size": [
      470,
      367
   ],
   "TextSlots": [
      {
         "Text": "{\"Eng\": \"My answer 1\",}"
      },
      {
         "Text": "{\"Eng\": \"My answer 2\",}"
      },
      {
         "Text": "{\"Eng\": \"My answer 2\",}"
      }
   ]
}
````




# Action Node

This node represents any action in a game and can store any JSON data.

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/4390f896-5ee7-4119-b65c-bdd834cc691a)
![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/fca3f977-4f6a-45fd-a20f-cea4ccc80da1)


JSON:
````
{
   "ActionName": "HasItem",
   "ActionPorts": {
      "Texts": [
         "True",
         "False"
      ]
   },
   "ActionText": {
      "Text": "{\n\"Apple\": 5, \"Banana\": 2\n}"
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
      }
   ],
   "Position": [
      1150,
      340
   ],
   "Size": [
      294.999145507813,
      299
   ]
}
````



# Text Node

The Text Node is used to set up default texts and make them more procedural and random. 

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/67681b53-3d4a-43d7-828d-b8d7585c3f2b)

JSON:
````
{
   "Inputs": [],
   "Name": "TextNode",
   "Outputs": [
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
   "Position": [
      380,
      320
   ],
   "Size": [
      416.281036376953,
      317.413146972656
   ],
   "TextSlots": [
      {
         "Text": "{\"Eng\": \"Hey! How are you?\",}"
      },
      {
         "Text": "{\"Eng\": \"What are you doing here?\",}"
      }
   ]
}
````



# Set Text Node

Set Text Node is used to replace text during a dialogue.

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/067570f9-2d2a-4e4d-8bb1-dcc86a491070)


JSON:
````
{
   "Inputs": [
      {
         "Type": 0
      },
      {
         "Type": 1
      },
      {
         "Type": 1
      }
   ],
   "Name": "SetTextNode",
   "Outputs": [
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
   "Position": [
      676.046691894531,
      290.942901611328
   ],
   "Size": [
      413.900085449219,
      324.099884033203
   ],
   "TextSlots": [
      {
         "Text": "{\"Eng\": \"Hey, hello friend!\",}"
      },
      {
         "Text": "{\"Eng\": \"Greetings!\",}"
      }
   ]
}
````



# Character Node

Character Node represents a character in a dialogue.

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/2f4ce2cd-e0df-45f9-8883-ed0dd7ca8e25)
![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/0ba7715c-4cba-4c93-a9e3-ae441fb20a12)


JSON:
````
{
   "CharacterID": 0,
   "CharacterName": "Marina",
   "CharacterTexture": 1,
   "Inputs": [],
   "Name": "CharacterNode",
   "Outputs": [],
   "Position": [
      -940,
      290
   ],
   "Size": [
      338,
      396.999969482422
   ]
}
````



# Enable Text Node

This node can enable/disable text in a dialogue node.

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/1d8e00de-74fc-4450-9293-393a6286d71e)

JSON:
````
{
   "Inputs": [
      {
         "Type": 0
      }
   ],
   "Name": "EnableTextNode",
   "Outputs": [
      {
         "Type": 0
      },
      {
         "Type": 1
      },
      {
         "Type": 1
      }
   ],
   "Position": [
      370,
      300
   ],
   "Size": []
}
````



# Hide Text Node

This node can hide/unhide text in a dialogue.

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/e8753a7a-e94c-42f4-8838-45d00cb396d3)

JSON:
````
{
   "Inputs": [
      {
         "Type": 0
      }
   ],
   "Name": "HideTextNode",
   "Outputs": [
      {
         "Type": 0
      },
      {
         "Type": 1
      },
      {
         "Type": 1
      }
   ],
   "Position": [
      860,
      670
   ],
   "Size": []
}
````