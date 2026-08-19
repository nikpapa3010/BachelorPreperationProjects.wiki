
# Node Finding Filtering
Following Code continues only if our found node is a branch. (can be used if we have just add "Event" at the start, but this can be done also through static::class checking.)
```cpp
for (UK2Node* OutNode : OutNodes)  
{  
    if (OutNode->GetNodeTitle(ENodeTitleType::FullTitle).ToString().Contains("Branch"))  
    {       
    NodeNames.Add(OutNode->GetNodeTitle(ENodeTitleType::FullTitle).ToString());  
  
	...
    }

```

--- 
# Pin Info

The following is a for loop for the Pins of our Node.  This pins have a lot of information, from their Title, to what their linked with (e.g other pins!). 

In this example we list all the Pins linked to our Pins of our Node.

```cpp
for (UEdGraphPin* Pin : OutNode->Pins)  
{  
    for (UEdGraphPin* LinkedTo : Pin->LinkedTo)  
    {  
       NodeNames.Add(LinkedTo->GetName() + " " + LinkedTo->PinType.PinCategory.ToString());  
         
    }  
}
```
this returns:
```md
Found Nodes 
//Our Nodes name
Branch

//Pin connected to our node!
ReturnValue bool
 
```

## Pin Name and Category

But we can do other things with our pin information, like listing their Pin name and their Pin Category like this:

```cpp
for (UEdGraphPin* Pin : OutNode->Pins)  
{  
       NodeNames.Add(Pin->GetName() + " " + Pin->PinType.PinCategory.ToString());  
}
```

this returns for example: 
```MD
Found Nodes:
//Our Nodes name
Branch

//the Pins of our branch
execute exec

Condition bool

then exec

else exec

```

## Pins Linked to Information

or if we change it with this:
```cpp  
for (UEdGraphPin* LinkedTo : Pin->LinkedTo)  
{  
   NodeNames.Add(Pin->GetName() + " Connected with: " + LinkedTo->GetName() + " " + LinkedTo->PinType.PinCategory.ToString());  
}
```

we get:
```md
Found Nodes 
//Our Nodes name
Branch
//Pin Info
Condition Connected with: bTestVar bool

```

### Get Parent Node

We can also get the Linked pins Parents, by using:
`{cpp icon} LinkedTo->GetOwningNode()->GetNodeTitle(ENodeTitleType::MenuTitle).ToString()`

we get:
```md
Found Nodes 
//Our nodes name
Branch

//All the nodes connected with ours.
Nodes connect with current node: Log String

Nodes connect with current node: Get bTestVar

Nodes connect with current node: Get All Actors Of Class


```



## Getting Connected Nodes through Input and Output Checking.

This can be two way, the confusing way, or the self explanatory way. 

Pins have a variable called `Direction`, this variable can then be put in an `if` branch, and checked either if its direction is an Input or Output. 

### Self Explanatory Way

Firstly, the self explanatory way.

By using our Direction we can check if our Pin from our origin node is an Input pin like this:
`{cpp icon} if (Pin->Direction == EGPD_Input)`

If we then get each Pink Linked to this Input pin, like this:
`{cpp icon}for (UEdGraphPin* LinkedTo : Pin->LinkedTo)`

And then just output it like we have done before, we get this result!

```MD
Found Nodes 

Branch

Nodes inputing to current node: Log String

Nodes inputing to current node: Get bTestVar
```
 
Really cool right? this can be very useful to check for Variables connected to our Node.

By switching the `EGPD_Input` with `EGPD_Output`, we then get all Nodes our original node is connecting to. 
### Confusing Way

Now, for the the confusing way. 


Now for the confusing part.

If we use this variable with our LinkedTo Pins from our Origin Node, like this:
`{cpp icon} if (LinkedTo->Direction == EGPD_Output)`

we are not getting the nodes our Origin node is connecting to, but the opposite. We are getting the nodes that connect themselves to our Original node.

And by using `EGPD_Input` instead, then we are getting the Nodes our Origin node is connecting itself to.

## Results:

Knowing now all this, can do some really cool outputs, using code like this:

