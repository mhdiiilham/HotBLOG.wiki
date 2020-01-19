# BASE URL
All API access is over HTTP and accessed from `http://35.225.248.174`. All data is sent and received as JSON.

# ERRORS
There are multiple errors that might happen, and this section is intended to capture all those error, the cause, and possibly some ways to resolve the issue.
### 500: Internal Server Error
* The server encountered an unexpected condition which prevented it from fulfilling the request.
### 409: Conflict
* Occur when Sign Up, this is because the email that user input are already exist at database. 
### 404: Not Found
* This error could happen when server could find the data that you ask.
### 400: Bad Request
* User validation error: Often happens on Sign Up. Require you to check whether you've sent correct data, all required fields were filled, and all validation passed. Change all fields causing error, and resend your data. Example message: fullname email and password is required, Password min length 6 and max 12.
### 401: Unauthorized
* This might happen when you try to access some endpoint that require authentication (such as create, update, etc)
### 403: Forbidden
* This happen when you want to delete and/or update some data that not belong to you.

# API REFERENCE
### **SIGN UP**
> **POST** /user/register

**Body:**
* fullname: _**REQUIRED**_
* email: _**REQUIRED**_
* password: _**REQUIRED**_

**Response:**

Status: 201
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlMWMwYmRhODYxOTg0MzhhMGZkZDg4ZiIsImVtYWlsIjoiYWRtaW5AaG90YmxvZy5jb20iLCJpYXQiOjE1Nzg4OTYzNDZ9.pbRYw-xiOK7aE4ONHumbS6T6q2fVRdoTHnUdcj0v4zA",
    "fullname": "admin hotblog"
}
```

### **SIGN IN**

> **POST** /user

**Body:**
* email: _**REQUIRED**_
* password: _**REQUIRED**_

**Response:**

Status: 202
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlMWMwYmRhODYxOTg0MzhhMGZkZDg4ZiIsImVtYWlsIjoiYWRtaW5AaG90YmxvZy5jb20iLCJpYXQiOjE1Nzg4OTYzNDZ9.pbRYw-xiOK7aE4ONHumbS6T6q2fVRdoTHnUdcj0v4zA",
    "fullname": "admin hotblog"
}
```

### **GET ARTICLES**

> GET /articles

**Response**

