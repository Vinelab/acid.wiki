#### Introduction

Facebook is the rank 1 social network in the world. It has over 1 billion registered accounts. That's what makes it very important to use Facebook posts inside digital content. With Facebook, you can embed public posts from a personal profile or a page. And it is very easy to be done on the web. Let's see how we can do so natively on mobiles.


#### Facebook Post

Like it's defined in their [documentation](https://developers.facebook.com/docs/graph-api/reference/v2.3/post), a Post is "an individual entry in a profile's feed. The profile could be a user, page, app, or group". What matters for us here are the various types of a Post to be displayed: link, status, photo, video and event.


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

##### What are we looking at here?

In the rest we're gonna explain the type of data-objects we're gonna handle. Trying to display these different types is somehow tricky, because the objects differ. It's not like the Twitter or Instagram case. 
We've also noticed that not all the expected data in a object is received, so we will be trying to use a custom view for each type, and display the maximum data we have in order to cover the Facebook case.


#### Post Object

We're looking at 5 types that we're gonna support here: [status](https://developers.facebook.com/docs/graph-api/reference/v2.3/status), [photo](https://developers.facebook.com/docs/graph-api/reference/v2.3/photo), [video](https://developers.facebook.com/docs/graph-api/reference/2.3/video), [link](https://developers.facebook.com/docs/graph-api/reference/v2.3/link) and an [event](https://developers.facebook.com/docs/graph-api/reference/v2.3/event). For each type we will list an example response, and give the new useful attributes some definitions.

One important note is to add *metadata=1* as a query parameter when making the API call in order to receive the type of the post object. If it wasn't set, it's not possible to tell what type of Facebook content to display.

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

`id` is the String ID of the status.

`from` is an object containing details about the profile that posted this status, like `name`, `id` and `category` and `id`. To fetch the page's profile picture, we only need the `id`, for example: graph.facebook.com/1600885026851099/picture?type=[type]

`message` is the String message of the status

`updated_time` is the String UTC time when the status was last updated.

`place` is an object reflecting the location associated with the status. It contains the place `name` and `location` object.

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

`created_time` is the String UTC time when the link was created.

`description` is the String summary of the link, as taken from the site's description or meta tag.

`icon` is the URL of the icon representing this type of feed.

`link` is the URL of the linked shared.

`message` is the String message the author posted alongside the link.

`name` is the String title of the link, as taken from the site's title or meta tag.

`picture` is the URL to the thumbnail image that is displayed by default.

##### Photo

It represents a single photo posted on the profile of a user or a page. Adding multiple photos in a post will result in a type status with no indication of the photos by the API.

```json
{
	"id": "1601130780159857", 
	"created_time": "2015-06-17T10:00:11+0000", 
	"from": {
		"name": "Nabil edzz edzz", 
		"category": "Comedian", 
		"id": "1600885026851099"
	}, 
	"height": 590, 
	"icon": "https://fbstatic-a.akamaihd.net/rsrc.php/v2/yz/r/StEh3RhPvjk.gif", 
	"images": [
		{
		  "height": 590, 
		  "source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/11412230_1601130780159857_573172844577078013_n.jpg?oh=0f9b742b734375873c98ca70c6a3a485&oe=562CDEC2", 
		  "width": 598
		}, 
		{
		  "height": 480, 
		  "source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/p480x480/11412230_1601130780159857_573172844577078013_n.jpg?oh=d95e85a638102d56612e0941c80f0afe&oe=56343D3C", 
		  "width": 486
		}, 
		{
		  "height": 320, 
		  "source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/p320x320/11412230_1601130780159857_573172844577078013_n.jpg?oh=ca27abc442da30a613842cbc2b4050e0&oe=56310366", 
		  "width": 324
		}, 
		{
		  "height": 540, 
		  "source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/p180x540/11412230_1601130780159857_573172844577078013_n.jpg?oh=e76250b5555eeca397f137d209be8e11&oe=55E7F9DB", 
		  "width": 547
		}, 
		{
		  "height": 130, 
		  "source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/p130x130/11412230_1601130780159857_573172844577078013_n.jpg?oh=5658a5c298e2c54a6d5c10c1465902fc&oe=55E7B309", 
		  "width": 131
		}, 
		{
		  "height": 225, 
		  "source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/p75x225/11412230_1601130780159857_573172844577078013_n.jpg?oh=30a198d6e7eca53025ab714cc268d312&oe=5625998A", 
		  "width": 228
		}
	], 
	"link": "https://www.facebook.com/1600885026851099/photos/a.1600894440183491.1073741827.1600885026851099/1601130780159857/?type=1", 
	"name": "Oh lord!", 
	"picture": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/s130x130/11412230_1601130780159857_573172844577078013_n.jpg?oh=02902c303375bc80f7dc95c56d724181&oe=55EC6B1A", 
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
	"source": "https://scontent.xx.fbcdn.net/hphotos-xta1/v/t1.0-9/11412230_1601130780159857_573172844577078013_n.jpg?oh=0f9b742b734375873c98ca70c6a3a485&oe=562CDEC2", 
	"updated_time": "2015-06-17T10:00:12+0000", 
	"width": 598, 
	"metadata": {
		"fields": [], 
		"type": "photo", 
		"connections": {}
	}
}
```

`height` is the height of this photo in pixels (unsigned int32)

`width` is the width of this photo in pixels (unsigned int32)

`images` is the array of the different representations of the photo. Each representation is a "Platform Image Source" object containing the `height`, `width` and image `source` URL.

`link` is the URL of the photo on Facebook.

`name` is the String caption provided by the user.

`picture` is the URL of the 100px wide representation of this photo.

`source` is the URL of the original photo added.

##### Video

It represents a video posted on the profile of a user or a page. When embedding a video whether by selecting "embed post" or "embed video" will result in the same object. 

```json
{
    "id": "1601250886814513", 
    "created_time": "2015-06-17T17:23:38+0000", 
    "description": "Teardrop!", 
    "format": [
        {
            "embed_html": "<iframe src=\"https://www.facebook.com/video/embed?video_id=1601250886814513\" width=\"130\" height=\"73\" frameborder=\"0\"></iframe>", 
            "filter": "130x130", 
            "height": 73, 
            "picture": "https://fbcdn-vthumb-a.akamaihd.net/hvthumb-ak-xta1/v/t15.0-10/s130x130/11331493_1601251046814497_81433111_n.jpg?oh=3b30e42b2230c5d7dcfc957b48d913bf&oe=5623588A&__gda__=1446084992_6d86a155a56c3a3e2ccb88d353812d54", 
            "width": 130
        }, 
        {
            "embed_html": "<iframe src=\"https://www.facebook.com/video/embed?video_id=1601250886814513\" width=\"480\" height=\"270\" frameborder=\"0\"></iframe>", 
            "filter": "480x480", 
            "height": 270, 
            "picture": "https://fbcdn-vthumb-a.akamaihd.net/hvthumb-ak-xta1/v/t15.0-10/s480x480/11331493_1601251046814497_81433111_n.jpg?oh=ab40a6747251d48e286f7ecd17c979e1&oe=55E739DF&__gda__=1441257429_a88fa5dda79d5780b2474ce55e78a08b", 
            "width": 480
        }, 
        {
            "embed_html": "<iframe src=\"https://www.facebook.com/video/embed?video_id=1601250886814513\" width=\"720\" height=\"405\" frameborder=\"0\"></iframe>", 
            "filter": "720x720", 
            "height": 405, 
            "picture": "https://fbcdn-vthumb-a.akamaihd.net/hvthumb-ak-xta1/v/t15.0-10/s720x720/11331493_1601251046814497_81433111_n.jpg?oh=ecf87b47235ea0e70ffc673282d60ae5&oe=55F97F90&__gda__=1441982618_80a98d18c7d67e3ece718de8cbd5b462", 
            "width": 720
        }, 
        {
            "embed_html": "<iframe src=\"https://www.facebook.com/video/embed?video_id=1601250886814513\" width=\"1280\" height=\"720\" frameborder=\"0\"></iframe>", 
            "filter": "native", 
            "height": 720, 
            "picture": "https://fbcdn-vthumb-a.akamaihd.net/hvthumb-ak-xta1/v/t15.0-10/11331493_1601251046814497_81433111_n.jpg?oh=58ea9c33c0b2cd954dfc05a4cad3394f&oe=55F1259E&__gda__=1442121501_5aa630d782ead7e3441935771c9dfc39", 
            "width": 1280
        }
    ], 
    "from": {
        "name": "Nabil edzz edzz", 
        "category": "Comedian", 
        "id": "1600885026851099"
    }, 
    "icon": "https://fbstatic-a.akamaihd.net/rsrc.php/v2/yD/r/DggDhA4z4tO.gif", 
    "picture": "https://fbcdn-vthumb-a.akamaihd.net/hvthumb-ak-xta1/v/t15.0-10/p128x128/11331493_1601251046814497_81433111_n.jpg?oh=f4519d75f008b4062c7f6990dd25b385&oe=562691CD&__gda__=1445584071_6944c3afcf43bbc979c156c032b9f7ee", 
    "source": "https://video.xx.fbcdn.net/hvideo-xpf1/v/t43.1792-2/10304291_1601250986814503_682634111_n.mp4?efg=eyJybHIiOjE1MDAsInJsYSI6MTAyNH0%3D&rl=1500&vabr=514&oh=24441473af2f8cb1b37d1692e2e67926&oe=55848F95", 
    "updated_time": "2015-06-17T17:23:44+0000",
    "metadata": {
        "fields": [], 
        "type": "video", 
        "connections": {}
    }
}
```

`format` is the array containing the different formats of the video. Each `format` is a "Video Format" object, holding the following details: `embed_html`, `filter`, `height`, `width` and `picture` (the thumbnail of the video for the current format).

`picture` is the URL for the thumbnail picture of the video.

`source` is the URL of the original video posted.

##### Event

It represents a Facebook event created. Note that the `cover` object containing the cover-image URL of the event is not being returned by the API.

```json
{
	"description": "It's the first edzz edzz fever thrown in the MENA region!", 
	"end_time": "2015-07-01T00:00:00+0300", 
	"is_date_only": false, 
	"name": "Edzz Edzz fever!", 
	"owner": {
		"name": "Nabil edzz edzz", 
		"category": "Comedian", 
		"id": "1600885026851099"
	}, 
	"start_time": "2015-06-30T21:00:00+0300", 
	"updated_time": "2015-06-17T10:14:49+0000", 
	"metadata": {
		"fields": [], 
		"type": "event", 
			"connections": {}
	}, 
	"id": "383336808535816"
}
```

`description` is the String long-form description of the event.

`end_time` is the String UTC end time of the event, if it was set by the owner.

`is_date_only` is the Boolean indicating whether the event only has a date specified, but no time.

`name` is the String name of the event.

`owner` is the same as `from`. It indicates the profile that created the event.

`start_time` is the String UTC start time of the event.