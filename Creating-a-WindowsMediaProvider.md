This document guides you on how to create an initialize a WindowsMediaProvider.

## Setting Up the Provider

Fortunately, the WindowsMediaProvider is very simple to set up.

### If you are a User

You don't have to do anything!

> [!NOTE]
>
> WindowsMediaProvider only works on Windows

### If you are a Developer

Simply create the provider and pass it to the MusicObject

> [!NOTE]
>
> You need to have [MusicPresence.Windows](https://github.com/TigersUniverse/MusicPresence/tree/main/MusicPresence.Windows) installed to use the WindowsMediaProvider

```cs
// Create the MusicObject with the WindowsMediaProvider
MusicObject musicObject = new MusicObject(new WindowsMediaProvider());
// This will always return SUCCESS since we are using WindowsMediaProvider
MusicInitializationStatus status = musicObject.Initialize();
```