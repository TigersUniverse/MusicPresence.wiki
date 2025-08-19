If you would like to integrate your own Provider into MusicPresence, you can inherit the [IMusicProvider](https://github.com/TigersUniverse/MusicPresence/blob/main/MusicPresence/Providers/IMusicProvider.cs) interface in your own class. For this example, we'll assume a simple REST API is our provider that we are adding support for.

## Creating the Class

Below, we define all of our required properties and methods for the interface. The interface should be self-explanatory, but if it isn't, there are comments left in the [IMusicProvider](https://github.com/TigersUniverse/MusicPresence/blob/main/MusicPresence/Providers/IMusicProvider.cs) code that should help explain what they mean.

```cs
public class RestProvider : IMusicProvider
{
    public bool IsPlaying { get; private set; }
    public string SongName { get; private set; }
    public string[] SongArtists { get; private set; }
    public SongIcon[] SongIconURLs { get; private set; }
    public int? SongPosition { get; private set; }
    public int? SongLength { get; private set; }
    public string SongId { get; private set; }
    public string SongUrl { get; private set; }

    public async Task<object?> Authenticate(object[] args)
    {
        // TODO: Authenticate with our server
    }

    public MusicInitializationStatus Initialize(ref IMusicSettings musicSettings)
    {
        // TODO: Initialize the server
    }

    public void Play()
    {
        // TODO: Play the music
    }

    public void Pause()
    {
        // TODO: Pause the music
    }

    public void Skip()
    {
        // TODO: Skip the song
    }

    public void Rewind()
    {
        // TODO: Rewind the song
    }

    public void UpdateStatus()
    {
        // TODO: Update the information
    }
}
```

## Communicating with Our API Server

Since this is just an example, we are going to define some made-up endpoints that we assume exist for the purpose of demonstration.

`GET` `/api/auth/{username}/{appid}` - Returns a token

`GET` `/api/auth/valid/{token} - Checks if a token is valid`

`GET` `/api/getInfo/{token}` - Returns song information

`GET` `/api/play/{token}` - Plays a song

`GET` `/api/pause/{token}` - Pauses a song

`GET` `/api/skip/{token}` - Skips a song

`GET` `/api/rewind/{token}` - Rewinds a song

With this given, we'll go ahead and setup our [HTTP Client](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient).

```cs
public class RestProvider : IMusicProvider
{
    public bool IsPlaying { get; private set; }
    public string SongName { get; private set; }
    public string[] SongArtists { get; private set; }
    public SongIcon[] SongIconURLs { get; private set; }
    public int? SongPosition { get; private set; }
    public int? SongLength { get; private set; }
    public string SongId { get; private set; }
    public string SongUrl { get; private set; }

    // Create the HttpClient
    private HttpClient client = new HttpClient()
    {
        // with our base address being our root endpoint
        BaseAddress = new Uri("https://example.com")
    };

    public async Task<object?> Authenticate(object[] args)
    {
        // TODO: Authenticate with our server
    }

    public MusicInitializationStatus Initialize(ref IMusicSettings musicSettings)
    {
        // TODO: Initialize the server
    }

    public void Play()
    {
        // TODO: Play the music
    }

    public void Pause()
    {
        // TODO: Pause the music
    }

    public void Skip()
    {
        // TODO: Skip the song
    }

    public void Rewind()
    {
        // TODO: Rewind the song
    }

    public void UpdateStatus()
    {
        // TODO: Update the information
    }
}
```

## Authenticating our Provider

Now that we have our HTTP Client ready, we can go ahead and prepare our authentication method. Take notice of the first and only argument, args. This is a dynamic object array, where the arguments are defined by the provider itself. In our example, we have two arguments: `username` and `appid`. The user interface will handle collecting this information (user input) and that data will be passed into the method. Here's how we implement the authentication

```cs
public class RestProvider : IMusicProvider
{
    public bool IsPlaying { get; private set; }
    public string SongName { get; private set; }
    public string[] SongArtists { get; private set; }
    public SongIcon[] SongIconURLs { get; private set; }
    public int? SongPosition { get; private set; }
    public int? SongLength { get; private set; }
    public string SongId { get; private set; }
    public string SongUrl { get; private set; }

    // Create the HttpClient
    private HttpClient client = new HttpClient()
    {
        // with our base address being our root endpoint
        BaseAddress = new Uri("https://example.com")
    };

    public async Task<object?> Authenticate(object[] args)
    {
        // Get the username provided
        string username = (string) args[0];
        // Get the appid provided
        string appid = (string) args[1];
        // Call our predefined endpoint with this data
        // We assume this returns our token
        string token = await client.GetAsync($"api/auth/{username}/{appid}");
        // Now return that token and the upstream will handle saving the token to IMusicSettings
        return token;
    }

    public MusicInitializationStatus Initialize(ref IMusicSettings musicSettings)
    {
        // TODO: Initialize the server
    }

    public void Play()
    {
        // TODO: Play the music
    }

    public void Pause()
    {
        // TODO: Pause the music
    }

    public void Skip()
    {
        // TODO: Skip the song
    }

    public void Rewind()
    {
        // TODO: Rewind the song
    }

    public void UpdateStatus()
    {
        // TODO: Update the information
    }
}
```

Then from here, we will need to save the result. We'll assume that we added a custom property to IMusicSettings to save and store our token (so we don't need user input again)

