# Table of Contents
1. [Google Directions API](#google-directions-api)
2. [Spotify API](#spotify-api)
3. [Microsoft App Center](#microsoft-app-center)
4. [Okta](#okta)

# Google Directions API
The code is using Google's API for GPS directions. To enable that functionality, you'll need to put an API key in the following locations:

* [GPSManager.cs line 37](https://github.com/HGTP/hgtp-capstone/blob/95cfa3ac466fcbf76f0fc0afb6358fefdf63611c/gestr-app/RevisedGestrApp/RevisedGestrApp/RevisedGestrApp.Android/Services/GPS/GPSManager.cs#L37)

## Set up in Cloud Console
1. Go to [The Directions API overview](https://developers.google.com/maps/documentation/directions/overview)
2. Follow Set up in Cloud Console link
3. Follow instructions on the page to get an API key

# Spotify API
The code is using Spotify's API. To enable that functionality, you'll need to put a client id in the following locations:

* [SpotifyManager.cs line 58](https://github.com/HGTP/hgtp-capstone/blob/95cfa3ac466fcbf76f0fc0afb6358fefdf63611c/gestr-app/RevisedGestrApp/RevisedGestrApp/RevisedGestrApp.Android/Services/Music/SpotifyManager.cs#L58)
* [SpotifyManager.cs line 67](https://github.com/HGTP/hgtp-capstone/blob/95cfa3ac466fcbf76f0fc0afb6358fefdf63611c/gestr-app/RevisedGestrApp/RevisedGestrApp/RevisedGestrApp.Android/Services/Music/SpotifyManager.cs#L67)
* [SpotifyManager.cs line 133](https://github.com/HGTP/hgtp-capstone/blob/95cfa3ac466fcbf76f0fc0afb6358fefdf63611c/gestr-app/RevisedGestrApp/RevisedGestrApp/RevisedGestrApp.Android/Services/Music/SpotifyManager.cs#L133)

**Note:** When using the Spotify Developer services you have to agree to the terms of use, make sure your version of the app follows them! This version has an attempt at it, but there is always more that can be done. 

## Getting a Spotify Client ID
Follow these steps to create a Spotify Developer Application and get the required Spotify client id:
1. Go to [the Spotify Developer Dashboard](https://developer.spotify.com/dashboard/login)
2. If you don't have an existing Spotify account you'll need to make one
3. Follow the instructions listed on the application page

# Microsoft App Center
The code is using Microsoft's App Center for analytics. Read more [here](https://docs.microsoft.com/en-us/appcenter/sdk/analytics/android). To enable that functionality, you'll need to put an api key in the following locations:

* [MainActivity.cs line 37](https://github.com/HGTP/hgtp-capstone/blob/95cfa3ac466fcbf76f0fc0afb6358fefdf63611c/gestr-app/RevisedGestrApp/RevisedGestrApp/RevisedGestrApp.Android/MainActivity.cs#L54)

## Set up in App Center
1. Go to the [App Center](https://appcenter.ms/) and create an account if you don't have one
2. Create an app, and copy the app secret generated into the code. See this guide for detailed directions: [Microsoft Android App Center Guide](https://docs.microsoft.com/en-us/appcenter/sdk/getting-started/android)

# Okta
Please see the [Auth page](https://github.com/HGTP/hgtp-capstone/wiki/Auth#auth) for more detailed information.
