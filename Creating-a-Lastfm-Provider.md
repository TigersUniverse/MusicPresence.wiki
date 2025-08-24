This document guides you on how to create an initialize a Lastfm provider. Users should be encouraged to use their own information for this step of the process.

## Creating the API Application

Lastfm requires an API Application to be able to use their API. For this, you'll need to navigate to their [Create API Account page](https://www.last.fm/api/account/create). You can manage any existing applications [here](https://www.last.fm/api/accounts).

<img alt="image" src="https://github.com/user-attachments/assets/104715ef-1180-448f-879d-0acf0d0f050a" />

After you create the application, you will be given the `API key` and the `Shared secret`. You will need both of these for the next steps.

<img alt="image" src="https://github.com/user-attachments/assets/938a9eec-6f83-48c8-8e00-d469d48ffc14" />

## Setting up the Provider

Now, with the API key and Shared secret, you can continue to create the provider.

## If you are a User

Simply enter your API key, Shared Secret, Username, and Password whenever prompted. You shouldn't need to enter it again for a while after you enter it once.

## If you are a Developer

You will need to do the following to start proper initialization

1. Create and Load [MusicSettings](https://github.com/TigersUniverse/MusicPresence/wiki/Manage-MusicSettings)
2. Check if the user has already authenticated with Lastfm (LastfmUser)
    + If not, ask for their Client ID and Authenticate
    + If so, Authenticate the AccessToken

> [!CAUTION]
>
> **NEVER** store the Username or Password. It is NOT necessary!

Below shows what the workflow would look like using the DefaultMusicSettings.

```cs
// Create Lastfm Provider
MusicObject musicObject = new MusicObject(new LastfmProvider());

// Temporary variables
string? key = null;
string? secret = null;
string? username = null;
string? password = null;
// If our API key or Shared Secret are null, we need to get that information
if (string.IsNullOrEmpty(musicObject.Settings.LastfmKey) ||
    string.IsNullOrEmpty(musicObject.Settings.LastfmSecret) ||
    musicObject.Settings.LastfmUser == null)
{
    // Collect Key from User
    key = "USER_INPUT_KEY";
    // Collect Secret from User
    secret = "USER_INPUT_SECRET";
    // Update Settings
    musicObject.Settings.LastfmKey = key;
    musicObject.Settings.LastfmSecret = secret;
    // Save Settings
    musicObject.Settings.SaveMusicSettings();
}
// If our LastfmUser is null, then collect the user's username and password
if (musicObject.Settings.LastfmUser == null)
{
    username = "USER_INPUT_USERNAME";
    password = "USER_INPUT_PASSWORD";
}
// If the key is not null, and the secret is not null, and the username is not null, and the password is not null, then authenticate the LastfmUser
if(key != null && secret != null && username != null && password != null)
{
    // Authenticate the Lastfm provider
    LastUserSession lastUserSession =
        (LastUserSession) (await musicObject.Provider.Authenticate([key, secret, username, password]))!;
    // The callback will always be a LastUserSession (if there was no exception), save the token to our Settings
    musicObject.Settings.LastfmUser = lastUserSession;
    // Save the Settings
    musicObject.Settings.SaveMusicSettings();
}
// After authenticating, Initialize the MusicObject
MusicInitializationStatus status = musicObject.Initialize();
if (status == MusicInitializationStatus.NOT_AUTHORIZED)
{
    // Could be an Invalid Key/Secret, insufficient application permissions (user fault), incorrect LastfmUser, etc.
    throw new Exception("Failed to authenticate!");
}
// You can now update Lastfm with...
musicObject.Provider.UpdateStatus();
```