```cs
public interface IMusicSettings
{
    public PKCETokenResponse? SpotifyAccessToken { get; set; }
    public string SpotifyClientId { get; set; }
    public string LastfmKey { get; set; }
    public string LastfmSecret { get; set; }
    public LastUserSession? LastfmUser { get; set; }
    // Added here! Will need implementation in any inheritors
    public string MyCustomToken { get; set; }

    public void SaveMusicSettings();
}
```

And from there, we can authenticate our provider with the following code and save it such as

```cs
//Collect these from the user
string username = "USER_INFORMATION";
string password = "USER_INFORMATION";
// Create our new MusicObject with our custom Provider
MusicObject musicObject = new MusicObject(new RestProvider());
// Authenticate and get the token
string token = (string) musicObject.Authenticate(new object[2]{
    username,
    password
});
// Save the Token
musicObject.Settings.MyCustomToken = token;
musicObject.Settings.SaveMusicSettings();
```

## Sending Commands

Now that we can authenticate our endpoint, we can now Initialize and send some requests and parse our status

```cs
public class RestProvider : IMusicProvider
{
    public bool IsPlaying { get; private set; }
    public string SongName { get; private set; }
    public string[] SongArtists { get; private set; }
    public SongIcon[] SongIconURLs { get; private set; }
    public int? SongPosition { get; private set; }
    public int? SongLength { get; private set; }
    public string SongId { get; private set; }
    public string SongUrl { get; private set; }

    // Create the HttpClient
    private HttpClient client = new HttpClient()
    {
        // with our base address being our root endpoint
        BaseAddress = new Uri("https://example.com")
    };
    // Our tokens
    private string token;

    public async Task<object?> Authenticate(object[] args)
    {
        // Get the username provided
        string username = (string) args[0];
        // Get the appid provided
        string appid = (string) args[1];
        // Call our predefined endpoint with this data
        // We assume this returns our token
        string token = await client.GetStringAsync($"api/auth/{username}/{appid}");
        // Now return that token and the upstream will handle saving the token to IMusicSettings
        return token;
    }

    public MusicInitializationStatus Initialize(ref IMusicSettings musicSettings)
    {
        // Cache our token for easy access
        token = musicSettings.MyCustomToken;
        // Check if our token is valid
        bool valid = client.GetStringAsync($"api/auth/valid/{token}").Result == "true";
        if(!valid)
        {
            // Our token is not valid!
            return MusicInitializationStatus.NOT_AUTHORIZED;
        }
        // Our token is valid!
        return MusicInitializationStatus.SUCCESS;
    }

    // Send our Play command with our token
    public async void Play() => await client.GetAsync($"api/play/{token}");

    // Send our Pause command with our token
    public async void Pause() => await client.GetAsync($"api/pause/{token}");

    // Send our Skip command with our token
    public async void Skip() => await client.GetAsync($"api/skip/{token}");

    // Send our Rewind command with our token
    public async void Rewind() => await client.GetAsync($"api/rewind/{token}");

    public async void UpdateStatus()
    {
        // Get the string result
        string data = await client.GetAsync($"api/getInfo/{token}");
        // Parse it into our custom class (using Json.NET)
        RestInformation info = JsonConvert.DeserializeObject<RestInformation>(data);
        // Copy into our properties
        IsPlaying = info.Playing;
        SongName = info.NameOfSong;
        SongArtists = info.Artists;
        SongIconURLs = info.Icons;
        SongPosition = info.Position;
        SongLength = info.Length;
        SongId = info.Id;
        SongUrl = info.Url;
    }

    // Define the C# Json Class
    public class RestInformation
    {
        public bool Playing;
        public string NameOfSong;
        public string[] Artists;
        public SongIcon[] Icons;
        public int Position;
        public int Length;
        public string Id;
        public string Url;
    }
}
```

