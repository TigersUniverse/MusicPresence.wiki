This document guides you on how to create an initialize a Spotify provider. Users should be encouraged to use their own information for this step of the process.

## Creating the API Application

Spotify requires an API Application to be able to use their API. For this, you'll need to navigate to their [developer dashboard](https://developer.spotify.com/dashboard).

<img width="1900" height="440" alt="image" src="https://github.com/user-attachments/assets/ff846fb8-57d8-4be6-a796-403a71258220" />

Next, you'll click `Create app`, then fill out the following information

> [!CAUTION]
>
> + `Redirect URIs` **MUST** contain `http://127.0.0.1:1643/callback`
> + `Web API` **MUST** be selected

<img width="1887" height="951" alt="image" src="https://github.com/user-attachments/assets/52d0d92b-4b3d-43d2-a466-a64332c2d6ba" />

After you create your application, you will be directed to it's basic information page. From there, you will need the `Client ID` to continue forward.

## Setting up the Provider

Now that you have the Client ID, you can create your Spotify provider.

### If you are a User

Simply input your Client ID whenever the application asks you to. You shouldn't need to enter it again after you enter it once.

### If you are a Developer

You will need to do the following to start proper initialization

1. Create and Load [MusicSettings](https://github.com/TigersUniverse/MusicPresence/wiki/Manage-MusicSettings)
2. Check if the user has already authenticated with Spotify (SpotifyAccessToken)
  + If not, ask for their Client ID and Authenticate
  + If so, Authenticate the AccessToken

Below shows what the workflow would look like using the DefaultMusicSettings.

```cs
// Create Spotify Provider
MusicObject musicObject = new MusicObject(new SpotifyProvider());

// If there is no Client ID stored, then we need to load one
if (string.IsNullOrEmpty(musicObject.Settings.SpotifyClientId))
{
    // Collect Client ID from User
    string clientId = "USER_INPUT_CLIENT_ID_HERE";
    // Update the Client ID in the Settings
    musicObject.Settings.SpotifyClientId = clientId;
    // Save the Settings
    musicObject.Settings.SaveMusicSettings();
}
// If the Access Token does not exist, then Authenticate using our Client ID
if (musicObject.Settings.SpotifyAccessToken == null)
{
    // Call to the Provider to Authenticate with Spotify
    PKCETokenResponse accessToken = (PKCETokenResponse) (await musicObject.Provider.Authenticate([
        musicObject.Settings.SpotifyClientId
    ]))!;
    // The callback will always be a PKCETokenResponse (if there was no exception), save the token to our Settings
    musicObject.Settings.SpotifyAccessToken = accessToken;
    // Save the Settings
    musicObject.Settings.SaveMusicSettings();
}
// After authenticating, Initialize the MusicObject
MusicInitializationStatus status = musicObject.Initialize();
if (status == MusicInitializationStatus.NOT_AUTHORIZED)
{
    // Could be an Invalid Client ID, insufficient application permissions (user fault), incorrect AccessToken, etc.
    throw new Exception("Failed to authenticate!");
}
// You can now update Spotify with...
musicObject.Provider.UpdateStatus();
```