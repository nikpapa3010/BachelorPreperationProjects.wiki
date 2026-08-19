


I haven't started yet with this project prep, but i found out that the Guided tutorials of UE4 have a highlight function, which highlighted parts on the screen. This is really cool, because it means i can go and get inspired from their code. 

Sadly, in UE5 this doesn't work anymore, luckily the code was updated for UE5 and is available if we activate the Guided Tutorials plugin. This means i can directly find the code from there.

STutorialOverlay for Epics guided tutorial source code (highlighted & Node focus.)


---

# Highlight box

The tutorial in UE4 uses the class `{cpp icon}DrawElements.cpp`  to draw its elements, taking a look into this it seems Epic is using a class called FPaintGeometry and FSlateBrush. 



The side of the highlight gets decided in teh STutorialButton::OnPaint which also includes a pulsing animation.


---


# Error and Warning messages


It is possible to add a warning on an error message on a specific node, like this:

![](attachment/15348af36085dc82451bcd3b3dce4146.png)


to achieve this we use the following code:

```cpp
TSharedPtr<FBlueprintEditor> BlueprintEditorPtr = Context->BlueprintEditor.Pin();  
  
FGraphPanelSelectionSet Nodes = BlueprintEditorPtr->GetSelectedNodes();  
UEdGraph* FocusedGraph = BlueprintEditorPtr->GetFocusedGraph();  
for (UObject* SelectedNode : Nodes)  
{  
    UEdGraphNode* EdGraphNode = Cast<UEdGraphNode>(SelectedNode);  
  
    EdGraphNode->bHasCompilerMessage = true;  
    EdGraphNode->ErrorType = EMessageSeverity::Warning;  
    EdGraphNode->ErrorMsg = "Warning messsage";  
}  
  
  
FocusedGraph->NotifyGraphChanged();
```


---

# Slates

We need to use slates to add a custom Border Highlighter. 

Slates are UI elements that can be created only per code and can allow for complex UI, they also allow for better custom Tool UIs. 

---

# Node bounds

```cpp
bool GetBoundsForNode(const UEdGraphNode* InNode, FSlateRect& Rect, float Padding) const; 
bool GetBoundsForSelectedNodes(FSlateRect& Rect, float Padding);
```

---


# Highlighting all i need to know


Slates have a lot of functionality i can use but it's very complex

To be able to add a simple border in its own Overlay we first ened to get the graph editor like this:

`{cpp}TSharedPtr<SGraphEditor> GraphEditor = BlueprintEditorPtr->OpenGraphAndBringToFront(FocusedGraph, false);`


then, to actually get the window widget, we need to execute the following:

```cpp
const TSharedPtr<SWidget> Widget = GraphEditor->GetParentWidget();  
TSharedPtr<SWindow> WidgetWindow = FSlateApplication::Get().FindWidgetWindow(Widget.ToSharedRef());
```

This finds the parent widget of the Grapheditor.

Now, if that all is good, we can add an overlay slow on the Window, with it including the box highlight:

```cpp
TSharedPtr<SBoxHighlight> BoxHighlight;  
WidgetWindow->AddOverlaySlot()[  
    SNew(SBox)  
    .VAlign(VAlign_Fill)  
    .HAlign(HAlign_Fill)  
    [       SAssignNew(BoxHighlight, SBoxHighlight)  
       .HighlightWidth(HighlightWidth)  
       .HighlightHeight(HighlightHeight)  
    ]];
```

Now all this does is just create the BoxHighlight slate on its own overlay slot. which is good news because this allows us to create a slate widget ontop of our current ones and them being invinsible (like a highlight).