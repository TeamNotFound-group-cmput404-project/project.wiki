* Post    
    - URL: /posts/
      - GET all public posts
    - URL:/author/{AUTHOR_ID}/posts/{POST_ID}
      - GET get the post by author ID and post ID 
    - Creation URL :/author/{AUTHOR_ID}/posts/
      - GET get recent posts of author
    - Be aware that Posts can be images that need base64 decoding.
      - posts can also hyperlink to images that are public
    - Example:
```json 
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
```
****
* Inbox
     The inbox is all the new posts from who you follow
     - URL:/author/{AUTHOR_ID}/inbox
     - GET: if authenticated get a list of posts sent to {AUTHOR_ID}
     - POST: send a post to the author
     - if the type is “post” then add that post to the author’s inbox
     - if the type is “follow” then add that follow is added to the author’s inbox to approve later
     -if the type is “like” then add that like to the author’s inbox

****
* Author
    - URL: /author/
      - GET: get all authors
    - URL:/author/{AUTHOR_ID}/
      - GET: Get profile by author ID
    - Example:
      GET https://iconicity-test-a.herokuapp.com/author/994fde4e-6d46-4ac1-9d85-c826a469122c
```json
    {"user_type": "author",
    "uid": "iconicity-test-a.herokuapp.com/author/994fde4e-6d46-4ac1-9d85-c826a469122c",
    "display_name": "qianxi2",
    "host": "iconicity-test-a.herokuapp.com",
    "github": "https://github.com/TeamNotFound-group-cmput404-project/project",
    "url": "iconicity-test-a.herokuapp.com/author/994fde4e-6d46-4ac1-9d85-c826a469122c"
     }