```json
[
  {
    "tags": [
      "singer",
      "uk",
      "british",
      "wiki"
    ],
    "_id": "5e21d1d89baa820f43d5c91d",
    "title": "Ellie Goulding",
    "content": "<p><strong>Elena Jane Goulding</strong>&nbsp;(<a href=\"https://en.wikipedia.org/wiki/Help:IPA/English\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">/ˈɡoʊldɪŋ/</a>&nbsp;<a href=\"https://en.wikipedia.org/wiki/Help:Pronunciation_respelling_key\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>GOHL-ding</em></a>; born 30 December 1986) is an English singer and songwriter. Her career began when she met record producers&nbsp;<a href=\"https://en.wikipedia.org/wiki/Starsmith\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Starsmith</a>&nbsp;and&nbsp;<a href=\"https://en.wikipedia.org/wiki/Frankmusik\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Frankmusik</a>, and she was later spotted by Jamie Lillywhite, who later became her manager and&nbsp;<a href=\"https://en.wikipedia.org/wiki/Artists_and_repertoire\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">A&amp;R</a>. After signing to&nbsp;<a href=\"https://en.wikipedia.org/wiki/Polydor_Records\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Polydor Records</a>&nbsp;in July 2009, Goulding released her debut&nbsp;<a href=\"https://en.wikipedia.org/wiki/Extended_play\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">extended play</a>,&nbsp;<a href=\"https://en.wikipedia.org/wiki/An_Introduction_to_Ellie_Goulding\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>An Introduction to Ellie Goulding</em></a>&nbsp;later that year.<a href=\"https://en.wikipedia.org/wiki/Ellie_Goulding#cite_note-1\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><sup>[1]</sup></a></p><p>In 2010, she became the second artist to top the&nbsp;<a href=\"https://en.wikipedia.org/wiki/BBC\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">BBC</a>'s annual&nbsp;<a href=\"https://en.wikipedia.org/wiki/Sound_of...\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Sound of...</a>&nbsp;poll and win the Critics' Choice Award at the&nbsp;<a href=\"https://en.wikipedia.org/wiki/2010_Brit_Awards\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Brit Awards</a>&nbsp;in the same year. She released her debut studio album,&nbsp;<a href=\"https://en.wikipedia.org/wiki/Lights_(Ellie_Goulding_album)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>Lights</em></a>, in 2010; it debuted at&nbsp;No. 1&nbsp;on the&nbsp;<a href=\"https://en.wikipedia.org/wiki/UK_Albums_Chart\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">UK Albums Chart</a>&nbsp;and has sold over 850,000 copies in the United Kingdom. In November 2010, the album was reissued as&nbsp;<em>Bright Lights</em>, which spawned two singles: a cover of&nbsp;<a href=\"https://en.wikipedia.org/wiki/Elton_John\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Elton John</a>'s \"<a href=\"https://en.wikipedia.org/wiki/Your_Song_(Ellie_Goulding_song)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Your Song</a>\" which was selected for the first John Lewis Christmas advert, reached&nbsp;No. 2&nbsp;on the&nbsp;<a href=\"https://en.wikipedia.org/wiki/UK_Singles_Chart\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">UK Singles Chart</a>, and \"<a href=\"https://en.wikipedia.org/wiki/Lights_(Ellie_Goulding_song)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Lights</a>\", which became Goulding's highest-charting single on the US&nbsp;<a href=\"https://en.wikipedia.org/wiki/Billboard_Hot_100\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>Billboard</em>&nbsp;Hot 100</a>&nbsp;to date, peaking at&nbsp;No. 2.</p><p>Goulding's second studio album,&nbsp;<a href=\"https://en.wikipedia.org/wiki/Halcyon_(album)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>Halcyon</em></a>, was released in October 2012. \"<a href=\"https://en.wikipedia.org/wiki/Anything_Could_Happen\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Anything Could Happen</a>\" preceded the album as the lead single. The album debuted at&nbsp;No. 2&nbsp;on the UK Albums Chart, and after 65 weeks, it reached&nbsp;No. 1.&nbsp;<em>Halcyon</em>&nbsp;debuted at&nbsp;No. 9&nbsp;on the US&nbsp;<em>Billboard</em>&nbsp;200.&nbsp;<a href=\"https://en.wikipedia.org/wiki/Halcyon_Days_(Ellie_Goulding_album)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>Halcyon Days</em></a>, a repackaged edition of&nbsp;<em>Halcyon</em>, was released in August 2013, generating singles, such as \"<a href=\"https://en.wikipedia.org/wiki/Burn_(Ellie_Goulding_song)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Burn</a>\", which became her first&nbsp;<a href=\"https://en.wikipedia.org/wiki/List_of_UK_Singles_Chart_number_ones_of_the_2010s\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">No. 1&nbsp;single in the UK</a>. At the&nbsp;<a href=\"https://en.wikipedia.org/wiki/2014_Brit_Awards\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">2014 Brit Awards</a>, she received the award for British Female Solo Artist. Goulding released her third studio album, titled&nbsp;<a href=\"https://en.wikipedia.org/wiki/Delirium_(Ellie_Goulding_album)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><em>Delirium</em></a>, on 6 November 2015, with \"<a href=\"https://en.wikipedia.org/wiki/On_My_Mind_(Ellie_Goulding_song)\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">On My Mind</a>\" as the album's&nbsp;<a href=\"https://en.wikipedia.org/wiki/Lead_single\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">lead single</a>. In December 2015, she received her first&nbsp;<a href=\"https://en.wikipedia.org/wiki/Grammy_Award\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Grammy Award</a>&nbsp;nomination for&nbsp;<a href=\"https://en.wikipedia.org/wiki/Grammy_Award_for_Best_Pop_Solo_Performance\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Best Pop Solo Performance</a>&nbsp;for her single \"<a href=\"https://en.wikipedia.org/wiki/Love_Me_like_You_Do\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\">Love Me like You Do</a>\".<a href=\"https://en.wikipedia.org/wiki/Ellie_Goulding#cite_note-58Grammys-2\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"background-color: rgba(0, 0, 0, 0); color: rgb(11, 0, 128);\"><sup>[2]</sup></a></p>",
    "featured_image": "https://storage.googleapis.com/img.hotblog.muhammadilham.com/1579274705055-220px-Ellie_Goulding_-_Global_Citizen_Festival_Hamburg_09.jpg",
    "author": {
      "fullname": "HOTBLOG",
      "__v": 0
    },
    "createdAt": "2020-01-17T15:25:12.757Z",
    "updatedAt": "2020-01-17T15:25:12.757Z",
    "__v": 0
  },
  {
    "tags": [
      "lorem ipsum",
      "post",
      "admin",
      "article"
    ],
    "_id": "5e21c05d9baa820f43d5c908",
    "title": "My Very First Blog Post!",
    "content": "<h1 class=\"ql-align-center\"><a href=\"https://instagram.com/piigyy\" rel=\"noopener noreferrer\" target=\"_blank\"><u>Lorem Ipsum</u></a></h1><blockquote class=\"ql-align-justify\"><strong>Lorem ipsum</strong> <em>dolor</em> <u>sit</u> amet, consectetur adipiscing elit. Etiam tempor augue vitae ligula vehicula, gravida dapibus sem ornare. Mauris sit amet nunc aliquet, hendrerit sem eget, interdum velit. Vestibulum venenatis ante condimentum nisi volutpat, eu vestibulum libero maximus. Vestibulum imperdiet massa neque, a ultrices lectus semper ac. Fusce luctus nulla dui, sed venenatis sem vestibulum at. Donec tincidunt lectus in turpis facilisis efficitur ac sit amet ligula. Nulla aliquet velit in libero mattis, quis porta leo faucibus. Quisque urna nulla, imperdiet in diam non, sagittis condimentum mi. Sed at erat vel enim ullamcorper pretium sit amet nec lacus. Sed in purus eget quam auctor blandit id vel erat. Nullam laoreet nisl eget odio ultricies, non aliquam urna mattis. Integer quis venenatis lectus. Vivamus nec rutrum turpis. Nam tempor libero id pellentesque posuere. Sed id turpis quis ante porttitor posuere quis eget quam. Donec accumsan ac nibh sed venenatis.</blockquote><pre class=\"ql-syntax ql-align-justify\" spellcheck=\"false\">\nVivamus non elementum erat. Vestibulum eleifend quam est. Fusce sit amet lobortis neque. Suspendisse ut eros non dolor hendrerit gravida <span class=\"hljs-built_in\">at</span> sed <span class=\"hljs-keyword\">orci. </span>Phasellus aliquam, ipsum sed commodo consectetur, dolor nisi egestas nisi, eu <span class=\"hljs-keyword\">ornare </span>massa metus <span class=\"hljs-keyword\">dignissim </span>neque. Integer auctor, odio sit amet pretium iaculis, leo erat porta est, vitae aliquet felis urna vel <span class=\"hljs-keyword\">orci. </span>Duis elementum, ex ut <span class=\"hljs-keyword\">blandit </span>pulvinar, lacus dolor condimentum arcu, <span class=\"hljs-built_in\">at</span> pharetra sem metus eget enim. Quisque ut est <span class=\"hljs-keyword\">justo. </span>Mauris sed risus lectus. Nulla in libero pellentesque, <span class=\"hljs-keyword\">scelerisque </span>nunc vel, sagittis eros. Cras placerat lacus a finibus ultricies. Nam non lectus lacinia, <span class=\"hljs-keyword\">bibendum </span>nulla vel, venenatis lectus. Donec efficitur <span class=\"hljs-keyword\">orci </span>nec neque ultrices, ac elementum purus lacinia.\n</pre><p class=\"ql-align-justify\">Fusce pellentesque facilisis rhoncus. Praesent faucibus eget turpis et pulvinar. Mauris id quam libero. Aenean tempor, orci non venenatis mattis, justo risus congue nisi, sit amet condimentum turpis nibh in neque. Morbi posuere dui non orci efficitur rutrum. Morbi sed ipsum posuere, aliquet tortor sed, iaculis sem. Pellentesque congue arcu vitae orci posuere, vitae venenatis sapien fermentum. Duis faucibus sem sed pulvinar fermentum. Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam porta porttitor mauris, non pulvinar ligula lacinia vehicula. Vestibulum pellentesque dolor vel eros ullamcorper, ac porttitor velit porta. Suspendisse mattis ex ut ligula tincidunt, ut elementum augue ullamcorper. In hac habitasse platea dictumst. Ut orci tellus, fringilla a posuere vel, tincidunt a turpis.</p><p class=\"ql-align-justify\">Phasellus elementum massa sit amet lectus efficitur, eget imperdiet urna pulvinar. Nulla nec eleifend diam, mattis cursus ex. Quisque vel interdum tortor, ac suscipit diam. Aenean quis mi mattis ante malesuada iaculis. Mauris at blandit tortor. Duis ac malesuada velit. Donec feugiat felis ante, nec hendrerit eros volutpat ut. Ut tempor, enim ut rhoncus auctor, quam urna feugiat erat, nec porttitor nisl turpis et erat. Vestibulum elementum, mauris mattis porta dignissim, odio velit luctus est, a efficitur ligula tortor eget leo. Vestibulum vehicula sed turpis in dapibus. Nam tempor iaculis nulla vehicula molestie. Integer orci sapien, imperdiet non turpis quis, pharetra ornare augue. Duis sit amet magna lacus. Sed lacinia, tortor quis pretium malesuada, dui ipsum pellentesque odio, sed fringilla velit neque et diam. Praesent bibendum orci nisl, et mattis turpis dictum in.</p><p class=\"ql-align-justify\">Pellentesque fringilla bibendum magna, vitae luctus justo venenatis non. Vestibulum vestibulum erat non arcu accumsan rutrum. Aliquam erat volutpat. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Aenean scelerisque elementum mauris vitae consectetur. Sed a massa lacus. Quisque lobortis sapien molestie lorem pulvinar, sed aliquet sapien finibus. Sed pharetra pharetra urna ut dignissim. Nunc ut sapien erat. Sed pharetra eu turpis nec hendrerit. Nam ultricies, turpis consectetur finibus facilisis, lectus velit vulputate metus, at luctus est felis id leo. Integer porttitor mauris magna, eget accumsan ipsum interdum et. Nam ut orci ac lacus condimentum pulvinar.</p><p><strong>Generated 5 paragraphs, 609 words, 4127 bytes of&nbsp;</strong><a href=\"https://www.lipsum.com/\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"color: rgb(0, 0, 0);\"><strong>Lorem Ipsum</strong></a></p><p><br></p>",
    "featured_image": "https://storage.googleapis.com/img.hotblog.muhammadilham.com/1579270214866-loremipsum.jpg",
    "author": {
      "fullname": "HOTBLOG",
      "__v": 0
    },
    "createdAt": "2020-01-17T14:10:37.653Z",
    "updatedAt": "2020-01-17T14:10:37.653Z",
    "__v": 0
  }
]
```

