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

We're looking at 4 types that we're gonna support here: [status](https://developers.facebook.com/docs/graph-api/reference/v2.3/status), [photo](https://developers.facebook.com/docs/graph-api/reference/v2.3/photo), [video](https://developers.facebook.com/docs/graph-api/reference/2.3/video), [link](https://developers.facebook.com/docs/graph-api/reference/v2.3/link) and an [event](https://developers.facebook.com/docs/graph-api/reference/v2.3/event). 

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

#### Post UI Element