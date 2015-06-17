#### Introduction

Facebook is the rank 1 social network in the world. It has over 1 billion registered accounts. That's what makes it very important to use Facebook posts inside of online content. With Facebook, you can embed public posts from a personal profile or a page. And it is very easy to be done on the web. Let's see how we can do so natively on mobiles.

#### Facebook Post

Like it's defined in their [documentation](https://developers.facebook.com/docs/graph-api/reference/v2.3/post), a Post is "an individual entry in a profile's feed. The profile could be a user, page, app, or group". What matters for use here are the various types of a Post to be displayed: link, status, photo, video and offer.

#### Facebook API

As mobile developers, we never tried to communicate with the Facebook API directly. We're used to implement the Facebook SDK in our apps in order to access Facebook content.

#### Mobile SDK

The Facebook Mobile SDK is an advanced library that offers a lot for mobile developers, to engage with Facebook. It facilitates the login process, sharing and accessing timelines. 

##### What do we need?

In our case, we only need to fetch a public Post details. 

##### How can we use the SDK?

In the Post docs, the "Reading" section gives an idea how to fetch the needed details via SDK calls, a single request to be made using the Post ID.

##### Does it require the user's authentication?

Unfortunately yes. This is the obstacle here in both platforms. 
In Android, the app must have an active `Session` to access such info, which requires the app user's login.
In iOS, the app user must input his credentials for Facebook in the device's settings to execute the SDK request.

##### Does Facebook provide a native embed view?

No. And this is the reason why we have to make our own custom view in order to display a Facebook embedded Post.

#### Post Object

We're looking at 4 types that we're gonna support here: [status](https://developers.facebook.com/docs/graph-api/reference/v2.3/status), [photo](https://developers.facebook.com/docs/graph-api/reference/v2.3/photo), [video](https://developers.facebook.com/docs/graph-api/reference/2.3/video), [link](https://developers.facebook.com/docs/graph-api/reference/v2.3/link) and an [event](https://developers.facebook.com/docs/graph-api/reference/v2.3/event). For each type we will list an example response, and give the new useful attributes some definitions.

One important note is to add **metadata=1* as a query parameter when making the API call in order to receive the type of the post object. If it wasn't set, it's not possible to tell what type of Facebook content to display.

##### Status

A Facebook status is a text message posted in a profile or a page feed.

```json
{
	"id": "1601161930156742", 
	"from": {
		"name": "Nabil edzz edzz", 
		"category": "Comedian", 
		"id": "1600885026851099"
	}, 
	"message": "Welcome everyone! I'm here to #entertain you all :D", 
	"place": {
		"name": "Vinelab", 
		"location": {
			"city": "Beirut", 
			"country": "Lebanon", 
			"latitude": 33.8956667, 
			"longitude": 35.50396
		}, 
		"id": "399221763530403"
	}, 
	"updated_time": "2015-06-17T12:29:04+0000", 
	"metadata": {
		"fields": [], 
		"type": "status", 
		"connections": {}
	}
}
```

**id** is the String ID of the status.

**from** is an object containing details about the profile that posted this status, like `name`, `category` and `id`.

**message** is the String message of the status

**updated_time** is the String UTC time when the status was last updated.

**place** is an object reflecting the location associated with the status. It contains the place 'name' and 'location' object.

##### Link

It's basically a link shared on the feed.

```json
{
	"created_time": "2015-06-17T12:16:25+0000", 
	"description": "David Gilmour joining Roger Waters on The Wall to perform 'Comfortably Numb' at London's O2, May, 2011.", 
	"from": {
		"name": "Nabil edzz edzz", 
		"category": "Comedian", 
		"id": "1600885026851099"
	}, 
	"icon": "https://fbstatic-a.akamaihd.net/rsrc.php/v2/yD/r/aS8ecmYRys0.gif", 
	"link": "http://www.youtube.com/watch?v=hUYzQaCCt2o", 
	"message": "talking about a good afternoon", 
	"name": "Roger Waters + David Gilmour: Comfortably Numb, Live, O2 Arena 2011", 
	"picture": "https://fbexternal-a.akamaihd.net/safe_image.php?d=AQCAM0Wg68yONHYT&w=130&h=130&url=http%3A%2F%2Fi.ytimg.com%2Fvi%2FhUYzQaCCt2o%2Fmaxresdefault.jpg",
	"metadata": {
		"fields": [], 
		"type": "link", 
		"connections": {}
	}, 
	"id": "1601159926823609"
}
```

**created_time** is the String UTC time when the link was created.

**description** is the String summary of the link, as taken from the site's description or meta tag.

**icon** is the URL of the icon representing this type of feed.

**link* is the URL of the linked shared.

**message* is the String message the author posted alongside the link.

**name** is the String title of the link, as taken from the site's title or meta tag.

**picture** is the URL to the thumbnail image that is displayed by default.

#### Post UI Element