```cpp
//Pins that are Inputs  
if (Pin->Direction == EGPD_Input)  
{  
    TArray<UEdGraphNode*> InputNodes;  
    //Get all Input Nodes  
    for (UEdGraphPin* LinkedTo : Pin->LinkedTo)  
    {  
       InputNodes.Add(LinkedTo->GetOwningNode());  
    }  
    NodeNames.AddUnique("Nodes inputing to current node:");  
  
    //Output all Input Nodes  
    for (UEdGraphNode* InputNode : InputNodes)  
    {  
       NodeNames.Add(InputNode->GetNodeTitle(ENodeTitleType::MenuTitle).ToString());  
    }  
}  
//Pins that are Outputs  
if (Pin->Direction == EGPD_Output)  
{  
    TArray<UEdGraphNode*> OutputNodes;  
    //Get all Output Nodes  
    for (UEdGraphPin* LinkedTo : Pin->LinkedTo)  
    {  
       OutputNodes.Add(LinkedTo->GetOwningNode());  
    }  
    NodeNames.AddUnique("\n Nodes our " + OriginalNodeName + " Node is connecting to:");  
  
    //Output all Output Nodes  
    for (UEdGraphNode* OutputNode : OutputNodes)  
    {  
       NodeNames.Add(OutputNode->GetNodeTitle(ENodeTitleType::MenuTitle).ToString());  
    }  
}
```


---
# Node Traversal

TODO: EXPLAIN HERE THE FOLLOWING CODE:

```cpp
void FReadingBlueprintTestModule::TraverseGraphNodes(UEdGraphNode* NodeInGraph, TArray<FString>& NodeNames)  
{  
    UEdGraphNode* NextNode = nullptr;  
    UEdGraphPin* ExecOutputPin = nullptr;  
    for (UEdGraphPin* Pin : NodeInGraph->GetAllPins())  
    {  
       //Pins that are Outputs  
       if (Pin->Direction == EGPD_Output)  
       {  
          FString PinCategory = Pin->PinType.PinCategory.ToString().ToLower();  
          for (UEdGraphPin* LinkedTo : Pin->LinkedTo)  
          {  
             FString LinkedToCategory = LinkedTo->PinType.PinCategory.ToString().ToLower();  
             //SourceNode -> SourcePin -> TargetPin -> TargetNode  
             UEdGraphNode* TargetNode = LinkedTo->GetOwningNode();  
  
             DebugHeader::PrintLog(TargetNode->GetNodeTitle(ENodeTitleType::MenuTitle).ToString());  
  
  
             FString Line = FString::Printf(  
                TEXT("[%s].%s --> [%s].%s"),  
                *NodeInGraph->GetNodeTitle(ENodeTitleType::FullTitle).ToString(),  
                *Pin->PinName.ToString(),  
                *TargetNode->GetNodeTitle(ENodeTitleType::FullTitle).ToString(),  
                *LinkedTo->PinName.ToString()  
             );  
             NodeNames.Add(Line);  
  
  
             if (LinkedToCategory.Contains("exec"))  
                NextNode = TargetNode;  
             // Some nodes don't have an exec output pin, this requires us to add it seperately.  
             //TODO: Make variable nodes also show up in the output.             else if (LinkedToCategory.Contains("object"))  
                AddNodeConnection(TargetNode, NodeNames);  
          }  
  
          DebugHeader::PrintLog("PinCategory name: " + PinCategory);  
  
          if (PinCategory.Contains("exec") || PinCategory.Contains("then"))  
          {  
             ExecOutputPin = Pin;  
             DebugHeader::PrintLog("Exec out pin name: " + ExecOutputPin->GetName());  
          }  
       }  
    }  
  
    if (NextNode != nullptr && ExecOutputPin != nullptr)  
    {  
       DebugHeader::PrintLog("IS GOOD");  
       DebugHeader::PrintLog(NextNode->GetNodeTitle(ENodeTitleType::MenuTitle).ToString());  
  
       TraverseGraphNodes(NextNode, NodeNames);  
    }  
}
```


```cpp
void FReadingBlueprintTestModule::AddNodeConnection(UEdGraphNode* NodeInGraph, TArray<FString>& NodeNames)  
{  
    for (UEdGraphPin* Pin : NodeInGraph->GetAllPins())  
    {  
       //Pins that are Outputs  
       if (Pin->Direction == EGPD_Output)  
       {  
          FString PinCategory = Pin->PinType.PinCategory.ToString().ToLower();  
          for (UEdGraphPin* LinkedTo : Pin->LinkedTo)  
          {  
             //SourceNode -> SourcePin -> TargetPin -> TargetNode  
             UEdGraphNode* TargetNode = LinkedTo->GetOwningNode();  
  
             DebugHeader::PrintLog(TargetNode->GetNodeTitle(ENodeTitleType::MenuTitle).ToString());  
  
             FString Line = FString::Printf(  
                TEXT("[%s].%s --> [%s].%s"),  
                *NodeInGraph->GetNodeTitle(ENodeTitleType::FullTitle).ToString(),  
                *Pin->PinName.ToString(),  
                *TargetNode->GetNodeTitle(ENodeTitleType::FullTitle).ToString(),  
                *LinkedTo->PinName.ToString()  
             );  
             NodeNames.Add(Line);  
          }  
       }  
    }  
}
```

