# `Frontend Routes`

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
    * `TextPostForm`
* `/posts/new/photo`
  * `PhotoPostFormContainer`
    * `PhotoPostForm`
* `/posts/new/quote`
  * `QuotePostFormContainer`
    * `QuotePostForm`
* `/posts/new/link`
  * `LinkPostFormContainer`
    * `LinkPostForm`
* `/posts/new/chat`
  * `ChatPostFormContainer`
    * `ChatPostForm`
* `/posts/new/audio`
  * `AudioPostFormContainer`
    * `AudioPostForm`
* `/posts/new/video`
  * `VideoPostFormContainer`
    * `VideoPostForm`
* `/posts/:postId/edit`
  * `EditPostFormContainer`
    * `EditPostForm`
* `/posts/:postId`
  * `PostShow`
* `/reblog/:postId`
  * `ReblogPostFormContainer`
    * `ReblogPostForm`
* `/users/:userId`
  * `Profile`
  * `PostIndexContainer`
    * `PostIndex`
      * `PostIndexItem`
