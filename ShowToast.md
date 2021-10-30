### Declaration

public void **ShowToast**(string **message**, double **duration**);

### Parameters
|Value|Type|Description|
|---|---|---|
|`message`|string|toast message|
|`duration`|string|the time(sec) when toast message is displayed|
> On iOS, you can specify a duration.<br/>
On Android, it is fixed to a specific time. (0 is 2 sec, not 0 is 3.5 sec)

### Description
Show toast message.<br/>
In the Android, use the native toast function.<br/>
In the iOS, use UILabel to display message such as Android toast.

### Example
```
double duration = 2;
NativeMessage.GetInstance()?.ShowToast("toast text", duration);
```