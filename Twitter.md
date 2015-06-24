#### Introduction

Ever since Twitter has made it possible to display fully functional tweets on a website in a simple way, we started seeing embedded tweets all around in online articles. A tweet can be a simple text. It can also contain a gallery of photos ([up to 4](https://support.twitter.com/groups/51-me/topics/210-photos-media/articles/20156423-posting-photos-on-twitter)), one GIF or even a single video. Twitter provides an API to access its content.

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

#### Tweet UI Element

Since this is the first version, we're gonna keep it simple. A native embedded tweet will look something like this: 

![](http://s6.postimg.org/l75wlcq01/tweet_screenshot.jpg)

As it shows, we will display the owner's info, the tweet text if any, and a preview of the tweet's media if added of any kind (a static preview, no video playback).

#### Twitter API Console

Twitter provides an [online console](https://dev.twitter.com/rest/tools/console) to explore its API, similar to the one provided by Instagram (powered by apigee). In order to check a tweet object, the API request to be made has the following format: https://api.twitter.com/1.1/statuses/show/[tweet_id].json.

#### Tweet Object

After checking the different tweet options, the tweet objects can be listed as 4. All tweet objects have the same structure, only the ones that contain some media will have an extra attribute.

##### Tweet with Geo and no media 

```json
{
  "created_at": "Tue Jun 16 09:39:49 +0000 2015",
  "id": 610743573676458000,
  "id_str": "610743573676457984",
  "text": "@mulkave exploring tweets for #acid https://t.co/Nia6hWkp8A",
  "source": "<a href=\"http://twitter.com\" rel=\"nofollow\">Twitter Web Client</a>",
  "truncated": false,
  "in_reply_to_status_id": null,
  "in_reply_to_status_id_str": null,
  "in_reply_to_user_id": 158660252,
  "in_reply_to_user_id_str": "158660252",
  "in_reply_to_screen_name": "mulkave",
  "user": {
    "id": 407598537,
    "id_str": "407598537",
    "name": "Nabil Souk",
    "screen_name": "NabilSouk",
    "location": "",
    "description": "",
    "url": null,
    "entities": {
      "description": {
        "urls": []
      }
    },
    "protected": false,
    "followers_count": 66,
    "friends_count": 86,
    "listed_count": 0,
    "created_at": "Tue Nov 08 08:43:24 +0000 2011",
    "favourites_count": 6,
    "utc_offset": 10800,
    "time_zone": "Jerusalem",
    "geo_enabled": false,
    "verified": false,
    "statuses_count": 136,
    "lang": "en",
    "contributors_enabled": false,
    "is_translator": false,
    "is_translation_enabled": false,
    "profile_background_color": "C0DEED",
    "profile_background_image_url": "http://abs.twimg.com/images/themes/theme1/bg.png",
    "profile_background_image_url_https": "https://abs.twimg.com/images/themes/theme1/bg.png",
    "profile_background_tile": false,
    "profile_image_url": "http://pbs.twimg.com/profile_images/378800000429697618/92527ba3a1b35f7465bb44a29ee79a83_normal.jpeg",
    "profile_image_url_https": "https://pbs.twimg.com/profile_images/378800000429697618/92527ba3a1b35f7465bb44a29ee79a83_normal.jpeg",
    "profile_link_color": "0084B4",
    "profile_sidebar_border_color": "C0DEED",
    "profile_sidebar_fill_color": "DDEEF6",
    "profile_text_color": "333333",
    "profile_use_background_image": true,
    "default_profile": true,
    "default_profile_image": false,
    "following": false,
    "follow_request_sent": false,
    "notifications": false
  },
  "geo": {
    "type": "Point",
    "coordinates": [
      34.4512173,
      35.8116313
    ]
  },
  "coordinates": {
    "type": "Point",
    "coordinates": [
      35.8116313,
      34.4512173
    ]
  },
  "place": {
    "id": "583bd538eb3129d1",
    "url": "https://api.twitter.com/1.1/geo/id/583bd538eb3129d1.json",
    "place_type": "country",
    "name": "Lebanon",
    "full_name": "Lebanon",
    "country_code": "LB",
    "country": "لبنان",
    "contained_within": [],
    "bounding_box": {
      "type": "Polygon",
      "coordinates": [
        [
          [
            35.0757711,
            33.054742
          ],
          [
            36.6232583,
            33.054742
          ],
          [
            36.6232583,
            34.6919892
          ],
          [
            35.0757711,
            34.6919892
          ]
        ]
      ]
    },
    "attributes": {}
  },
  "contributors": null,
  "is_quote_status": false,
  "retweet_count": 0,
  "favorite_count": 0,
  "entities": {
    "hashtags": [
      {
        "text": "acid",
        "indices": [
          30,
          35
        ]
      }
    ],
    "symbols": [],
    "user_mentions": [
      {
        "screen_name": "mulkave",
        "name": "Abed Halawi",
        "id": 158660252,
        "id_str": "158660252",
        "indices": [
          0,
          8
        ]
      }
    ],
    "urls": [
      {
        "url": "https://t.co/Nia6hWkp8A",
        "expanded_url": "https://github.com/Vinelab/acid",
        "display_url": "github.com/Vinelab/acid",
        "indices": [
          36,
          59
        ]
      }
    ]
  },
  "favorited": false,
  "retweeted": false,
  "possibly_sensitive": false,
  "possibly_sensitive_appealable": false,
  "lang": "en"
}
```
####  Tweet with Symbols

```json
{
  "created_at": "Wed Jun 24 10:10:44 +0000 2015",
  "id": 613650454870933504,
  "id_str": "613650454870933504",
  "text": "Testing Symbols $PESI $DOW $AAPL :)",
  "source": "<a href=\"http:\/\/twitter.com\" rel=\"nofollow\">Twitter Web Client<\/a>",
  "truncated": false,
  "in_reply_to_status_id": null,
  "in_reply_to_status_id_str": null,
  "in_reply_to_user_id": null,
  "in_reply_to_user_id_str": null,
  "in_reply_to_screen_name": null,
  "user": {
    "id": 218055079,
    "id_str": "218055079",
    "name": "Ibrahim H Kteish",
    "screen_name": "Bobj_c",
    "location": "Lebanon",
    "description": "iOS Dev.",
    "url": null,
    "entities": {
      "description": {
        "urls": [
          
        ]
      }
    },
    "protected": false,
    "followers_count": 125,
    "friends_count": 127,
    "listed_count": 10,
    "created_at": "Sun Nov 21 08:49:53 +0000 2010",
    "favourites_count": 2,
    "utc_offset": 10800,
    "time_zone": "Baghdad",
    "geo_enabled": true,
    "verified": false,
    "statuses_count": 205,
    "lang": "en",
    "contributors_enabled": false,
    "is_translator": false,
    "is_translation_enabled": false,
    "profile_background_color": "C0DEED",
    "profile_background_image_url": "http:\/\/abs.twimg.com\/images\/themes\/theme1\/bg.png",
    "profile_background_image_url_https": "https:\/\/abs.twimg.com\/images\/themes\/theme1\/bg.png",
    "profile_background_tile": false,
    "profile_image_url": "http:\/\/pbs.twimg.com\/profile_images\/3257953539\/96958f4e57f8134e283f9b3d3733bc79_normal.jpeg",
    "profile_image_url_https": "https:\/\/pbs.twimg.com\/profile_images\/3257953539\/96958f4e57f8134e283f9b3d3733bc79_normal.jpeg",
    "profile_link_color": "0084B4",
    "profile_sidebar_border_color": "C0DEED",
    "profile_sidebar_fill_color": "DDEEF6",
    "profile_text_color": "333333",
    "profile_use_background_image": true,
    "has_extended_profile": false,
    "default_profile": true,
    "default_profile_image": false,
    "following": null,
    "follow_request_sent": null,
    "notifications": null
  },
  "geo": null,
  "coordinates": null,
  "place": null,
  "contributors": null,
  "is_quote_status": false,
  "retweet_count": 0,
  "favorite_count": 0,
  "entities": {
    "hashtags": [
      
    ],
    "symbols": [
      {
        "text": "PESI",
        "indices": [
          16,
          21
        ]
      },
      {
        "text": "DOW",
        "indices": [
          22,
          26
        ]
      },
      {
        "text": "AAPL",
        "indices": [
          27,
          32
        ]
      }
    ],
    "user_mentions": [
      
    ],
    "urls": [
      
    ]
  },
  "favorited": false,
  "retweeted": false,
  "lang": "in"
}
```
##### Tweet with Photos

The difference with media tweets is in the `entities` object. Also there's an additional object called `extended_entities` containing the list of media.

```json
"extended_entities":  {
    "media":  [
       {
			"id": 613466166028189700,
			"id_str": "613466166028189697",
			"indices":  [
				11,
				33
			],
			"media_url": "http://pbs.twimg.com/media/CIN4OkvUwAE1gJr.jpg",
			"media_url_https": "https://pbs.twimg.com/media/CIN4OkvUwAE1gJr.jpg",
			"url": "http://t.co/aUimvNycPW",
			"display_url": "pic.twitter.com/aUimvNycPW",
			"expanded_url": "http://twitter.com/NabilSouk/status/613466167403884544/photo/1",
			"type": "photo",
			"sizes":  {
				"small":  {
					"w": 340,
					"h": 304,
					"resize": "fit"
				},
				"thumb":  {
					"w": 150,
					"h": 150,
					"resize": "crop"
				},
				"medium":  {
					"w": 403,
					"h": 361,
					"resize": "fit"
				},
				"large":  {
						"w": 403,
						"h": 361,
						"resize": "fit"
				}
			}	
		},
		{
			"id": 613466165755547600,
			"id_str": "613466165755547648",
			"indices":  [
				11,
				33
			],
			"media_url": "http://pbs.twimg.com/media/CIN4OjuUkAA6xwK.jpg",
			"media_url_https": "https://pbs.twimg.com/media/CIN4OjuUkAA6xwK.jpg",
			"url": "http://t.co/aUimvNycPW",
			"display_url": "pic.twitter.com/aUimvNycPW",
			"expanded_url": "http://twitter.com/NabilSouk/status/613466167403884544/photo/1",
			"type": "photo",
			"sizes":  {
				"medium":  {
					"w": 500,
					"h": 309,
					"resize": "fit"
				},
				"thumb":  {
					"w": 150,
					"h": 150,
					"resize": "crop"
				},
				"large":  {
					"w": 500,
					"h": 309,
					"resize": "fit"
				},
				"small":  {
					"w": 340,
					"h": 210,
					"resize": "fit"
				}
			}
		}
    ]
}
```

##### Tweet with Video

In the `extended_entities`, the `media` object will have a key `type` indicating `video`

```json
{
"entities": {
    "hashtags": [
      {
        "text": "acid",
        "indices": [
          19,
          24
        ]
      },
      {
        "text": "testing",
        "indices": [
          25,
          33
        ]
      }
    ],
    "symbols": [],
    "user_mentions": [],
    "urls": [],
    "media": [
      {
        "id": 610734393812848600,
        "id_str": "610734393812848641",
        "indices": [
          34,
          56
        ],
        "media_url": "http://pbs.twimg.com/ext_tw_video_thumb/610734393812848641/pu/img/mv3kJii0RAY0FDS0.jpg",
        "media_url_https": "https://pbs.twimg.com/ext_tw_video_thumb/610734393812848641/pu/img/mv3kJii0RAY0FDS0.jpg",
        "url": "http://t.co/ux9nTY6bYz",
        "display_url": "pic.twitter.com/ux9nTY6bYz",
        "expanded_url": "http://twitter.com/NabilSouk/status/610734477288054784/video/1",
        "type": "photo",
        "sizes": {
          "small": {
            "w": 340,
            "h": 340,
            "resize": "fit"
          },
          "thumb": {
            "w": 150,
            "h": 150,
            "resize": "crop"
          },
          "medium": {
            "w": 600,
            "h": 600,
            "resize": "fit"
          },
          "large": {
            "w": 720,
            "h": 720,
            "resize": "fit"
          }
        }
      }
    ]
  },
  "extended_entities": {
    "media": [
      {
        "id": 610734393812848600,
        "id_str": "610734393812848641",
        "indices": [
          34,
          56
        ],
        "media_url": "http://pbs.twimg.com/ext_tw_video_thumb/610734393812848641/pu/img/mv3kJii0RAY0FDS0.jpg",
        "media_url_https": "https://pbs.twimg.com/ext_tw_video_thumb/610734393812848641/pu/img/mv3kJii0RAY0FDS0.jpg",
        "url": "http://t.co/ux9nTY6bYz",
        "display_url": "pic.twitter.com/ux9nTY6bYz",
        "expanded_url": "http://twitter.com/NabilSouk/status/610734477288054784/video/1",
        "type": "video",
        "sizes": {
          "small": {
            "w": 340,
            "h": 340,
            "resize": "fit"
          },
          "thumb": {
            "w": 150,
            "h": 150,
            "resize": "crop"
          },
          "medium": {
            "w": 600,
            "h": 600,
            "resize": "fit"
          },
          "large": {
            "w": 720,
            "h": 720,
            "resize": "fit"
          }
        },
        "video_info": {
          "aspect_ratio": [
            1,
            1
          ],
          "duration_millis": 10455,
          "variants": [
            {
              "bitrate": 832000,
              "content_type": "video/mp4",
              "url": "https://video.twimg.com/ext_tw_video/610734393812848641/pu/vid/480x480/svOQRtsg94W66Zr0.mp4"
            },
            {
              "content_type": "application/dash+xml",
              "url": "https://video.twimg.com/ext_tw_video/610734393812848641/pu/pl/azx-E1kFU4FA2PD_.mpd"
            },
            {
              "content_type": "application/x-mpegURL",
              "url": "https://video.twimg.com/ext_tw_video/610734393812848641/pu/pl/azx-E1kFU4FA2PD_.m3u8"
            },
            {
              "bitrate": 832000,
              "content_type": "video/webm",
              "url": "https://video.twimg.com/ext_tw_video/610734393812848641/pu/vid/480x480/svOQRtsg94W66Zr0.webm"
            },
            {
              "bitrate": 320000,
              "content_type": "video/mp4",
              "url": "https://video.twimg.com/ext_tw_video/610734393812848641/pu/vid/240x240/qA00O7ouv0intIo-.mp4"
            },
            {
              "bitrate": 1280000,
              "content_type": "video/mp4",
              "url": "https://video.twimg.com/ext_tw_video/610734393812848641/pu/vid/720x720/a-ircgL-kc-uY47E.mp4"
            }
          ]
        }
      }
    ]
  }
}
```

##### Tweet with GIF

In the `extended_entities`, the `media` object will have a key `type` indicating `animated_gif`

```json
{
  "entities": {
    "hashtags": [
      {
        "text": "acid",
        "indices": [
          29,
          34
        ]
      }
    ],
    "symbols": [],
    "user_mentions": [],
    "urls": [],
    "media": [
      {
        "id": 610752067745919000,
        "id_str": "610752067745918976",
        "indices": [
          35,
          57
        ],
        "media_url": "http://pbs.twimg.com/tweet_video_thumb/CHnTxQvUsAAGDnT.png",
        "media_url_https": "https://pbs.twimg.com/tweet_video_thumb/CHnTxQvUsAAGDnT.png",
        "url": "http://t.co/4ycWcXkjtR",
        "display_url": "pic.twitter.com/4ycWcXkjtR",
        "expanded_url": "http://twitter.com/NabilSouk/status/610752069696360448/photo/1",
        "type": "photo",
        "sizes": {
          "small": {
            "w": 340,
            "h": 340,
            "resize": "fit"
          },
          "thumb": {
            "w": 150,
            "h": 150,
            "resize": "crop"
          },
          "medium": {
            "w": 500,
            "h": 500,
            "resize": "fit"
          },
          "large": {
            "w": 500,
            "h": 500,
            "resize": "fit"
          }
        }
      }
    ]
  },
  "extended_entities": {
    "media": [
      {
        "id": 610752067745919000,
        "id_str": "610752067745918976",
        "indices": [
          35,
          57
        ],
        "media_url": "http://pbs.twimg.com/tweet_video_thumb/CHnTxQvUsAAGDnT.png",
        "media_url_https": "https://pbs.twimg.com/tweet_video_thumb/CHnTxQvUsAAGDnT.png",
        "url": "http://t.co/4ycWcXkjtR",
        "display_url": "pic.twitter.com/4ycWcXkjtR",
        "expanded_url": "http://twitter.com/NabilSouk/status/610752069696360448/photo/1",
        "type": "animated_gif",
        "sizes": {
          "small": {
            "w": 340,
            "h": 340,
            "resize": "fit"
          },
          "thumb": {
            "w": 150,
            "h": 150,
            "resize": "crop"
          },
          "medium": {
            "w": 500,
            "h": 500,
            "resize": "fit"
          },
          "large": {
            "w": 500,
            "h": 500,
            "resize": "fit"
          }
        },
        "video_info": {
          "aspect_ratio": [
            1,
            1
          ],
          "variants": [
            {
              "bitrate": 0,
              "content_type": "video/mp4",
              "url": "https://pbs.twimg.com/tweet_video/CHnTxQvUsAAGDnT.mp4"
            }
          ]
        }
      }
    ]
  }
}
```

#### Display Data-Types

Since we have set our goal in terms of UI previously, here's a list of the needed data-types:

##### created_at

The UTC time (String) when this Tweet was created.

##### id

The Int64 tweet ID.

##### text

The UTF-8 text of the status update.

##### user

The `user` object contains info related to the tweet creator. It holds a large number of attributes. We will use the following: `id`, `name`, `screen_name`, `verified` (boolean indicating if the user is Twitter verified or not) and `profile_image_url`.

##### entities

The `entities` object will hold an indication of a media if any. All the media added will be listed in the `extended_entities`. We will only be using the `media` object if found.

The `media` holds the details of the preview photo we want to display. We are only concerned with the `media_url` attribute for now. To set the size of the photo needed for display, there's a `sizes` object indicating the possible resolutions. Each size has its own `width` and `height`, and the `resize` scale type. Adding :[size_name] in the end of the photo url is how to use this option.