# Php

Create a post this way so all the hidden, tedious stuff is taken care in the backend.
```
Post::create([
       "user_id"   =>   4,
  "community_id"   =>   1,
          "text"   =>  "hello world"
]);
```
Then do something similar for dropping the post.
```
$post = Post::first();
Post::drop($post);
```