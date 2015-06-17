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

#### Post UI Element




#### Post Object

We're looking at 4 types here starting v2.3: [status](https://developers.facebook.com/docs/graph-api/reference/v2.3/status), [photo](https://developers.facebook.com/docs/graph-api/reference/v2.3/photo), [video](https://developers.facebook.com/docs/graph-api/reference/2.3/video) and [offer](https://developers.facebook.com/docs/graph-api/reference/v2.3/offer).

##### Status

https://developers.facebook.com/docs/graph-api/reference/v2.3/status

```json
{
  "id": "1600889513517317", 
  "from": {
    "name": "Nabil edzz edzz", 
    "category": "Comedian", 
    "id": "1600885026851099"
  }, 
  "message": "Hello everybody!!! 3an tsawrouuuuuuuu?", 
  "updated_time": "2015-06-16T14:58:37+0000"
  "comments": {}, 
  "likes": {}
}
```

##### Photo

https://developers.facebook.com/docs/graph-api/reference/photo

```json
{
  "id": "900190373358102", 
  "created_time": "2015-05-22T16:48:44+0000", 
  "from": {
    "name": "Roger Waters", 
    "category": "Musician/Band", 
    "id": "101052049938609"
  }, 
  "height": 720, 
  "icon": "https://fbstatic-a.akamaihd.net/rsrc.php/v2/yz/r/StEh3RhPvjk.gif", 
  "images": [
    {
      "height": 2048, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xpa1/t31.0-8/11046542_900190373358102_9006893656849066171_o.jpg", 
      "width": 1365
    }, 
    {
      "height": 1440, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xpa1/t31.0-8/p960x960/11046542_900190373358102_9006893656849066171_o.jpg", 
      "width": 960
    }, 
    {
      "height": 1080, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xpa1/t31.0-8/p720x720/11046542_900190373358102_9006893656849066171_o.jpg", 
      "width": 720
    }, 
    {
      "height": 900, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xpa1/t31.0-8/p600x600/11046542_900190373358102_9006893656849066171_o.jpg", 
      "width": 600
    }, 
    {
      "height": 720, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xpa1/t31.0-8/p480x480/11046542_900190373358102_9006893656849066171_o.jpg", 
      "width": 480
    }, 
    {
      "height": 480, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xtp1/v/t1.0-9/p320x320/10425412_900190373358102_9006893656849066171_n.jpg?oh=263ab93d9d0a78bb622709cf5cd5082f&oe=55F5C811", 
      "width": 320
    }, 
    {
      "height": 540, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xtp1/v/t1.0-9/p180x540/10425412_900190373358102_9006893656849066171_n.jpg?oh=b7c0fef41fd276d44243a43e7f2adce0&oe=55ECF9AC", 
      "width": 360
    }, 
    {
      "height": 195, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xtp1/v/t1.0-9/p130x130/10425412_900190373358102_9006893656849066171_n.jpg?oh=dc44a24075ff17ea775161d073ed8fc5&oe=55F7027E", 
      "width": 130
    }, 
    {
      "height": 225, 
      "source": "https://scontent.xx.fbcdn.net/hphotos-xtp1/v/t1.0-9/p75x225/10425412_900190373358102_9006893656849066171_n.jpg?oh=7a08ec9f1806f534fb380b81a93bc872&oe=55EAA9FD", 
      "width": 150
    }
  ], 
  "link": "https://www.facebook.com/rogerwaters/photos/a.101083179935496.481.101052049938609/900190373358102/?type=1", 
  "name": "THE SIMPLE FACTS: A Dinner With NICK and ROGER\n\nROGER WATERS THE WALL will be presented around the globe for one night only, in thousands of selected cinemas on the evening of September 29th.\n\nFollowing the feature presentation, there will be a unique encore:\n\nYour chance to ask your questions to ROGER WATERS and NICK MASON. \n\nThe PINK FLOYD rhythm section will reunite over the breaking of bread and the answering of questions sent in by you, the fans. ROGER WATERS and NICK MASON, two of the original members of Pink Floyd, will convene for what is sure to be a memorable reunion. In the hopes of having a few laughs, and, in response to your questions, they will rummage through the overstuffed cupboard of skeletons and faulty recollections, hopefully using the opportunity to clear up some of the mysteries before old Father Time, and Davy Jones Locker claim their due, and All That You Touch and All That You See, slides ungentle, into that dark night.\n\nMaybe for the last time, straight from the horse’s mouth, from the engine room, from the endless toil of stoking the great boilers, leaning weary on their shovels, THE RHYTHM SECTION, their faces grimed with coal dust, lined but open, mopping their honest brows with colorful kerchiefs. NICK and ROGER bring you…..\n\nTHE SIMPLE FACTS!\n\nDo you have a question? If you do follow the instructions below and it VERY WELL may make it into the program shown in a CINEMA NEAR YOU, on September the 29th!\n\n1. Visit http://rogerwatersthewall.com/question.php\n2. Ask your question before 9AM EST on Wednesday 27 May", 
  "picture": "https://scontent.xx.fbcdn.net/hphotos-xtp1/v/t1.0-9/s130x130/10425412_900190373358102_9006893656849066171_n.jpg?oh=efca3a884768e6307bb64780920177bf&oe=55F2096D", 
  "source": "https://scontent.xx.fbcdn.net/hphotos-xpa1/t31.0-8/s720x720/11046542_900190373358102_9006893656849066171_o.jpg", 
  "updated_time": "2015-05-23T01:49:53+0000", 
  "width": 479, 
  "comments": {}, 
  "likes": {}
}
```