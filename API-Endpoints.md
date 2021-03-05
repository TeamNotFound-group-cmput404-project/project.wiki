URL : https://iconicity-test-a.herokuapp.com/posts/<br>
METHOD : GET<br>
DESCRIPTION : Get all public posts<br>

***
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