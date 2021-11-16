## Frontend Routes and Components

* `/`
  * `Navbar`
  * `Newsfeed`
    * `PostIndex`
      * `PostForm` (only 1, at the top)
      * `PostIndexItem` (many)
        * `PostHeader`
          * `ProfPic`
          * `SmallUserCard` (shown on hover of poster's name)
            * `ProfPic`
        * `PostBody`
        * `PostFooter`
          * `CommentIndex` (shown if user clicks on part of footer)
            * `CommentIndexItem`
            * `CommentForm`

* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/:userId`
  * `UserHeader`
    * `ProfPic`
  * `LargeUserCard`
  * `FriendsGallery`
    * `FriendsGalleryItem`
      * `ProfPic`
      * `SmallUserCard` (shown on hover of friend's name/profpic)
  * `PostIndex`
      * `PostForm` (only 1, at the top)
      * `PostIndexItem` (many)
        * `PostHeader`
          * `ProfPic`
          * `SmallUserCard` (shown on hover of poster's name/profpic)
            * `ProfPic`
        * `PostBody`
        * `PostFooter`
          * `CommentIndex` (shown if user clicks on part of footer)
            * `CommentIndexItem`
            * `CommentForm`
  