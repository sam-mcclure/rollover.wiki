## Frontend Routes

The components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `App`
    * `Footer`

Following routes, defined in `App` with render components between `NavBar` and `Footer`

* `/`
  * `Homepage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
  * `PostIndexContainer`
    * `PostIndex`
      * `PostIndexItem`
* `/posts/new/text`
  * `TextPostFormContainer`
    * `PostForm`
* `/posts/new/photo`
  * `PhotoPostFormContainer`
    * `PostForm`
* `/posts/new/quote`
  * `QuotePostFormContainer`
    * `PostForm`
* `/posts/new/link`
  * `LinkPostFormContainer`
    * `PostForm`
* `/posts/new/chat`
  * `ChatPostFormContainer`
    * `PostForm`
* `/posts/new/audio`
  * `AudioPostFormContainer`
    * `PostForm`
* `/posts/new/video`
  * `VideoPostFormContainer`
    * `PostForm`
* `/posts/:postId/edit`
  * `EditPostFormContainer`
    * `PostForm`
* `/posts/:postId`
  * `PostShow`
* `/reblog/:postId`
  * `ReblogPostFormContainer`
    * `PostForm`
* `/users/:userId`
  * `Profile`
  * `PostIndexContainer`
    * `PostIndex`
      * `PostIndexItem`
