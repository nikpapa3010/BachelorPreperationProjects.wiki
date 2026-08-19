# Pre 08.06.2026

Until now i have created a button that can be used to trigger logic in the blueprint editor.

This can be seen at "[[Addition of a Button using Tool Menus]]".

I also tested with how i can gather information/context from the Blueprint editor and i manage now to read all nodes implemented in the graphs. This can be seen [[Selection of Nodes and ZoomToFit|here]]

---

# 08.06.2026

Today i managed to get a lot of information on how Pins work in source code, and the Information they hold.

The biggest finding was how to access them and how i can use this access to output and find different [[Projects/Blueprint Node Reader/Findings#Pin Info| information]].

I can now check if the pins connected are executional pins, meaning that an Executional node is connected, or if it's just a variable or pure node connected.

All this information is crucial to outputting at the end a text that gives all the context a LMM needs to understand a blueprint.

I also started thinking on how i can extract the blueprints information in such a way an LLM can understand it.

At first i thought of creating a text explaining it somehow, or through arrows, but then i thought perhaps one of the best ways to try this out was be creating a json file, with all the information inside.

This could come with its own set of problems though. I'm expecting issues with Token usage and readability, although the goal here is not for a human to be able to read the file, but an AI/LLM.

---

# 09.06.2026

Today i researched a bit about how to use json as an output, and how i could make them show up. I thought of nesting nodes in the json, to simulate that each nested node is connnected to the previous one, but that could become very complex even for an AI.

For this reason i came with an idea that would explain all the nodes in the graph, and then just explain the connection of them seperatelly. You can see this example [[Projects/Blueprint Node Reader/Findings#JSON|here]]

I also continues working on the node traversal and its output.

Through the implementation of a new Method, i read a nodes outputs and if the execution pin is linked to another execution pin, which means to another node, the function completes adding the information to the output and then calls itself again with that new node target.

Pure nodes, like is valid, are a bit of a problem. While the connection to them is shown, the connection from is valid to another node is not. This edge case can be very annoying since it stops the whole flow of the nodes and can stop the output prematurely. To fix this, a new function is used that adds them separately from the current function.

---

# 10.06.2026

Today i worked on the problem of inputs being included in the output. I think for this to work correctly without any duplication problems requires me to add some complicated logic which in turn needs me to rethink the structure of how this works.

This means i need to sit back and start revaluating how i want the output to look like, and how i can achieve this.

The idea i followed was to read for inputs from the next node, so from going left to right (the execution order) to then going from right to left (reading the inputs).

This proved to not be a great solution, and i was forced to try something new, by using TMaps with a key of int, or a string (which would then be the name of the node) but that also has brought out problems of its own.

Seeing how all the nodes work, i think what needs to be done is something a bit more weird but for json it could work well.

Something that could work is to just read ALL the nodes, store them in a variable in JSON and then in a separate part of it explain the connections. like [[Projects/Blueprint Node Reader/Findings#JSON|here]].

But then again, this could also lead to other problems of its own, more research is required to understand what could work instead.

---

# 12.06.2026

Today i managed to finally fix the Traversal of the nodes in C++, specifically the problem of input from other nodes that are not part of an execution node.

This means now that we are getting results like this:

![](attachment/04a711f9488e529bc36adebd18019770.png)

This is great, here you can also see a small addition next to the nodes name, e.g. `"| 37B"`. This is the `GuID`, or `Global Unique ID`, of the Node, and this allows the AI to know if a node is the same one used later down the line or a different one (basically to stop it from thinking of any infinite loop problems).

The `GuID` also allowed me to fix with the problem of duplicated outputs, every Pin gets its own `GuID` as well whenever a Node gets generated (in general `GuID` get generated when a node gets created) and this allows us to use the `GuID` of both Pins (Current- and Target-Node) to use them as an ID before constructing the Output.

Through this new ID for the `TMap` with all Connections we can always check beforehand if the connection already exists in the `TMap` and to stop if it does.

The Next steps now are to make a pseudo JSON to see how we can make a well readable output for the AI (P.S. ChatGPT managed to understand the current output with no prior Context!)

## TODO:

- [x] Fix Problem of continuation when node has MULTIPLE execution points (example: Branch)
  - First check if node has multiple execution pins, then if so, make it so after every pin in it immediate traverses through it, and after it ends and there's no more execution pins then go back to the starting node (of that traversal).
- [x] If time allows it, fix problem where inputs are shown after the output has been added to the collection. making it look weird (this possibly isn't a problem for AIs )
- [ ] Format a JSON in a way that it can make sense to an AI well

---

# 15.06.2026

Today i managed to fix the problem i was having with nodes that have multiple execution pins, e.g. `Branch`, `Sequence` and other such nodes.

I first planned out how i could fix it, and the problems i could find myself in (for example, a branch after a branch, thus having to go through two branches).

But, after some testing i found myself only requiring the following code:

```CPP

for (UEdGraphPin* Pin : NodeInGraph->GetAllPins())
{
    if (Pin->Direction == EGPD_Output && CheckPinType(Pin, "exec"))
    {
       NumOfExecPins++;
    }
}

...


// -- In For loop for Output pins --

// When the node has more then two execution pins, we need to traverse one after another to garantee full context (Branches, processes etc.)
if (NumOfExecPins > 1 && CheckPinType(LinkedTo, "exec"))
{
    DebugHeader::PrintLog("Target node name: " + TargetNode->GetNodeTitle(ENodeTitleType::MenuTitle).ToString());
    NodeTraversalWithTMap(TargetNode);
    break;
}
```

This, does exactly what we need. And it also does not create any race condition problems or order issues.

The best part is, that other AI with no context, like ChatGPT, succesfully read the output and can recreate the blueprint graph like this!!!:

![](attachment/46f27023752b41d7a3c18cb9c3a50147.png)

(The actual blueprint, visible thanks to https://blueprintue.com/)

<iframe src="https://blueprintue.com/render/ltmzdsms/" scrolling="no" allowfullscreen width=1000px height=500px></iframe>

Isn't this great?! now the only thing left to do theoretically, is to introduce the JSON output!

I also managed to fix the input-node problem by making the input and output pins have their own For loop, which fixed the race condition problem which triggered the bug.

## TODO:

- [ ] Format a JSON in a way that it can make sense to an AI well
- [ ] Read values of pins & Variables if possible for better context.
- [x] Start traversal from selected node, event node or not.
- [x] Add perhaps a pop up window??? (with options like what to look for.)
- [x] Test Node traversal in a complex blueprint.

---

# 16.06.2026

I started working today on the UI and managed to improve the functionality of the plugin. It now reads only from the Graph the user is focused on, and it starts either from the current selected Node, and if nothing is selected it defaults to reading all Event nodes in the graph.

In the UI window i only implemented three buttons right now for the three different options the user will have available to him, but I'm pausing this since the prototype has to be done in two days and i want to introduce variable values into the output to help AI have an even better understanding on what's going on. (this might be changed to just giving the default value or the inputs type.) (_Also something else is that in the future we could introduce a on runtime capture of variables, for an even BETTER output. but this is a stretch goal_)

The JSON output idea will be started after the prototype is finished.

## TODO:

- [ ] Format a JSON in a way that it can make sense to an AI well
- [ ] Read values of pins & Variables if possible for better context.

---

# 17.06.2026

Even tho today is more of a break day for me, i sat down and thought a bit about what to do for the prototype still. I think currently, it's a on a very good state and nothing more needs to be done. I should start now thinking about the final product i want end of this month instead.

First of all, the UI, this was expained on the blog of yesterday but we need a pop-up window that gives the user options on how to use the tool.

After that, the output should become a JSON instead of text, to improve AI usage, perhaps tho this is not needed. OUr current way of using this is working well enough for AI, perhaps talk this out with Michael.

Other then that, we got a stretch goal. The introduction of live variables... now this is something interesting and could become very nice the tool. What if the tool managed to read the values of the variables/pins on runtime and then show that in the output? It would raise the value of the tool immersivity for debugging purposes.
This could give the tool real value but is also difficult, this will require further research and should be a talking point tomorrow.

## TODO:

- [ ] Format a JSON in a way that it can make sense to an AI well
- [ ] Talk about value reading on runtime with Michael.
- [ ] Continue working on Pop-up window and it's back-end connection.

---

# 18.06.2026

Today was more of a day where I researched about how to read values of variables on runtime and talking with Michael about what I've done until today and what is to come.

For now, everything is going smoothly timewise and with the project. What I still have to do now is to find out how to read values of variables on runtime. For this reason I also moved the JSON formatting to a "nice to have"/"Stretch Goal" priority, since the AI can read the current output just fine.

I also started with binding back-end logic with the pop up window. But I haven't done any remarkable advancements.

## TODO:

- [ ] Find out how to read values on run-time.
- [x] Finish implementing Pop-Up window back-end connection.

---

# 19.06.2026

Implementation of the UI window has been added, and the back end connected: The user now has to select one of the three options for the node traversal and all work as expected. The only problem i'm seeing right now is that if the user has chosen multiple Nodes, then the output is completely wrong. This needs to be looked into...

## TODO:

- [x] Fix output being empty when multiple nodes have been selected.

---

# 20.06.2026

i started today by firstly fixing the Multiple node selection issue. It was pretty easy as the problem was an if statement triggering early accidentally.

Next i started with planning on how i can do the value reading of the Graphs on runtime.

In my understanding, this can be done easily for variables since they get "moved" into a `UProperty` which includes information like the value.
For pins, this is a bit more difficult. I can't really go into specifics on why because i myself still haven't understood it completely. For this reason i will first work on the variables first and when i have them working correctly, i'll try to also do the Pins.

In preperation for all this i created a new custom button which is available only when the level is running.

what i still have to decide though is, if what the button is going to do. Is it going to return the whole node path like the other button, but with the values, or does it capture the values in a list/tmap and then we access it when we use the other button?

I think the second option is better in not only making logically more sense, but also because it's more difficult and thus i'll learn more about what I'll work with in my MP.

(Since we're going to do it like this we have to give a new option to the Pop-Up which asks if the user wants with or without values.)

## TODO:

- [x] Plan how to save the values. (GUID)
- [ ] Manage to save at least one value.
- [ ] Find value depending on the GUID when doing node traversal.

---

# 23.06.2026

Today I planned on how i will read and save the values of the an actor.

First, i created a flowchart

![](attachment/5395c37da2d132e33070fb1a6f3c544c.png)

The idea here is that the values saved will be added to a "Snapshot", which will hold all the information needed for the output. This is done to allow the User to first capture, for example, the actor before a bug, and after a bug, And then give the AI the output of both of this snapshots for it to have a better understanding.

Now the question on how to save the information.

I think the usage of structs can benefit us greatly.

One Struct which basically explains how the information is handled:
e.g. NodeName, NodeUId, Value.
And if we in the future also want pins, it'll need to be written as such:
e.g. NodeName, NodeUid, S_PinInfo
The pin struct would hold: PinName, PinUId, PinValue,

Then a TArray could hold this all structs, allowing us easily to find them. (maybe even a TMap and by using GUid we can find them fast...)

Then... finally the TArray (or TMap) will be kept inside a TMap which as key it'll have a generated SnapshotID.

## TODO:

- [x] Manage to save at least one value.
- [ ] Find value depending on the GUID when doing node traversal.

---

# 25.06.2026

Today i managed to implement the logic of reading the Values of variables and storing them.

I also implemented UI to show the saved snapshots with their given title by the user and we can now delete them aswell.

What's left to do is to implement the logic where during the node traversal it's looking if the nodes are Variables and if so then it checks if their value exists in the selected snapshot. if so it gets shown.

## TODO:

- [ ] Find value depending on the Title when doing node traversal.
- [x] Add single selection of a snapshot
- [ ] Add Single Select deletion of snapshot
- [ ] Look into pin reading.

---

# 26.06.2026

Today i implemented the logic required to read which snapshot has been selected. To test it out, i tried to implement the button logic "delete selected snapshot".
During this development i found a big mistake of mine in the project. I wasn't working with a MVC model. So the first thing i did was fix that, i removed logic code from the UI and implement it in their own scripts. Now the selected snapshot is read and saved.

## TODO:

- [x] Add Single Select deletion of snapshot
- [x] Find value depending on the Title when doing node traversal.
- [ ] Look into pin reading.

---

# 27.06.2026

Today i managed to fix the problem of not being able to delete a selected snapshot. The reason it took me so long was because i started to forgetting how some things were connected to each other and what information they were holding, making me try solution that weren't' necessary, for example the Snapshot Item holds a Data about it, and i completely forgot about that since i added the MVC model yesterday. Anyhow, it now works and i also managed to make the node traverse with values to trigger only when a snapshot is selected. This traversal gets the data information of the snapshot and checks if the output pin name is the same as the Values given name, if so it adds the value to the Output.

This brings the Tool 90% completion, only thing i need to do now is implement the Reading of pin values, which will prove to be difficult since it's completely different then variable value reading. I'm not expecting on managing to complete this before the milestone end.

This is ok though, since it's a stretch goal either way.

## TODO:

- [ ] Look into pin reading.

---
