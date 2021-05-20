To Create A InputField In A SubMenu (See "Creating Buttons" On The Right For How To Create SubMenus), Use:

```csharp
ButtonAPI.CreateInputField("Enter Text Here..", ButtonAPI.VerticalPosition.BelowBottomButton, YourTransformToBeTheParent.transform, delegate (string text)
            {
                //Ran When Text Is Changed
            }, delegate ()
            {
                //Ran When Enter Is Pressed
            }, delegate()
            {
                //Ran When The QuickMenu Is Closed, Or The SubMenu Is Changed Via A Button
            });
```