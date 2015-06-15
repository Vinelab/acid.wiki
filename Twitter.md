#### Introduction

Ever since Twitter has made it possible to display fully functional tweets on a website in a simple way, we started seeing embedded tweets all around in online articles. A tweet can be a simple text. It can also contain an image or a gallery of images. Twitter provides an API to access its content.

#### Twitter API

If you ever tried to work with the Twitter API, you must know how complicated it is to establish the authentication process in order to fetch the required data your product needs. In terms of mobile, it would be a mess for both developers and users if you try to implement this behavior for simple Twitter usability. That's why a 3rd party library or a mobile SDK is always a better idea.

#### Mobile SDK - Fabric

Previously, iOS devs used to brag about having a Twitter Kit used to implement Twitter functionalities in their apps. While Android devs always complained because Twitter had no signs of a mobile SDK for them to use. We had to use 3rd party libraries for that reason, like the powerful [twitter4j library](http://twitter4j.org/en/index.html).
Well guess what? Twitter has been working for a while, and we now have a native mobile SDK for both Android and iOS. All hail [Fabric](https://get.fabric.io/).

##### What do we want?

We want to display an embedded tweet in a native way. We have both the tweet html code and ID.

##### How can we use Fabric?

Fabric provides the developers of both platforms with native views in order to display a Tweet object. It's also possible to fetch the Tweet object using only the Tweet ID using a single request. 
Here's an [Android example](https://dev.twitter.com/twitter-kit/android/show-tweets) of that.

##### Does it require the user's authentication?

No it does not! Which makes it a great solution for fast native embedding.

##### Does the embedded tweet offer user actions?

Unfortunately it doesn't. The Tweet UI element offered by Fabric is still a basic one. It can display the full tweet details (like if the owner verified for instance), but it does not show anything related to retweets and tweet-replies. Revising the whole Fabric SDK, the retweet/reply actions are still missing from the whole library, it's not supported YET!

##### Are we going to use Fabric?

Since the retweet/reply actions are missing, why limit ourselves with a predefined UI element by the SDK, when we can create our own fully custom UI element? It's always good to us to implement custom views, in order to maintain  certain flexibility and independency. 
Regarding fetching the Tweet object, Fabric can still be useful for that purpose. Yet, since we chose to send the Facebook and Instagram objects with our backend response, we'll apply that too for Twitter. This will also enhance our user experience, to avoid keeping a user waiting to load an embedded tweet while surfing a certain content.

##### What about retweet/reply actions?

Well the users have to wait to have those for now. We're gonna start by loading an embedded tweet with a native look. Once the SDK offers more juice, we'll offer it for users later on.

#### Tweet Object

https://dev.twitter.com/overview/api/tweets

#### Display Data-Types