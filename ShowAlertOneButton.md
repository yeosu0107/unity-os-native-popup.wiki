### Declaration

public void **ShowAlertOneButton**(string **title**, string **message**, string **okStr**, ButtonCallback **callback** = null);<br/>
public delegate void **ButtonCallback**(string **response**);

### Parameters
|Value|Type|Description|Default|
|---|---|---|---|
|`title`|string|popup title|-|
|`message`|string|popup message|-|
|`okStr`|string|ok button label|-|
|`callback `|ButtonCallback| When the ok button is pressed, the callback function is called |null|

### Description
Show One Button Popup.<br/>
By using this function, you can set the `title`, `message`, `ok label`, and `ok callback function` of the popup.<br/>

In the Android, use the Dialog.<br/>
In the iOS, use the Alert.

### Example
```
using NativePopup;

// response = "Ok"
NativeMessage.GetInstance()?.ShowAlertOneButton("title text", "body text", "ok button text", response =>
{
    Debug.Log($"alert callback: {response}");
});
```