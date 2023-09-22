Welcome to the **Simple Google Drive** wiki! The asset consists of 2 parts: Google Sign-in and use of Google Drive API. So let's start!

### Features
* Cross-platform (Android, iOS, macOS, Windows, UWP, WebGL)
* Simple code
* Easy to learn with a lot of examples

### Background
I'm a developer of Pixel Studio, a cross-platform drawing app. I use Google Drive to allow users to sync their files across different platforms.
I was using **Unity Google Drive**, a free asset made by Artyom Sovetnikov (Elring).I find it very complicated and having high entry threshold. Moreover, the project is abandoned.

### Simple Google Sign-In
You need to purchase and import [Simple Google Sign-In](http://u3d.as/32YE) and follow setup steps descrived in [Wiki](https://github.com/hippogamesunity/SimpleGoogleSignIn/wiki). After obtaining an access token you can start using Google Drive API.

### Google Drive API
Your entry point is `GoogleDrive` class. It contains core functions to work with Google Drive API. `GoogleDriveExtensions` provides extra methods that can't be related to core functions. The asset includes examples for all basic actions, just refer to `Examples` scene and scripts inside the `Examples` folder.

### Links
* [Simple Google Sign-In](http://u3d.as/32YE)
* [Google Drive API](https://developers.google.com/drive/api/reference/rest/v3)