Now that all of the commands are implemented, you should be able to use your own Provider and commit it upstream! Here is the final code including Initialization (with an added token check).

```cs
//Collect these from the user
string username = "USER_INFORMATION";
string password = "USER_INFORMATION";
// Create our new MusicObject with our custom Provider
MusicObject musicObject = new MusicObject(new RestProvider());
// Check if we need to authenticate
if(string.IsNullOrEmpty(musicObject.Settings.MyCustomToken))
{
    // Authenticate and get the token
    string token = (string) musicObject.Authenticate(new object[2]{
        username,
        password
    });
    // Save the Token
    musicObject.Settings.MyCustomToken = token;
    musicObject.Settings.SaveMusicSettings();
}
// Initialize the MusicObject
MusicInitializationStatus status = music.Initialize();
switch(status)
{
    case MusicInitializationStatus.NOT_AUTHORIZED:
        // Remove the old token and save the settings
        musicObject.Settings.MyCustomToken = String.Empty;
        musicObject.Settings.SaveMusicSettings();
        throw new Exception("Failed to authenticate!")
    default:
        // success!
        break;
}

public class RestProvider : IMusicProvider
{
    public bool IsPlaying { get; private set; }
    public string SongName { get; private set; }
    public string[] SongArtists { get; private set; }
    public SongIcon[] SongIconURLs { get; private set; }
    public int? SongPosition { get; private set; }
    public int? SongLength { get; private set; }
    public string SongId { get; private set; }
    public string SongUrl { get; private set; }

    // Create the HttpClient
    private HttpClient client = new HttpClient()
    {
        // with our base address being our root endpoint
        BaseAddress = new Uri("https://example.com")
    };
    // Our tokens
    private string token;

    public async Task<object?> Authenticate(object[] args)
    {
        // Get the username provided
        string username = (string) args[0];
        // Get the appid provided
        string appid = (string) args[1];
        // Call our predefined endpoint with this data
        // We assume this returns our token
        string token = await client.GetStringAsync($"api/auth/{username}/{appid}");
        // Now return that token and the upstream will handle saving the token to IMusicSettings
        return token;
    }

    public MusicInitializationStatus Initialize(ref IMusicSettings musicSettings)
    {
        // Cache our token for easy access
        token = musicSettings.MyCustomToken;
        // Check if our token is valid
        bool valid = client.GetStringAsync($"api/auth/valid/{token}").Result == "true";
        if(!valid)
        {
            // Our token is not valid!
            return MusicInitializationStatus.NOT_AUTHORIZED;
        }
        // Our token is valid!
        return MusicInitializationStatus.SUCCESS;
    }

    // Send our Play command with our token
    public async void Play() => await client.GetAsync($"api/play/{token}");

    // Send our Pause command with our token
    public async void Pause() => await client.GetAsync($"api/pause/{token}");

    // Send our Skip command with our token
    public async void Skip() => await client.GetAsync($"api/skip/{token}");

    // Send our Rewind command with our token
    public async void Rewind() => await client.GetAsync($"api/rewind/{token}");

    public async void UpdateStatus()
    {
        // Get the string result
        string data = await client.GetAsync($"api/getInfo/{token}");
        // Parse it into our custom class (using Json.NET)
        RestInformation info = JsonConvert.DeserializeObject<RestInformation>(data);
        // Copy into our properties
        IsPlaying = info.Playing;
        SongName = info.NameOfSong;
        SongArtists = info.Artists;
        SongIconURLs = info.Icons;
        SongPosition = info.Position;
        SongLength = info.Length;
        SongId = info.Id;
        SongUrl = info.Url;
    }

    // Define the C# Json Class
    public class RestInformation
    {
        public bool Playing;
        public string NameOfSong;
        public string[] Artists;
        public SongIcon[] Icons;
        public int Position;
        public int Length;
        public string Id;
        public string Url;
    }
}
```