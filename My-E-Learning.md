# Info

Welcome to my E-Learning about the basics of Tool creation in UE5, usage of existing source code and finally how to expand Unreal Engine's UI by using Slate Widgets.

What you're going to learn is going to be escorted with examples of my Blueprint Reader and my Blueprint Highlighter tools, in the future more pages will be added to this wiki to explain blueprint reader more in detail for those who are interested.

In this page you'll first learn the tools that we need for traversing blueprints in the editor through code, what to look out for and how the results can be used to create a Tool that improves user experience.

I'm creating this E-Learning for people who want to start with developing their own Tools in Unreal Engine 5, but have a difficult time understanding what they need to use and how. The goal here is for the reader to understand the features that they can use for their tool, through the given explanation and practical examples shown.

This didactic structure draws on Merrill's First Principles of Instruction (Merrill, 2002), specifically the problem-centered and demonstration principles, which hold that learning is most effective when learners engage with a real, task-centered problem before being shown its worked solution. For this reason, each section here begins with a concrete limitation encountered during the development of my own tools, followed by the demonstrated fix, so the reader sees the reasoning behind the API choice rather than just the API itself.

Duration: \~17 Minutes

# Tool creation in UE5.

To create any tool we first need to understand the engine we're using. For this reason this E-Learning takes into account that the reader understands the basics of C++, how the UE5 engine utilizes it and how to use Unreal Engine 5.

What to expect in this section:

- Tool creation
- Binding of tool with the editor
- Addition of custom UI button in the editor.

## Tool creation

Before creating a tool, we first need to know what our tool requires, this is for the simple reason that a plugin can be used in different ways, these are called Tool Types. The types a plugin can be are: **Runtime**, **RuntimeNoCommandlet**, **Developer**, **Editor**, **EditorNoCommandlet**, and **Program**.

These types need to be defined in the .uplugin file:

```yaml
"Modules": [
    {
        "Name": "BlueprintReader",
        "Type": "Editor",
        "LoadingPhase": "PostEngineInit"
    }
```

you can also see that we can specify when the plugin should be loaded through the `LoadingPhase` variable. You can see all the loading phase of a plugin in Unreals documentation [here](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Projects/ELoadingPhase__Type). Loading Phases are important for plugins that for example require information that exist only after engine creation.

### Creating the plugin

To create a new plugin, go to the Editor and open the Plugins browser under "Edit-\>Plugins". On the top left, you'll then press the `+` button to open the create plugin window. Now we can see why we need to know what we want our plugin to do, because then we can use one of the many existing templates that unreal is giving us. If you know already what you want to do, pick one of the templates, you can also select the blank template and add everything you need later on.

![ToolCreationGif](Resources/ToolCreationGif.gif)

### Binding and adding an action button.

#### Binding & unbinding

Now that we have created our plugin, we want to create and bind it to the engine and create some functionality to see if it works.

Before implementing any custom UI action to a menu, we first need to register our tool. This needs to be done in the `StartupModule` function like this:

```cpp
void FBlueprintReaderModule::StartupModule()
{
	UToolMenus::RegisterStartupCallback(FSimpleMulticastDelegate::FDelegate::CreateRaw(
		this, &FBlueprintReaderModule::InitPBMenuExtention));
}
```

In the code above i make sure to call my Blueprint Readers Initiation method, where i'm setting up everything that's needed for the UI action to show and to work.

(If you want to secure something when the plugin gets shutdown for any reason, you can add logic in the `ShutdownModule` method)

#### ToolMenus

Now before continuing to the initialization and how to add a button to the editor itself, you first need to understand how to get the editors information and how to use them.

In Unreal Engine 4, to implement a custom UI action, for example in the asset context menu or to add a custom Button on a tool bar, a MenuExtender of type `FExtender` was needed to be created, which could then be used to extend the menus and tool bars in the editor by using `AddMenuExtension` or `AddToolBarExtension`.

This requires us to extend every menu independently and every action needed to be hooked as a delegate on the menu. The problem with this is that there is no way to inspect what menus existed or what hooks were available.

In Unreal engine 5, tool creation was made simpler by the introduction of a new engine module called "ToolMenus".

This module doesn't only allow for a more modular implementation of Tools in the engine, but it also allows us to find the menu identifiers easier. By using the command `ToolMenus.Edit`, the editor now displays an "Edit Menu" button on context menus and tool bars.

![Command to activate edit menu buttons](./Resources/ToolMenusCommand.png)

