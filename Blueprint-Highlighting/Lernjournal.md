
# 06.07.2026

Found out that i need to use Slates for the highlightings. this requires extensive research because i have not really much idea how to use it.
I need to find out how to spawn a slate without it being on a tab, and i also need to find out how to spawn it on its own overlay...


After a short break, i then continued researching and found through the help of Claude some code included in Epics GuidedTutorial which basically sealed the deal on how to do this.

i managed to find out how to get the grapheditor, create a new window on its own Overlay slot, and build my own slate widget in it. 

Problem now is the size of said widget.

I also found code which gets the Bounds of selected nodes, but it seems it's not workign exactly as expected.


Through some AI work (not proud of this but the lack of documentation didn't give me any other choice) i found out some solutions and managed to get the box to show. 
Problem now is that the accuraccy of it is way off and requires some thought put into it to be acccurate, but it's still progress!!!


## TODO

- [x] Find more about Slate Widgets
- [x] Create Slate in Editor outside of a tab
- [ ] Fix widgth and height of box creation.

---

# 07.07.2026

Today i didn't have time to work on the tehcnical side of the project because i had to go work. But on my big break i looked into how i could possible translate the blueprint space into screen space to allow a accurate highlihgt. 

This will really pose a challenge but i have noted some things i should look into when i get the chance:

a) Minimizing somehow the layer we add to the size of the blueprint graph and with that managing how the highlight works. this could still pose itself as a challenge.

b) somehow getting the position of the blueprint nodes immediate in screen space, which i doubt will be easy.
	For this we could possibly even use NodePosX & Y from [this](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UEdGraphNode)


---

# 09.07.2026

Today i managed on making the highlight box appear on top of the Selected nodes accurately by using the GraphPanel variable from the GraphEditor which allowed for a more accurate calculation of where the nodes are in screen space. 

The only thing that's left from a logic perspective is the implementation of a ZOrder/LayerID that allows the box to be highlighted only on top of the nodes and is under all other UI Elements.

Something i also saw and is a possible issue is that the box is weirdly put when a graph is outside of the main window. this needs more research.


I'm proud of this achievement but i'm still a bit confused on how Slates work. The lack of documentation and Internet information on how to use Slates made me not enjoy coding this, and i think i can do this in a better way which i don't know currently...

## TODO:

- [ ] Find how to correctly render the highlight only over the nodes
- [x] Research Slates to find a possible better solution to existing one.
- [x] Make box follow nodes position.

---

# 10.07.2026

Today i was feeling a bit tired so i decided to work on something else, that being to make the highlight follow the nodes it's for and scaling itself with them as well. 

This was more difficult then expected, at first i created math with Original Graph Pos, and a Offset when moving the graph and using that offset to move the box. 
This worked a bit, but the box could easily get away from its nodes and also when the player zoomed out or in the sensitivity of it moving stayed the same.

Then it dawned to me, why not just add the screen pos and fit it's size on tick? The calculation isn't that big so it's not really eating that much performance. 

So that's what i did! and it worked really well! Now all that's left to do is to make it so the Box is only shown on the blueprint graph. I should be able to do that tomorrow.

## TODO:

- [x] Find out how to correctly render the highlight only over the nodes.

---

# 11.07.2026

Today i managed to finally find the solution i was looking for. 

I wasted all this time trying to find out how i can add my box to the graph panel, which is very difficult. the solution would've been to make the highlightbox itself a node and the graphs logic to add it. 

After using the 'Widget debugger' of unreal to see how the nodes are placed in the graph hierarchy, i found that the graph is under an Overlay slate widget. This immediately opened my eyes and i used the `{cpp} GetParentWidget()` method of the SGraphPanel to get said overlay. 

With that i can just use `{cpp}Overlay->AddSlot()` to add my highlight into that overlay! 

Now the overlay does most of the heavy lifting, including placing the highlight in the correct UI Layer for it to be hidden when the graph gets moved.

Overall, i'm done with the highlight now, what's only left is the Deletion of existing highlights in the graph through logic and a better visualization of it (maybe even animations) and since I don't have much time I'll leave them for the MP.


