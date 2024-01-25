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

![image](https://github.com/mifth/Dialogue-Creator/assets/2251298/604184bf-e01c-4cb4-938c-15b4ecfa2883)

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
      },
      {
         "Type": 1
      },
      {
         "Type": 1
      }
   ],
   "MainText": {
      "Text": "{\"Eng\": \"Hodor\",}"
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
      415.092468261719,
      128.960174560547
   ],
   "Size": [
      549.834716796875,
      369.231323242188
   ],
   "TextSlots": [
      {
         "Text": "{\"Eng\": \"Winter is coming\",}"
      },
      {
         "Text": "{\"Eng\": \"Winter is coming\",}"
      },
      {
         "Text": "{\"Eng\": \"Winter is coming\",}"
      }
   ]
}
````


