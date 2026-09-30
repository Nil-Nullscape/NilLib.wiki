# Extensions
This page is for every extensions in the library

## Basic extension
The BasicExtensions class adds a lot of basic but useful extensions

### PlaySingleViaAssetMan
PlaySingleViaAssetMan allows you to Play one sound object FROM the assetManager, which reduce typing, this is an extension for the AudioManager so you can do like `AudMan.PlaySingleViaAssetMan(assetManager, Key)`

### QueueaudioViaAssetMan
QueueaudioViaAssetMan allows you to queue one sound object FROM the assetmanager, its an extension for the audiomanager too, there is also an argument to play the audio Immediately

### QueueaudioViaAssetManExt
This is an extended function of QueueaudioViaAssetMan, it adds a few more arguments they are self explainatory

### AddRoomFunctiontoRoomIngame
This adds a roomFunction to a RoomController ingame, Where T is a room function, its an extension for RoomController

### ConvertType
This is an extension for all objects, it basically does casting and returns it, you might use it or not, depends if you like casting or not

### GetModPath
This is an extension for all baseUnityPlugin, it allows you to get the asset folder of it which is StreamingAssets/Modded/{ModGuid}

## Reflection extension
Theses adds new extensions for all objects for reflections, and they are cached meaning you could use the reflection in Update() with no memory consequences

### SetCachedReflection
Sets a field to the value and then gets cached

### GetCachedReflection
Gets a field of an object and return its value, you can use the `GetCachedReflection<T>` function instead if you want it to return T instead of it returning an object

