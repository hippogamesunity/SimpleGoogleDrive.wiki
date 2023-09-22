Welcome to the **Simple Google Drive** wiki!

### About
The asset consists of 2 parts: Google Sign-in and use of Google Drive API. So let's start!

### Features
* Cross-platform (Android, iOS, macOS, Windows, UWP, WebGL)
* Simple and flexible code
* Easy to learn with a lot of examples

### Background
I'm a developer of Pixel Studio, a cross-platform drawing app. I use Google Drive to allow users to sync their files across different platforms.
I was using Unity Google Drive before, a free asset made by Artyom Sovetnikov (Elring). Finally, I decided to make my own asset, with blackjack and hookers, of course. And stop using Unity Google Drive. There are a lot of reasons:
* The project is abandoned, the developer doesn't fix issues (they are auto closed by the bot)
* Very complicated and confusing code, high entry threshold
* Complicated authorization setup
* Native plugins and 3rd party libraries
* Strict mapping to Google Drive API, it's hard to modify or extend the code
* No support for Universal Windows Platform (UWP) due to outdated authorization method
* WebGL apps need to be restarted when performing Google auth

### Simple Google Sign-In
You need to purchase and import [Simple Google Sign-In](http://u3d.as/32YE) and follow setup steps descrived in [Wiki](https://github.com/hippogamesunity/SimpleGoogleSignIn/wiki). After obtaining an access token you can start using Google Drive API.

### Self-check
* You've created Google credentials with Google Drive API scope (`https://www.googleapis.com/auth/drive`)
* You can sign in with Google and obtaint an access token with Google Drive API scope (press `Sign-in` in the `Examples` scene)

### Google Drive API
Your entry point is `GoogleDrive` class. It contains core functions to work with Google Drive API. `GoogleDriveExtensions` provides extra methods that can't be related to core functions. The asset includes examples for all basic actions, just refer to `Examples` scene and scripts inside the `Examples` folder.

### Next steps
* Write a review on the Asset Store =)
* Send your app for review in `Google Cloud > APIs & Services > OAuth consent screen`. Google Drive API is a restricted scope, so your app will be limited (OAuth consent screen warning + OAuth user cap). It's not so easy as you may think, so be patient.

### Links
* [Simple Google Sign-In](http://u3d.as/32YE)
* [Google Drive API](https://developers.google.com/drive/api/reference/rest/v3)