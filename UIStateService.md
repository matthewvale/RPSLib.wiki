## UIStateService
The UIStateService was created to help manage certain UI Canvases in your game. Unlike a state machine where we would require a predetermined state for each Canvas, the UIStateService will accept any amount of Canvases into a Dictionary and have them displayed in certain ways.

## Registering
Registering a Canvas will use the Canvas as the Dictionary key and the ManagedUI as the value. This allows us to call methods such as `OnCanvasShow()` and `OnCanvasHide()`, which can allow your UI classes to handle things uniquely. WIth the Canvas being the key, this ensures we only have 1 copy of a Canvas at a time and enforces good UI architecture.

## Method Signatures
`RegisterManagedUI(Canvas canvas, bool initialState)`<br>
Register a Canvas with the UIStateService, this takes the Canvas you wish to register and a boolean to determine its initial state (enabled or disabled).

`ShowCanvas(Canvas canvas, DisplayMethod displayMethod, bool addToStack)`<br>
Show a Canvas with the desired behaviour:<br>
`HideAllAndShowMe` - Hide all other registered Canvases and only show this one.<br>
`ShowMeAboveExisting` - Show me above all other Canvases, like a popup.<br>

`HideCanvas(Canvas canvas)`<br>
Hide a Canvas and try to display the previous Canvas in the stack, if there is one.

## How To Use
1. Extend your class with `ManagedUI`.
2. **Register** the Canvas in the Unity Awake function, or another function you deem relevant:<br>
`RegisterManagedUI(myCanvas, false);`
3. **Show** the Canvas:<br>
`ShowCanvas(myCanvas, DisplayMethod.ShowMeAboveExisting, true);`
3. **Hide** the Canvas:<br>
`HideCanvas(myCanvas);`




# Example
Here's how to:
`public class ManagedUIExample : ManagedUI
{
    public Canvas ExampleCanvas;

    void Awake()
    {
        RegisterManagedUI(ExampleCanvas, true);
    }

    public void ShowExampleCanvas()
    {
        ShowCanvas(ExampleCanvas, DisplayMethod.HideAllAndShowMe, true);
    }

    public void HideExampleCanvas()
    {
        HideCanvas(ExampleCanvas);
    }

}`