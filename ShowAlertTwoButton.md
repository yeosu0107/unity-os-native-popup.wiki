### Declaration

public void **ShowAlertTwoButton**(string **title**, string **message**, string **okStr**, string **cancelStr**, ButtonCallback **okCallback** = null, ButtonCallback **cancelCallback** = null);<br/>
public delegate void **ButtonCallback**(string **response**);

### Parameters
|Value|Type|Description|Default|
|---|---|---|---|
|`title`|string|popup title|-|
|`message`|string|popup message|-|
|`okStr`|string|ok button label|-|
|`cancelStr`|string|cancel button label|-|
|`okCallback`|ButtonCallback| When the ok button is pressed, the okCallback function is called |null|
|`cancelCallback`|ButtonCallback| When the cancel button is pressed, the cancelCallback function is called |null|

### Description
Show Two Button Popup.<br/>
This is a function that has added a cancel button to ShowAlertOneButton.<br/>
By using this function, you can set the `title`, `message`, `ok label`, `cancel label`, `ok callback function`, and `cancel callback function` of the popup.

In the Android, use the Dialog.<br/>
In the iOS, use the Alert.

### Example
```
using NativePopup;

// ok response = "Ok"
// cancel response = "Cancel"
NativeMessage.GetInstance()?.ShowAlertTwoButton("title text", "body text", "ok button text", "cancel button text", response =>
{
    Debug.Log($"alert callback: {response}");
}, response =>
{
    Debug.Log($"alert callback: {response}");
});
```