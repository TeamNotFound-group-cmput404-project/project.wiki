* Post    
    - URL:/author/{AUTHOR_ID}/posts/{POST_ID}
      - GET get the public post
      - POST update the post (must be authenticated)
      - DELETE remove the post
    - Creation URL :/author/{AUTHOR_ID}/posts/
      - GET get recent posts of author
      - POST create a new post but generate a post_id
    - Be aware that Posts can be images that need base64 decoding.
      - posts can also hyperlink to images that are public
    - Example:
      {
        "post_id": "f5aa6025-27a8-4c9f-aeb3-842ec8acc62e",
        "title": "test",
        "type": "post",
        "source": "https://iconicity-test-a.herokuapp.com/author/6d46c8ee-1f6e-4da8-a905-e4fdc1f9a44c/posts/f5aa6025-27a8-4c9f-aeb3-842ec8acc62e",
        "origin": "https://iconicity-test-a.herokuapp.com/author/6d46c8ee-1f6e-4da8-a905-e4fdc1f9a44c/posts/f5aa6025-27a8-4c9f-aeb3-842ec8acc62e",
        "description": "test",
        "contentType": "text/plain",
        "author": {
            "user_type": "author",
            "uid": "iconicity-test-a.herokuapp.com/author/6d46c8ee-1f6e-4da8-a905-e4fdc1f9a44c",
            "display_name": "meilin",
            "host": "iconicity-test-a.herokuapp.com",
            "github": "https://github.com/Meilin-Lyu",
            "url": "iconicity-test-a.herokuapp.com/author/6d46c8ee-1f6e-4da8-a905-e4fdc1f9a44c"
        },
        "content": "test",
        "visibility": "PUBLIC",
        "categories": {},
        "unlisted": false,
        "image": null,
        "like": [],
        "external_likes": {},
        "count": 0,
        "size": 0,
        "published": "2021-03-27T20:17:32.391882Z",
        "host": "",
        "like_count": 0,
        "comments": [],
        "author_display_name": "meilin"
    }
****
* Comments
      - URL:/author/{author_id}/posts/{post_id}/comments
         - GET: Get commets by post ID and author ID
         - POST: add comments to the post.
****
* Likes
     - URL:/author/{author_id}/posts/{post_id}/likes
       - GET: get a list of likes from on author_id’s post post_id
****
* Author
    - URL:/author/{AUTHOR_ID}/
      - GET: Get profile by author ID
      - POST: update profile
    - Example:
      GET https://iconicity-test-a.herokuapp.com/author/994fde4e-6d46-4ac1-9d85-c826a469122c
      #+BEGIN_SRC json
      { "user_type": "author",
    "uid": "iconicity-test-a.herokuapp.com/author/994fde4e-6d46-4ac1-9d85-c826a469122c",
    "display_name": "qianxi2",
    "host": "iconicity-test-a.herokuapp.com",
    "github": "https://github.com/TeamNotFound-group-cmput404-project/project",
    "url": "iconicity-test-a.herokuapp.com/author/994fde4e-6d46-4ac1-9d85-c826a469122c"
      }
      #+END_SRC
****

* Followers(???)
    - URL:/author/{AUTHOR_ID}/followers
      - GET: get a list of authors who are their followers
    - URL:/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
      - DELETE: remove a follower
      - GET check if follower
    - Example: GET ://author/{AUTHOR_ID}/followers
      #+BEGIN_SRC json
      {
          "type": "followers",      
          "items":[
              {
                  "type":"author",
                  "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                  "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                  "host":"http://127.0.0.1:5454/",
                  "displayName":"Greg Johnson",
                  "github": "http://github.com/gjohnson"
              },
              {
                  "type":"author",
                  "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                  "host":"http://127.0.0.1:5454/",
                  "displayName":"Lara Croft",
                  "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                  "github": "http://github.com/laracroft"
              }
          ]
      }
      #+END_SRC
****
* FriendRequest
    - This allows someone to follow you, so you can send them your posts.
    - Sent to inbox
    - Example format:
      #+BEGIN_SRC json
      {
          "type": "Follow",      
          "summary":"Greg wants to follow Lara",
          "actor":{
              "type":"author",
              "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
              "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
              "host":"http://127.0.0.1:5454/",
              "displayName":"Greg Johnson",
              "github": "http://github.com/gjohnson"
          },
          "object":{
              "type":"author",
              # ID of the Author
              "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
              # the home host of the author
              "host":"http://127.0.0.1:5454/",
              # the display name of the author
              "displayName":"Lara Croft",
              # url to the authors profile
              "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
              # HATEOS url for Github API
              "github": "http://github.com/laracroft"
          }
      }
      #+END_SRC
****
*
URL : https://iconicity-test-a.herokuapp.com/<str:author_id>/friendposts/<br>
METHOD : GET<br>
DESCRIPTION : Get all external posts visible to this author<br>

***
URL : https://iconicity-test-a.herokuapp.com/author/<str:author_id>/followers/<br>
METHOD : GET<br>
DESCRIPTION : Get all the other authors this author is following<br>

***

URL : https://iconicity-test-a.herokuapp.com/author/<br>
METHOD : GET<br>
DESCRIPTION : Get all local authors<br>

***

URL : https://iconicity-test-a.herokuapp.com/<str:author_id>/posts/<str:post_id>/<br>
METHOD : GET<br>
DESCRIPTION : Get a post by post_id and author_id<br>

***

URL : https://iconicity-test-a.herokuapp.com/<str:author_id>/<br>
METHOD : GET<br>
DESCRIPTION : Get author profile by author_id<br>

***

URL : https://iconicity-test-a.herokuapp.com/posts/<br>
METHOD : GET<br>
DESCRIPTION : Get all posts with visibility='PUBLIC'<br>

***