![Toolbar with edit menu buttons](./Resources/ToolMenusToolbar.png)

![Asset context with edit menu buttons](./Resources/ToolMenusContext.png)

Pressing on the "Edit" button, we open a window that shows us the information of our Menu actions, like their names, which is important for us later on to specify where our action should be placed. What is also really important is, if we want to add our own action, the Path shown at the very top, in our example image beneath: `AssetEditorToolbar.CommonActions`. For it is required to get the tool menu through code.

![Edit menu Window](./Resources/ToolMenusEditWindow.png)

All this information is crucial if you want to add a custom UI Button or Context Action in the editor.

#### Using Tool Menu in c++

When developing a plugin, we can access the editors UI information and expand it by using the ToolMenu. We can also access information about the menu we expand through contexts.

Previously i explained to you how the editor gives us a module called ToolMenus and how it helps with finding information of menus, but it also allows for easier menu creation in c++ as well.

In my Blueprint Traversal plugin, i wanted to expand the tool bar of the Blueprint Editor, to achieve that i needed to do the following:

```cpp
void FBlueprintReaderModule::InitPBMenuExtention()
{

    // Gets ToolMenus module as a class.
    UToolMenus* ToolMenus = UToolMenus::Get();
    if (!ToolMenus) return;

    // Finds the AssetEditorToolbar and stores it to a variable.
    UToolMenu* ToolBarMenu = ToolMenus->ExtendMenu("AssetEditorToolbar.CommonActions");
    if (!ToolBarMenu) return;

    FToolMenuSection& Section = ToolBarMenu->FindOrAddSection("CommonActions");
}
```

First i get and store the tool menu class, i then use it to find the tool bar menu of the asset editor, which the blueprint editor derives from. After getting the toolbar menu, i try to find the section "CommonActions" that is in it (`FindOrAddSection` can also be used to create your own custom section).