### **SEARCH ARTICLES**


> GET /articles/search?title={title}&f={tag}


**Response**
```json
[
  {
    "tags": [
      "lorem ipsum",
      "post",
      "admin",
      "article"
    ],
    "_id": "5e21c05d9baa820f43d5c908",
    "title": "My Very First Blog Post!",
    "content": "<h1 class=\"ql-align-center\"><a href=\"https://instagram.com/piigyy\" rel=\"noopener noreferrer\" target=\"_blank\"><u>Lorem Ipsum</u></a></h1><blockquote class=\"ql-align-justify\"><strong>Lorem ipsum</strong> <em>dolor</em> <u>sit</u> amet, consectetur adipiscing elit. Etiam tempor augue vitae ligula vehicula, gravida dapibus sem ornare. Mauris sit amet nunc aliquet, hendrerit sem eget, interdum velit. Vestibulum venenatis ante condimentum nisi volutpat, eu vestibulum libero maximus. Vestibulum imperdiet massa neque, a ultrices lectus semper ac. Fusce luctus nulla dui, sed venenatis sem vestibulum at. Donec tincidunt lectus in turpis facilisis efficitur ac sit amet ligula. Nulla aliquet velit in libero mattis, quis porta leo faucibus. Quisque urna nulla, imperdiet in diam non, sagittis condimentum mi. Sed at erat vel enim ullamcorper pretium sit amet nec lacus. Sed in purus eget quam auctor blandit id vel erat. Nullam laoreet nisl eget odio ultricies, non aliquam urna mattis. Integer quis venenatis lectus. Vivamus nec rutrum turpis. Nam tempor libero id pellentesque posuere. Sed id turpis quis ante porttitor posuere quis eget quam. Donec accumsan ac nibh sed venenatis.</blockquote><pre class=\"ql-syntax ql-align-justify\" spellcheck=\"false\">\nVivamus non elementum erat. Vestibulum eleifend quam est. Fusce sit amet lobortis neque. Suspendisse ut eros non dolor hendrerit gravida <span class=\"hljs-built_in\">at</span> sed <span class=\"hljs-keyword\">orci. </span>Phasellus aliquam, ipsum sed commodo consectetur, dolor nisi egestas nisi, eu <span class=\"hljs-keyword\">ornare </span>massa metus <span class=\"hljs-keyword\">dignissim </span>neque. Integer auctor, odio sit amet pretium iaculis, leo erat porta est, vitae aliquet felis urna vel <span class=\"hljs-keyword\">orci. </span>Duis elementum, ex ut <span class=\"hljs-keyword\">blandit </span>pulvinar, lacus dolor condimentum arcu, <span class=\"hljs-built_in\">at</span> pharetra sem metus eget enim. Quisque ut est <span class=\"hljs-keyword\">justo. </span>Mauris sed risus lectus. Nulla in libero pellentesque, <span class=\"hljs-keyword\">scelerisque </span>nunc vel, sagittis eros. Cras placerat lacus a finibus ultricies. Nam non lectus lacinia, <span class=\"hljs-keyword\">bibendum </span>nulla vel, venenatis lectus. Donec efficitur <span class=\"hljs-keyword\">orci </span>nec neque ultrices, ac elementum purus lacinia.\n</pre><p class=\"ql-align-justify\">Fusce pellentesque facilisis rhoncus. Praesent faucibus eget turpis et pulvinar. Mauris id quam libero. Aenean tempor, orci non venenatis mattis, justo risus congue nisi, sit amet condimentum turpis nibh in neque. Morbi posuere dui non orci efficitur rutrum. Morbi sed ipsum posuere, aliquet tortor sed, iaculis sem. Pellentesque congue arcu vitae orci posuere, vitae venenatis sapien fermentum. Duis faucibus sem sed pulvinar fermentum. Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam porta porttitor mauris, non pulvinar ligula lacinia vehicula. Vestibulum pellentesque dolor vel eros ullamcorper, ac porttitor velit porta. Suspendisse mattis ex ut ligula tincidunt, ut elementum augue ullamcorper. In hac habitasse platea dictumst. Ut orci tellus, fringilla a posuere vel, tincidunt a turpis.</p><p class=\"ql-align-justify\">Phasellus elementum massa sit amet lectus efficitur, eget imperdiet urna pulvinar. Nulla nec eleifend diam, mattis cursus ex. Quisque vel interdum tortor, ac suscipit diam. Aenean quis mi mattis ante malesuada iaculis. Mauris at blandit tortor. Duis ac malesuada velit. Donec feugiat felis ante, nec hendrerit eros volutpat ut. Ut tempor, enim ut rhoncus auctor, quam urna feugiat erat, nec porttitor nisl turpis et erat. Vestibulum elementum, mauris mattis porta dignissim, odio velit luctus est, a efficitur ligula tortor eget leo. Vestibulum vehicula sed turpis in dapibus. Nam tempor iaculis nulla vehicula molestie. Integer orci sapien, imperdiet non turpis quis, pharetra ornare augue. Duis sit amet magna lacus. Sed lacinia, tortor quis pretium malesuada, dui ipsum pellentesque odio, sed fringilla velit neque et diam. Praesent bibendum orci nisl, et mattis turpis dictum in.</p><p class=\"ql-align-justify\">Pellentesque fringilla bibendum magna, vitae luctus justo venenatis non. Vestibulum vestibulum erat non arcu accumsan rutrum. Aliquam erat volutpat. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Aenean scelerisque elementum mauris vitae consectetur. Sed a massa lacus. Quisque lobortis sapien molestie lorem pulvinar, sed aliquet sapien finibus. Sed pharetra pharetra urna ut dignissim. Nunc ut sapien erat. Sed pharetra eu turpis nec hendrerit. Nam ultricies, turpis consectetur finibus facilisis, lectus velit vulputate metus, at luctus est felis id leo. Integer porttitor mauris magna, eget accumsan ipsum interdum et. Nam ut orci ac lacus condimentum pulvinar.</p><p><strong>Generated 5 paragraphs, 609 words, 4127 bytes of&nbsp;</strong><a href=\"https://www.lipsum.com/\" rel=\"noopener noreferrer\" target=\"_blank\" style=\"color: rgb(0, 0, 0);\"><strong>Lorem Ipsum</strong></a></p><p><br></p>",
    "featured_image": "https://storage.googleapis.com/img.hotblog.muhammadilham.com/1579270214866-loremipsum.jpg",
    "author": {
      "fullname": "HOTBLOG",
      "__v": 0
    },
    "createdAt": "2020-01-17T14:10:37.653Z",
    "updatedAt": "2020-01-17T14:10:37.653Z",
    "__v": 0
  }
]
```


### **POST ARTICLES**

> POST /articles

**BODY**
* Title: **Required**
* Content: **Required**
* tags: **Optional**
* featured_image: **Required**

### **DELETE ARTICLES**

> DELETE /articles

**params**
* articleId: _**Required**_