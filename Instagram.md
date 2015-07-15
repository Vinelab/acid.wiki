#### Introduction

One of the components to be displayed is an Instagram content. An Instagram content is either an Image or a Video, so it's a Media content.
Instagram provides an API for developers to access its content. 

#### Limitations

One of the major drawbacks with Instagram, is that it doesn't provide a mobile SDK. So the only way around this is to make API HTTPS requests.
In our case, we only need one call to fetch a Media detailed object, using the Media ID. Unfortunately, this request needs an authenticated token to be used, generated after one user logging in and granting the needed permissions. 

#### API

Instagram provides a documented API (https://instagram.com/developer/). In order to quickly try the different API requests, they provide also a console for that purpose (supporting also user login to get a valid access token).
	
We're aiming to fetch a certain Media details using the URL provided by the embed code, so we have the media shortcode not the media id. The end-point is https://instagram.com/developer/endpoints/media/#get_media_by_shortcode.	
For example: https://api.instagram.com/v1/media/shortcode/[shortcode]?access_token=[valid_access_token]
		
Since the fetching will be on the backend side to avoid the user's authentication process, the API enables us to use a client id instead of the access token parameter. 
Go to https://instagram.com/developer/clients/manage/ in order to generate one, proper to your application. 
After generating a valid client id, the request will look like this: https://api.instagram.com/v1/media/shortcode/[shortcode]?client_id=[valid_client_id]		
	
#### Media Object - Image

##### Content URL

		https://instagram.com/p/2OEXD-AJP7/
		
##### API Call

		GET https://api.instagram.com/v1/media/shortcode/2OEXD-AJP7?client_id=[valid_client_id]		
		
##### API Response

```json
{
	"meta":  {
    "code": 200
	},
	"data":  {
		"attribution": null,
		"tags":  [],
		"type": "image",
		"location":  {
			"latitude": 33.89646,
			"name": "Makdessi Spring Festival",
			"longitude": 35.48291,
			"id": 753867723
		},
		"comments":  {
			"count": 9,
			"data":  []
		},
		"filter": "Normal",
		"created_time": "1430656186",
		"link": "https://instagram.com/p/2OEXD-AJP7/",
		"likes":  {
			"count": 79,
			"data":  []
		},
		"images":  {
			"low_resolution":  {
				"url": "https://scontent.cdninstagram.com/hphotos-xpf1/t51.2885-15/s320x320/e15/11205851_362025980654074_1926374153_n.jpg",
				"width": 320,
				"height": 320
			},
			"thumbnail":  {
				"url": "https://scontent.cdninstagram.com/hphotos-xpf1/t51.2885-15/s150x150/e15/11205851_362025980654074_1926374153_n.jpg",
				"width": 150,
				"height": 150
			},
			"standard_resolution":  {
				"url": "https://scontent.cdninstagram.com/hphotos-xpf1/t51.2885-15/e15/11205851_362025980654074_1926374153_n.jpg",
				"width": 640,
				"height": 640
			}
		},
		"users_in_photo":  [],
		"caption":  {
			"created_time": "1430656186",
			"text": "Rfi2i Merlin",
			"from":  {
				"username": "nabilsouk",
				"profile_picture": "https://igcdn-photos-f-a.akamaihd.net/hphotos-ak-xfp1/t51.2885-19/10979583_346355848887141_225672436_a.jpg",
				"id": "202475035",
				"full_name": "نبيل سوق"
			},
			"id": "976737348052095312"
		},
		"user_has_liked": false,
		"id": "976737346181436411_202475035",
		"user":  {
			"username": "nabilsouk",
			"profile_picture": "https://igcdn-photos-f-a.akamaihd.net/hphotos-ak-xfp1/t51.2885-19/10979583_346355848887141_225672436_a.jpg",
			"id": "202475035",
			"full_name": "نبيل سوق"
		}
	}
}
```

#### Media Object - Video

##### Content URL

		https://instagram.com/p/35SxkoDJ7H/
		
##### API Call

		GET https://api.instagram.com/v1/media/shortcode/35SxkoDJ7H?access_token=[valid_access_token]
		
##### API Response

When fetching a Video details, the response is the same as fetching an Image details, having an additional array for the "videos".
Note that the media "type" will be "video" instead of "image".
		
```json
"videos":  {
	"low_bandwidth":  {
		"url": "https://scontent.cdninstagram.com/hphotos-xaf1/t50.2886-16/11538903_845675268849135_720748683_s.mp4",
		"width": 480,
		"height": 480
	},
	"standard_resolution":  {
		"url": "https://scontent.cdninstagram.com/hphotos-xaf1/t50.2886-16/11538370_371366489737378_35602007_n.mp4",
		"width": 640,
		"height": 640
	},
	"low_resolution":  {
		"url": "https://scontent.cdninstagram.com/hphotos-xaf1/t50.2886-16/11538903_845675268849135_720748683_s.mp4",
		"width": 480,
		"height": 480
	}
}
```

#### Instagram UI Element

A native embedded Instagram media will look something like this: 

![](http://s6.postimg.org/nupdjxqqp/acid_embed_insta_view.jpg)


#### Display Data-Types

Since we took the responsibility of displaying an Instagram media natively, we chose the attributes we need to complete this task. Here's a list of it with a brief description about the usage of each one.
	
#####	type
Used to distinguish between the 2 types of media. It could be either `image` or `video`.
			
##### images
It's an array of 3 types of image-objects: `low_resolution`, `thumbnail` and `standard_resolution`. The proper resolution will be used depending on the device's resolution/density and the UI design implemented. In case of a `video` media, the image is the video's thumbnail.
Each image-object contains the image `url`, `width` and `height`.
Keep in mind that an Instagram media is a square!
			
##### videos
It's an array of 3 types of MP4 video-objects: `low_bandwidth`, `standard_resolution` and `low_resolution`. The proper video is used in case the requirements of the app apply to play the media video in-app (whether above the thumbnail or in another page).
Each video-object contains the video stream `url`, `width` and `height`.
			
##### caption
The caption object contains the `text` - input by the creator of the media - caption of the media image or video.
If the media was posted without a caption, the object will be null.
			
##### tags
It's an array of the text tags inside the caption. This is used in case the developer wants to highlight the hashtags of the caption.
			
##### location
It's an object describing the media location set by the creator containing details about the location (`latitude`, `longitude`, `name` and `id`).
If the media was posted without setting a location, the object will be null.
			
##### link
The public link of the media, used for redirection when the app user clicks to open the Instagram media listed.
			
##### created_time
This is the UNIX timestamp of when the media was posted by its creator. The timestamp can be easily converted to the current device's timezone and displayed following the UI design format.
			
##### id
The media ID won't be used for now, but it's always good to have the ID!
			
##### user
The user object will hold the media creator's `username`, `profile_picture` url, `id` and his `full_name`. The user object does not contain any indication if it's a verified one or not like Twitter. The username has a limit of 30 characters.
			
##### comments & likes
The `comments` and `likes` objects hold the comments/likes made on the current media. Both objects contain two elements: the `count` and the `data` (the actual comments/likes array list). Usually the embed media only displays the count of comments and likes, therefore the `count` element is the only useful value for these 2 objects.