---

# Creating the Output


## JSON

Thinking on how to create the output for our AIs, Currently i'm looking into the idea of using a JSON file for this. But first, i need to find out what information i need to make it work.

What is important in a blueprint node? 
* The Title
* The Input Values
	* Pins Connected to the Node
* The Output Values
	* Where is the output connecting to.


```json
{

    "Begin": {

  

        "NodeInfo": {"id": "Begin_Play", "type": "Event"},

        "Connection": {

            "OutputExecTo": "GetAllActorsOfClass"

        },

        "GetAllActorsOfClass":{

            "NodeInfo": {"id": "GetAllActorsOfClass", "type": "Node", "ClassOfActor": "AActor"},

            "Connection":{

                "Exec_Input": "Begin_Play",

                "Output_Var": "ArrayOfActors", "pin_type": "TArray<AActor>", "Connected_To": "X_NAME_NODE",

                "OutputExec_To": "X_NAME_NODE"

            }

        }

    }

}
```
or
```json
{

  "nodes_BeginPlayEventPath": [

    {

      "id": "BeginPlay",

      "type": "Event",

      "title": "Event BeginPlay"

    },

    {

      "id": "GetAllActorsOfClass",

      "type": "FunctionCall",

      "title": "Get All Actors Of Class",

      "properties": {

        "ActorClass": "AActor"

      }

    }

  ],

  "connections": [

    {

      "from_node": "BeginPlay",

      "from_pin": "exec_out",

      "to_node": "GetAllActorsOfClass",

      "to_pin": "exec_in",

      "pin_type": "exec"

    },

    {

      "from_node": "GetAllActorsOfClass",

      "from_pin": "OutActors",

      "to_node": "X_NAME_NODE",

      "to_pin": "Array",

      "pin_type": "TArray<AActor>"

    }

  ],

  
  

  "Nodes_TickEventPath" [

    {

      "id": "BeginPlay",

      "type": "Event",

      "title": "Event BeginPlay"

    },

    {

      "id": "GetAllActorsOfClass",

      "type": "FunctionCall",

      "title": "Get All Actors Of Class",

      "properties": {

        "ActorClass": "AActor"

      }

    }

  ],

  "connections": [

    {

      "from_node": "BeginPlay",

      "from_pin": "exec_out",

      "to_node": "GetAllActorsOfClass",

      "to_pin": "exec_in",

      "pin_type": "exec"

    },

    {

      "from_node": "GetAllActorsOfClass",

      "from_pin": "OutActors",

      "to_node": "X_NAME_NODE",

      "to_pin": "Array",

      "pin_type": "TArray<AActor>"

    }

  ]

}

```


---


# GuID


`GuID` is a Globally Unique ID which gets generated whenever an object gets created, for example when a Node in a blueprint graph gets created, that node and all its children get their own set of unique IDs (this means that each Pin is unique, even if the same node exists multiple times in the graph). 

This allows us to check if connections exist already in our collection and also to give save the AI from going into a loop scenario if the same node gets used multiple times.

---

# Reading of Blueprint variables.


Reading variables of Blueprints in c++ is tedious but is important for us to be able to read them on runtime. 

From my understanding, this variables get compiles/translated on a class `FProperty/UProperty`.  


Problem here is, to get the values/variables of this FProperties, we need to access memery. And if a variable is private, and has multiple values (think struct), then to get the different values we'll have to add +4 on the memory, since each attribute of the struct allocates 4 bits.

Other then that, we can get the values like this:

```cpp
float CopyOfMyFloatInObject;
Property->GetValue_InContainer(MyObjectInstance, &CopyOfMyFloatInObject);
```

Thanks to [Intax's blog](https://intaxwashere.github.io/blueprint-access/#reflection), for sharing all this information.


---

