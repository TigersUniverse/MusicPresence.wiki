MusicPresence uses what is called the [IMusicSettings](https://github.com/TigersUniverse/MusicPresence/blob/main/MusicPresence/IMusicSettings.cs) object to store a cache of user data and API data. It is useful, because it prevents users from needing to enter in any sensitive information every single time they want to Initialize MusicPresence. There are two ways you can create and use MusicSettings.

## Use DefaultMusicSettings

[DefaultMusicSettings](https://github.com/TigersUniverse/MusicPresence/blob/main/MusicPresence/DefaultMusicSettings.cs) is the default way MusicPresence stores its information, a simple, plain-text JSON file. You can use (and optionally specify where to store the file) when initializing your MusicObject.

```cs
// assume provider is IMusicProvider

// Stores the MusicSettings at the default location (/path/to/working/directory/musicpresence.settings)
MusicObject musicDefault = new MusicObject(provider);

// Stores the MusicSettings at the specified directory (/path/to/specified/directory/musicpresence.settings)
MusicObject musicSpecific = new MusicObject(provider, "path/to/specified/directory");
```

## Implement IMusicSettings

If you need more control over how MusicSettings are implemented, you can implement your own class as so

```cs
public class MyMusicSettings : IMusicSettings
{
    public PKCETokenResponse? SpotifyAccessToken { get; set; }
    public string SpotifyClientId { get; set; }
    public string LastfmKey { get; set; }
    public string LastfmSecret { get; set; }
    public LastUserSession? LastfmUser { get; set; }

    public MyMusicSettings()
    {
        // TODO: Load your Settings
        // NOTE: Loading technically doesn't need to happen here, but it is recommended
        // NOTE: Create arguments as needed; you will be creating this object
    }

    public void SaveMusicSettings()
    {
        // TODO: Implement your own way to save all the properties
    }
}
```

Then, you can create the object and pass it into your MusicObject constructor

```cs
// assume provider is IMusicProvider

IMusicSettings settings = new MyMusicSettings();
MusicObject music = new MusicObject(provider, settings);
```