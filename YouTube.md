#### Introduction

Displaying a YouTube video natively in a mobile app couldn't get much easier. The guys behind the wheels made it very simple and straight forward for developers to implement an embedded video player for both Android and iOS. 
The mobile player will not provide any YouTube app user actions to our app user. It is only used to display a certain video. Redirecting our app user will be done manually, whether it is to the installed YouTube app, or to a browser. 

#### API

Google provides a detailed description on how to implement the embedded video player on [Android](https://developers.google.com/youtube/android/player/) and on [iOS](https://developers.google.com/youtube/v3/guides/ios_youtube_helper).

#### Console Registration

First, the developers must register their application in the [Google Developers Console](https://console.developers.google.com/). After activating the "YouTube Data API" and creating "Public API access" keys for both Android and iOS, following [these steps](https://developers.google.com/youtube/android/player/register), the developers are all set to download the libraries and start the implementation!

#### Platform Specific

##### Android

The Android devs should feel more excited than the others, because the YouTube Android library is a rich one. It offers a number of views, all intended to display a video in different ways. Not to mention the ability to customize the player's controls. The player have a similar feeling to the native YouTube app, when it comes to taping on the video to expand the controls (redirection to the YouTube app, HQ, full screen, seekbar etc.)

##### iOS

The important difference here is that the iOS embedded player is a UIWebView component. The controls are not part of the player. Tapping on the player will only trigger the play/pause actions. The developers can fully customize the controls and set it according to the UI design. Not to forget that the library provides callbacks such as playback state changes and playback errors. The limitations of the library are described [here](https://developers.google.com/youtube/v3/guides/ios_youtube_helper#best-practices-and-limitations). 
In our case, we will custom the controls like the YouTube ones, in order to give the native look to the player.

#### Playing a Video

Once the application is registered, and the libraries are hooked, the developers can easily add the player component. All the data needed to play a video is the video's YouTube ID. 
For example, in order to play this video https://www.youtube.com/watch?v=DAMUbo6it4k, the ID is **DAMUbo6it4k**.

#### Video Thumbnails

In case the UX team decided to only display the video's thumbnail instead of an actual player, [here's](http://stackoverflow.com/questions/2068344/how-do-i-get-a-youtube-video-thumbnail-from-the-youtube-api) how to access those resources using only the video's ID.

#### Remarks

In the current version 3 of the API, the daily free quota is 50,000,000 units per day. A unit is described by Google as [following](https://developers.google.com/youtube/v3/getting-started#quota). It's not obvious what is the cost to playback a video using the API, so this is to be clarified.

UI/UX wise, we only need to play the video, without any further actions (The full screen option is a must though). In Android, there's a in-player button to open the video outside the app (via Intent). In iOS, this can be easly done, since the video's URL can be generated using its ID.