A section is a collection of UI Actions in a ToolMenu. This collections can be seen by using the command line shown [here](My-E-Learning.md#toolmenu) and opening the menu edit window.

Sections also hold functions like `FindContext` that allows us to find data associated with that section.

Contexts hold information of a specific part in the section. For example, when creating my blueprint reader i needed to access the blueprint editors tool menu context, to be able to access critical information like the blueprint editor itself or the blueprint as an object.

Example on how Blueprint Reader gets the context:

```cpp
UBlueprintEditorToolMenuContext* Context = Section.FindContext<UBlueprintEditorToolMenuContext>();
```

This context-driven approach is the standard way to bridge your code with Unreal's editor modules, and it's not limited to the Blueprint Editor. By simply swapping out the context class you're looking for, the same pattern applies to almost any part of the engine.

If you wanted, for example, to build a tool that automates asset cleanup or batch-renaming in the Content Browser, you would look for UContentBrowserAssetContextMenuContext instead, which returns the list of assets the user currently has selected.

Since the ToolMenus module already handles the heavy lifting of placing UI elements, all i have to focus on is picking the right context class. This keeps the tool lightweight, since it only ever pulls the data thats relevant to whatever the user is currently doing.

#### Creating the action button

Now that we have access to the section we want to expand, we can start creating our UI button.

The way we create our own UI button, or UI action as its called in the UE documentation, is through 5 steps.

1. Entry Creation
2. Actions logic to execute on click
3. Entry set-up for the section
4. Positioning
5. Addition of entry to section.

We first need to create an entry for our Section, entry are always of type `FToolMenuEntry` and are basically our UI button/action.

Multiple methods exists to create an entry but in most cases, `AddDynamicEntry` is used. The reason for this is that it allows for a dynamic addition and can be canceled if a check fails during the addition, it is also called every time the menu gets created.

Example of an entry creation:

```cpp
FToolMenuEntry& Entry = Section.AddDynamicEntry("GetNodesButton", FNewToolMenuSectionDelegate::CreateLambda([this](FToolMenuSection& InSection) { ... }
```

`AddDynamicEntry` needs two attributes to work, first a name for our entry and secondly a function of type `FNewToolMenuSectionDelegate`. Above, I create that function with a lambda for easier code readability.

Inside the `FNewToolMenuSectionDelegate` function we implement what the engine needs to do every time the menu that holds this entry gets created. Usually, this is where our logic exists, in a `FToolUIActionChoice` variable. The delegate also hands us a menu section variable called `InSection`. The reason for this is that dynamic entries get rebuilt every time the menu opens, so unreal never saves it.

In the blueprint reader, i create a variable holding a lambda function of type FExecuteAction which triggers a custom function.

```cpp
FToolUIActionChoice NodeAction(FExecuteAction::CreateLambda([Context, this]()
{
    HandleNodeRead(E_SelectedOption::ESP_EventNodes, Context);
}));
```

Following this, we can now set up our entry by using the `InSection.AddEntry`.

We use `InSection` instead of the outer `Section` we found earlier. The reason for this is that `Section` is only used to register that a dynamic entry exists in the first place, its not the live version of the menu anymore by the time the delegate actually fires. `InSection` is the version that reflects the menus current state, so that's the one we call `AddEntry` on.

`AddEntry` requires a `FToolMenuEntry` variable, which holds all information of our entry. The information we need to give to it is the entries name, label, description, icon and finally the action to execute on click.

In my blueprint reader i use this to set up the entries information:

```cpp
InSection.AddEntry(FToolMenuEntry::InitMenuEntry(FName("GetNodesButton"),
                    FText::FromString("Get Nodes"),
                    FText::FromString("Gets nodes from this BP"),
                    FSlateIcon(FAppStyle::GetAppStyleSetName(),
                               "Icons.Toolbar.Settings"),
                    NodeAction)
));
```

Following this, our entry is complete and what's left is to define it's position to our section, and to add the entry to the section as well.

To define the position we need to use the class `FToolMenuInsert`. If you remember, i mentioned previously how the Edit Menu window gives us different information about each entry in our tool menu. One of this is the name of each entry, and this information is exactly needed for us to determine where we want our entry to be positioned.

`FToolMenuInsert` requires two attributes, the existing entry we want to be next to, and the insertion type, which can be after or before. (**the name is case sensitive, so make sure to copy directly from the Edit menu window!**)

For the blueprint reader, i wanted to have it next to the "Find in content browser" action:

```cpp
Entry.InsertPosition = FToolMenuInsert("FindInContentBrowser", EToolMenuInsertType::After);
```

Finally, what's left is now to add the entry to our section with a simple `Section.AddEntry(Entry)`.

And that's it! We now have successfully implemented our own custom made entry!

Before:

![Before Entry addition](Resources/ToolbarBefore.png)

After:

![alt text](Resources/ToolbarAfter.png)

## Adding custom UI in the editor.

When creating your plugin you might want to create your own UI elements. This can be done in multiple ways, the two most popular ways is the usage of a Utility Widget created in the Editor, or the usage of a CompoundWidget in c++.

Utility Widgets are based on UMG and can use blueprints for their logic, they're specifically made for UI addition in the editor, and allow for easier creation of custom windows. (Epic Games, no date)

Compound Widgets are widgets that derive from the `SCompoundWidget` class. They're usually used for editor extensions but have also been used for in-game menus by some. Adding UI Elements to a compound widget might seem familiar to those who have developed applications before, if you want to see the possibilities of what UI elements you can use, epic games [documentation](https://dev.epicgames.com/documentation/unreal-engine/slate-ui-widget-examples-for-unreal-engine?application_version=5.5&lang=en-US#commonslatearguments) has what you need.

Before starting with creating your own UI elements, i would advice you to check the [slate ui framework](https://dev.epicgames.com/documentation/unreal-engine/slate-user-interface-programming-framework-for-unreal-engine?application_version=5.5) documentation to understand the hierarchy of slates, the different ways they can be used and more.

### LeafWidgets

Something that sadly is not well documented is how to create your own slate UI element in the editor itself, like for example a box. As my second preparation project i wanted to create a small tool that highlights selected nodes with a custom slate UI box. For this reason i looked into how Unreal Engines UI works and how I can learn from them for my blueprint highlighter.

Previously i mentioned `SCompoundWidget`, and how they are used to create custom UI windows. SCompoundWidget derives from the class `SWidget` and can have only a specific amount of children, for example `SButton` only has one child, Content.

`SLeafWidget` is another class derived from `SWidget`, the unique part of `SLeafWidget` is that it can't have any children, and is usually used to create aggregated Widgets, like for example a block of text (Epic Games, no date). This makes them perfect for when you want to create a custom piece of UI that should be able to be used alone completely.

**Warning: You can't inherit from `SWidget` immediately, you should either use SCompoundWidget, SPanel or SLeafWidget instead.**

### Using SLeafWidget

#### Important methods

Before we talk about how we use SLeafWidgets, you need to understand how Slate widgets work.

Slate widgets have three important methods that one needs to take into account when creating his custom SLeafWidget.

Understanding these three methods is critical for using slate widgets and while they sound complicated they're pretty easy, these methods are:

- Argument Constructor (Header only)
  - A constructor used in the header to define slate arguments, for example width and height
- ComputeDesiredSize
  - Helps compute the desired size (Width and Height) the widget is going to use.
- OnPaint()
  - Responsible for rendering the widget and is called every frame when the widget is visible

Along the way I'll also explain how we use these methods with examples.

#### Construction of widget

Creating a LeafWidget is simple, we just need to create a class that derives from SLeafWidget

```cpp
class SBoxHighlight : public SLeafWidget
```

What's unique about slate creation in C++ is how we declare arguments for external classes to use to give information to our slate.

To do this, slate widgets use an "argument constructor", that looks like this:

```cpp
SLATE_BEGIN_ARGS(SBoxHighlight)
    {
    }
    SLATE_ARGUMENT(float, HighlightWidth)
    SLATE_ARGUMENT(float, HighlightHeight)
    SLATE_ARGUMENT(FHighlighterLogic*, Logic)
SLATE_END_ARGS()
```

In this example from my blueprint highlighter, i give to my box highlighter three arguments, two float arguments for width and height and one for a class called FHighlighterLogic used for accessing logic required for the box highlighter to draw correctly.

Passing information to the widget in an outside class would look like this:

```cpp
SNew(SBoxHighlight)
    .HighlightWidth(HighlighterLogic->HighlightInfo->GetVisualSize().X)
    .HighlightHeight(HighlighterLogic->HighlightInfo->GetVisualSize().Y)
    .Logic(HighlighterLogic)
```

We can then store this information by simply using our `Constructor()` method, where we populate our local variables with the value of our slate arguments.

```cpp
void SBoxHighlight::Construct(const FArguments& InArgs)
{
	Width = InArgs._HighlightWidth;
	Height = InArgs._HighlightHeight;
	HighlighterLogic = InArgs._Logic;

	HighlighterLogic->CaptureViewOffset();
}
```

As you can see, we can access our arguments through the constructors InArgs argument (Unreal gives our arguments back with a `_` prefix.)

#### ComputeDesiredSize

`ComputeDesiredSize` is a simple, yet important method derived by `SLeafWidget`. Like mentioned before it is used to declare and determine the size of our widget but also it's bit size, you can find more about how it's used and it's information in [unreals documentation](https://dev.epicgames.com/documentation/unreal-engine/understanding-the-slate-ui-architecture-in-unreal-engine?application_version=5.6#layout).

A simple declaration of our intended widget size would be the following:

```cpp
FVector2D SBoxHighlight::ComputeDesiredSize(float) const
{
	return FVector2D(Width, Height);
}
```

#### OnPaint

The `OnPaint` method is used to "paint" our widget on our screen, it is drawn every frame when our widget is visible and for that it shouldn't compute any complicated calculations.

`OnPaint` holds a lot of arguments, from geometry to widget style and more. You can use all this different arguments to make your widget more unique, but the most important one is the `LayerId`. Every time a widget is painted, it returns a `LayerId` which is used by the Editor to calculate which Widget should be rendered above or under another one. Usually this is done automatically by the engine and no extra steps are needed by the programmer, but if you want custom layering in your widget this is an important step.

Example of using `OnPaint` to draw a box.

```cpp
int32 SBoxHighlight::OnPaint(const FPaintArgs& Args, const FGeometry& AllottedGeometry, const FSlateRect& MyCullingRect, FSlateWindowElementList& OutDrawElements, int32 LayerId, const FWidgetStyle& InWidgetStyle, bool bParentEnabled) const
{
	const FSlateBrush* WhiteBrush = FCoreStyle::Get().GetBrush("WhiteBrush");


	FPaintGeometry PaintGeom = AllottedGeometry.ToPaintGeometry(
		FVector2D(Width, Height), // Size to draw
		FSlateLayoutTransform() // No additional local offset
	);

	FSlateDrawElement::MakeBox
	(
		OutDrawElements,
		LayerId,
		PaintGeom,
		WhiteBrush,
		ESlateDrawEffect::None,
		FLinearColor(.5f, .5f, .5f, .1f)
	);

	return LayerId;
}
```

In the above example we first get ourselves a white brush which is going to be our box color, following by the Geometry (size and transform) of our box. This needs to be stored in a `FPaintGeometry` variable. The reason for this is that the actual argument that draws our box is the `FSlateDrawElement::MakeBox` method. There we simply pass the arguments of our OnPaint (like `OutDrawElements` and `LayerId`) and our custom made ones, like `WhiteBrush` and `PaintGeom`.

After that we return our LayerId so that the editor knows which layer our widget is on.

Already this will give us a box looking like the following:

![Node highlight](Resources/NormalHighlight.png)

### Accessing existing slates.

Accessing existing slates in the editor usually is not something that is required by most plugins, but it can allow for some really interesting UX features and additions.

For example, in my blueprint highlighter, i wanted to draw over selected nodes a box as a highlighter, at first i was creating a custom window that was drawn above the whole editor and it would then paint the box over the nodes after some complex calculations. The issue here is, what if the nodes moved away from the screen? then the box would be drawn over the other UI elements in the editor even though the nodes were not visible.

To fix this i needed to find a way to get a hold of the graph overlay and add my box into it as a child, so that the highlight is also shown under the other UI when the nodes move off-screen.

To achieve this i needed to first get the focused graph i wanted to add the highlight onto.

```cpp
UEdGraph* FocusedGraph = BlueprintEditorPtr->GetFocusedGraph();
```

We can then use this to get the same graph again but this time as a slate by using `OpenGraphAndBringToFront`.

```cpp
//Getting FocusedGraph as a Slate to allow for Slate logic
TSharedPtr<SGraphEditor> GraphEditor = BlueprintEditorPtr->OpenGraphAndBringToFront(FocusedGraph, true);
```

The reason we do this is because unreal doesn't give us any other way of getting the graph as a slate. (in the future it can also work to open said graph as well, so that's a plus).

Then we use `GraphEditor` to then get the graph panel as a slate. The graph editor gives us different methods to call like `GetGraphPanel` (Epic Games, no date)

```cpp
SGraphPanel* GraphPanel = GraphEditor->GetGraphPanel();
```

Finally we use the graph panel to get its parent widget, which is an overlay. This overlay is exactly what i needed to have the box highlight into the graph panel itself. `SGraphPanel` and `SGraphEditor` do not allow for the addition of other children, even though it derives from Panel (this simply is because the graph panel has a dynamic amount of children, in this case nodes).

```cpp
//The parent of the Graphpanel is an overlay which we can use to add our comment box in it.
//Using the overlay takes advantage of the existing logic, e.g. Nodes being behind the rest of the ui.
TSharedPtr<SWidget> Widget = GraphPanel->GetParentWidget();
TSharedPtr<SOverlay> Overlay = StaticCastSharedPtr<SOverlay>(Widget);
```

Finally, we can use the overlay to add my `SBoxHighlighter` slate widget as a child of the overlay that the graph itself uses.

```cpp
SOverlay::FOverlaySlot* TempOverlay = nullptr;
// Apply the highlight on the Graphs overlay.
Overlay->AddSlot()
       .VAlign(VAlign_Top)
       .HAlign(HAlign_Left)
       .Expose(TempOverlay)
[
	SNew(SBoxHighlight)
                .HighlightWidth(HighlighterLogic->HighlightInfo->GetVisualSize().X)
                .HighlightHeight(HighlighterLogic->HighlightInfo->GetVisualSize().Y)
                .Logic(HighlighterLogic)
                .Visibility(EVisibility::HitTestInvisible)
];
```

Some of you might see the creation and usage of a variable called `TempOverlay` of type `FOverlaySlot`. This is used by my `HighlighterLogic` to calculate how to position the highlighter, which is not important for this e-learning. What you can learn from this though is how you can get the overlay slot we just created as a variable by using the `.Expose` method, like I've done above. `TempOverlay` now holds the overlay slot i created for my highlighter.

**Result**

Normal Highlight of nodes

![Node highlight](Resources/NormalHighlight.png)

Highlight getting hidden by other UI elements

![Highlight Hidden](Resources/HiddenHighlight.png)

## What's next, recommendations

During the development of my tool i found multiple sources great for Slate widget and tool creation in general.

If you want to expand your Slate knowledge even more, I advise you to check out the UMG-Slate-Compendium by Nicholas Helish, his github repository holds a lot of information that helped me personally during the development of the blueprint highlighter and i think it can help you as well. (Helish, 2026).

If you want to see how a professional creates tools for engines, the book "Game engine architecture" by Jason Gregory is great for this. It doesn't only help one understand the architecture of an engine but also the tools created to assist development in such an engine, and in my opinion it should be read by all programmers who work with engines. (Gregory, 2019)

## References

**Epic Games (no date) Editor Utility Widgets in Unreal Engine | Unreal Engine 5.8 Documentation | Epic Developer Community, Epic Games Developer. Available at: ****https://dev.epicgames.com/documentation/unreal-engine/editor-utility-widgets-in-unreal-engine**** (Accessed: August 8, 2026).**

**Epic Games (no date) Understanding the Slate UI Architecture in Unreal Engine | Unreal Engine 5.5 Documentation | Epic Developer Community, Epic Games Developer. Available at: ****https://dev.epicgames.com/documentation/unreal-engine/slate-architecture**** (Accessed: August 8, 2026).**

**Epic Games (no date) SGraphEditor | Unreal Engine 5.3 Documentation | Epic Developer Community, Epic Games Developer. Available at: ****https://dev.epicgames.com/documentation/unreal-engine/API/Editor/UnrealEd/SGraphEditor**** (Accessed: August 10, 2026).**

**Gregory, J. (2019) Game engine architecture. Third edition. Boca Raton London New York: CRC Press, Taylor & Francis Group (An A.K. Peters book).**

**Helish, N. (2026) “YawLighthouse/UMG-Slate-Compendium.” Available at: ****https://github.com/YawLighthouse/UMG-Slate-Compendium**** (Accessed: July 9, 2026).**

**Merrill, M.D. (2002) “First principles of instruction,” Educational Technology Research and Development, 50(3), pp. 43–59. Available at: ****https://doi.org/10.1007/BF02505024****.**

---

## Appendix: Source Commentary

**Editor Utility Widgets in Unreal Engine (Epic Games, no date)**

This is Epic's official documentation on UMG-based Editor Utility Widgets, the blueprint-friendly alternative to hand-written Slate C++ covered in this e-learning. It's useful for readers who want to weigh their options before committing to Slate, since Utility Widgets trade flexibility for a much faster, no-code setup. I referenced it when contrasting the two main approaches to building custom editor UI, so readers can judge which fits their own tool's complexity and timeline.

**Understanding the Slate UI Architecture in Unreal Engine (Epic Games, no date)**

This page is Epic's core architectural reference for how Slate widgets are structured, sized, and laid out, and it underpins the SLeafWidget and ComputeDesiredSize sections of this e-learning. It's dense and assumes some prior UI framework knowledge, but it's the most authoritative source available on Slate's internal layout system. I recommend it to readers who want to go beyond copy-pasting the code shown here and actually understand why Slate behaves the way it does.

**SGraphEditor (Epic Games, no date)**

This is Epic's minimal but official API reference for SGraphEditor, the Slate class used in the graph-overlay walkthrough in this e-learning. Documentation for this class is notably sparse compared to more common UMG/Slate widgets, which is part of why the overlay-access technique shown here isn't easily found elsewhere. I include it so readers have the canonical starting point for exploring SGraphEditor and its related classes themselves, even though the practical "how" came from testing against engine source directly.

**Game Engine Architecture (Gregory, 2019)**

This is a widely used reference text covering the architecture of commercial game engines, including subsystems, tooling, and editor design, and it's often recommended as a standard reference in games programming education. I used it as a point of reference for how engine and tooling architecture is generally reasoned about, rather than reading it cover to cover. I'd recommend it to readers as a broader reference to dip into when they want architectural context beyond Unreal-specific documentation, since the concepts it covers apply across engines rather than being tied to one implementation.

**UMG-Slate-Compendium (Helish, 2026)**

This GitHub repository collects practical, worked examples of Slate and UMG widgets, filling a gap left by Epic's official documentation, which tends to be sparse on concrete usage patterns. I found it useful while developing the Blueprint Highlighter, particularly for seeing how other developers structure custom Slate widgets in practice rather than in isolated API snippets. I'd recommend it to readers who learn better from real, running examples than from reference pages alone.

**Merrill's First Principles of Instruction (Merrill, 2002)**

This paper synthesizes across a broad range of instructional design theories to identify five principles shared by effective learning experiences, with the problem-centered and demonstration principles being the most relevant to this e-learning's structure. It's a foundational, widely-cited work in instructional design rather than a UE5- or programming-specific source, so it doesn't offer any technical content directly. I referenced it to ground the problem-first, worked-example format used throughout this document in an established instructional model, rather than presenting that structure as an arbitrary stylistic choice.