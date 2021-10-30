### Declaration

public void Initialize(bool isDontDestoryOnLoad = false);

### Parameters
|Value|Type|Description|Default|
|---|---|---|---|
|`isDontDestoryOnLoad`|bool|Do not destroy the NativeMessage Object when loading a new Scene|false|
> `isDontDestoryOnLoad` uses Unity's function.<br/>Please refer to [this document](https://docs.unity3d.com/ScriptReference/Object.DontDestroyOnLoad.html) for details

### Description
To use UnityOSNativePopup, you must initialize NativeMessage object.<br/>
In this function, you can set `DontDestoryOnLoad` on the NativeMessage object.<br/>
And Initialize the object for each platform. (Android and iOS)

### Example
```
using NativePopup;

// Initialization can be done at any time before using UnityOSNativePopup feature.
// However, it is recommended to do it within the Start statement of a specific object as much as possible.
void Start()
{
    NativeMessage.GetInstance()?.Initialize(false);
}
```
