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
Update: During development, we've noticed that we can replace [post_id] with [page_id]_[post_id]. This way, the Graphe API will return more uniform objects, different a bit than its listed docs, but way better to use in the Facebook case.


#### Post Object

We're looking at 5 types that we're gonna support here, using v2.3: [status](https://developers.facebook.com/docs/graph-api/reference/v2.3/status), [photo](https://developers.facebook.com/docs/graph-api/reference/v2.3/photo), [video](https://developers.facebook.com/docs/graph-api/reference/2.3/video), [link](https://developers.facebook.com/docs/graph-api/reference/v2.3/link) and an [event](https://developers.facebook.com/docs/graph-api/reference/v2.3/event). For each type we will list an example response, and give the new useful attributes some definitions.

One important note is to add *metadata=1* as a query parameter when making the API call in order to receive the type of the post object. If it wasn't set, it's not possible to tell what type of Facebook content to display.
Update: Once we used the [page_id]_[post_id] pattern in our API requests, the returned objects now contain the `type` field, so we don't need this workaround anymore.

##### Status

A Facebook status is a text message posted in a profile or a page feed.

```json
{
    "id": "1600885026851099_1601161930156742",
    "from": {
        "name": "Nabil edzz edzz",
        "category": "Comedian",
        "id": "1600885026851099"
    },
    "message": "Welcome everyone! I'm here to #entertain you all :D",
    "story": "Nabil edzz edzz was feeling cool at Vinelab — feeling cool at Vinelab.",
    "story_tags": {},
    "actions": [],
    "privacy": {},
    "place": {
        "id": "399221763530403",
        "name": "Vinelab",
        "location": {
            "city": "Beirut",
            "country": "Lebanon",
            "latitude": 33.895378831341,
            "longitude": 35.503820199307
        }
    },
    "type": "status",
    "status_type": "mobile_status_update",
    "created_time": "2015-06-17T12:29:06+0000",
    "updated_time": "2015-07-21T10:02:08+0000",
    "is_hidden": false,
    "is_expired": false,
    "likes": {},
    "comments": {}
}
```

`id` is the concatenation of the [page_id] and the [post_id].

`from` is an object containing details about the profile that posted this status, like `name`, `id` and `category`. To fetch the page's profile picture, we only need the `id`, for example: graph.facebook.com/1600885026851099/picture?type=[type].

`message` is the String message of the status.

`place` is an object reflecting the location associated with the status. It contains the place `name` and `location` object.

`type` indicating the type of the post.

`created_time` is the String UTC time when the post was created.

`updated_time` is the String UTC time when the post was last updated.

![](http://s1.postimg.org/lho2tisbz/android_fb_view_status.jpg)


##### Link

It's basically a link shared on the feed.

```json
{
    "id": "1600885026851099_1617709525168649",
    "from": {
        "name": "Nabil edzz edzz",
        "category": "Comedian",
        "id": "1600885026851099"
    },
    "message": "Two legends reunited!",
    "picture": "https://fbexternal-a.akamaihd.net/safe_image.php?d=AQAWX9E0cVDXo3qM&w=130&h=130&url=http%3A%2F%2Fi.ytimg.com%2Fvi%2FhUYzQaCCt2o%2Fmaxresdefault.jpg&cfs=1",
    "link": "https://www.youtube.com/watch?v=hUYzQaCCt2o",
    "source": "https://www.youtube.com/embed/hUYzQaCCt2o?autoplay=1",
    "name": "Roger Waters + David Gilmour: Comfortably Numb, Live, O2 Arena 2011",
    "caption": "youtube.com",
    "description": "David Gilmour joining Roger Waters on The Wall to perform 'Comfortably Numb' at London's O2, May, 2011.",
    "icon": "https://www.facebook.com/images/icons/post.gif",
    "actions": [],
    "privacy": {},
    "type": "video",
    "status_type": "shared_story",
    "created_time": "2015-08-06T11:28:20+0000",
    "updated_time": "2015-08-06T11:28:20+0000",
    "is_hidden": false,
    "is_expired": false,
    "likes": {},
    "comments": {}
}
```

`message` is the String message the author posted alongside the link.

`picture` is the URL to the thumbnail image of the link.

`link` is the URL of the linked shared.

`description` is the String summary of the link, as taken from the site's description or meta tag.

`name` is the String title of the link, as taken from the site's title or meta tag.

Note that if the Link shared is a video link (like a YouTube link for example), the post type returned is `video`. Therefor, for each `video` type, a check should be made on the `status_type` key/value. If the value is `shared_story`, than this is a `link`, and we're gonna add a play icon on top of the link's thumbnail.

![](http://s16.postimg.org/4obisbp8l/android_fb_view_link.jpg)

##### Photo

It represents a single photo posted on the profile of a user or a page. Adding multiple photos in a post will result in a type status with no indication of the photos by the API.

```json
{
    "id": "1600885026851099_1601181660154769",
    "from": {
        "name": "Nabil edzz edzz",
        "category": "Comedian",
        "id": "1600885026851099"
    },
    "message": "The Palm Island",
    "story": "Nabil edzz edzz at Vinelab",
    "story_tags": {},
    "picture": "https://fbcdn-sphotos-g-a.akamaihd.net/hphotos-ak-xat1/v/t1.0-9/s130x130/11148425_1601181660154769_8443608761170906053_n.jpg?oh=5a1ebb7c98b6466f990bcf2f65cbc8fa&oe=564F14C0&__gda__=1448338539_2dbd30d1551bf86b0803a40fa7e9d481",
    "link": "https://www.facebook.com/1600885026851099/photos/a.1601179790154956.1073741828.1600885026851099/1601181660154769/?type=1",
    "name": "My first album!",
    "icon": "https://www.facebook.com/images/icons/photo.gif",
    "actions": [],
    "privacy": {},
    "place": {
        "id": "399221763530403",
        "name": "Vinelab",
        "location": {
            "city": "Beirut",
            "country": "Lebanon",
            "latitude": 33.895378831341,
            "longitude": 35.503820199307
        }
    },
    "type": "photo",
    "status_type": "added_photos",
    "object_id": "1601181660154769",
    "created_time": "2015-06-17T13:37:03+0000",
    "updated_time": "2015-06-17T13:37:03+0000",
    "is_hidden": false,
    "is_expired": false,
    "likes": {},
    "comments": {}
}
```

`message` is the String caption of the photo, if set.

`picture` is the URL of the 100px wide representation of this photo.

`link` is the URL of the photo on Facebook.

`name` is the String name of the photo album.

![](http://s10.postimg.org/dabzn4p4p/android_fb_view_photo.jpg)

##### Video

It represents a video posted on the profile of a user or a page. When embedding a video whether by selecting "embed post" or "embed video" will result in the same object. 

```json
{
    "id": "1600885026851099_1612735388999396",
    "from": {
        "name": "Nabil edzz edzz",
        "category": "Comedian",
        "id": "1600885026851099"
    },
    "message": "Ga333",
    "story": "Nabil edzz edzz at Vinelab",
    "story_tags": {},
    "picture": "https://fbcdn-vthumb-a.akamaihd.net/hvthumb-ak-xat1/v/t15.0-10/s130x130/11331362_1612735582332710_723685294_n.jpg?oh=9ee0123cef23f264c42219a89fa4a98b&oe=564A59CD&__gda__=1448613453_7e94952f8e21a0cebee67fcd8002ddcc",
    "link": "https://www.facebook.com/1600885026851099/videos/1612735388999396/",
    "source": "https://video.xx.fbcdn.net/hvideo-xpt1/v/t42.1790-2/11716391_1612735508999384_1852642627_n.mp4?efg=eyJybHIiOjMwMCwicmxhIjo1MTJ9&oh=42975522a50acc6a1190874bb5bfa807&oe=55C5ADF0",
    "name": "This is the video title",
    "properties": [],
    "icon": "https://www.facebook.com/images/icons/video.gif",
    "actions": [],
    "privacy": {},
    "place": {
        "id": "399221763530403",
        "name": "Vinelab",
        "location": {
            "city": "Beirut",
            "country": "Lebanon",
            "latitude": 33.895378831341,
            "longitude": 35.503820199307
        }
    },
    "type": "video",
    "status_type": "added_video",
    "object_id": "1612735388999396",
    "created_time": "2015-07-22T11:59:46+0000",
    "updated_time": "2015-07-22T11:59:46+0000",
    "is_hidden": false,
    "is_expired": false,
    "likes": {},
    "comments": {}
}
```

`message` is the String caption of the video, if set.

`picture` is the URL of the thumbnail picture of this video.

`link` is the URL of the photo on Facebook.

`name` is the String title of the video.

![](http://s11.postimg.org/mhdwaw76b/android_fb_view_video.jpg)

##### Event

It represents a Facebook event created. Note that in case of an event, we are forced to make another Graph call by using the post_id only and setting the missing keys. In our case: start_time, end_time, is_time_only, place and `cover`.

```json
{
    "id": "1600885026851099_1453969261579580",
    "from": {
        "name": "Nabil edzz edzz",
        "category": "Comedian",
        "id": "1600885026851099"
    },
    "story": "Nabil edzz edzz created an event.",
    "story_tags": {},
    "picture": "https://scontent.xx.fbcdn.net/hphotos-xtf1/v/t1.0-9/c39.0.130.130/p130x130/11800279_1617711795168422_6664817205831240864_n.jpg?oh=d71d0d74cff625e2e6ef471580fe9c2e&oe=564303DC",
    "link": "https://www.facebook.com/events/1453969261579580/",
    "name": "This is a far away event!",
    "caption": "This is a far away event!",
    "description": "Eddzzzz Edzzz fever",
    "icon": "https://www.facebook.com/images/icons/event.gif",
    "actions": [],
    "privacy": {},
    "type": "event",
    "status_type": "created_event",
    "object_id": "1453969261579580",
    "created_time": "2015-08-06T11:43:06+0000",
    "updated_time": "2015-08-06T11:43:06+0000",
    "is_hidden": false,
    "subscribed": true,
    "is_expired": false,
    "likes": {},
    "comments": {}
}
```

```
{
    "start_time": "2017-01-18T16:35:00+0200",
    "end_time": "2017-01-18T19:35:00+0200",
    "is_date_only": false,
    "cover": {
        "cover_id": "1617711795168422",
        "offset_x": 0,
        "offset_y": 0,
        "source": "https://scontent.xx.fbcdn.net/hphotos-xfp1/t31.0-8/s720x720/11856416_1617711795168422_6664817205831240864_o.jpg",
        "id": "1617711795168422"
    },
    "place": {
        "name": "Vinelab",
        "location": {
            "city": "Beirut",
            "country": "Lebanon",
            "latitude": 33.895378831341,
            "longitude": 35.503820199307
        },
        "id": "399221763530403"
    },
    "id": "1453969261579580"
}
```

`link` is the direct link of the event's page.

`name` is the String name of the event.

`description` is the String long-form description of the event.

`start_time` is the String UTC start time of the event.

`end_time` is the String UTC end time of the event, if it was set by the owner.

`is_date_only` is the Boolean indicating whether the event only has a date specified, but no time.

`cover` is the object containing the cover-image URL of the event, if set.

`place` is the event's place, not the location associated with the post in this case.

![](http://s4.postimg.org/vlxlea3st/android_fb_view_event.jpg)