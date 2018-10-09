## State Shape

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'frenchie',
        imageUrl: "https://cdn.pixabay.com/photo/2016/06/27/14/35/french-bulldog-1482630_1280.jpg",
        followedUserIds: [2, 3, 4]
        }
      3: {
        id: 3,
        username: 'pug_life',
        imageUrl: "https://cdn.pixabay.com/photo/2015/03/26/09/54/pug-690566_1280.jpg"
        followedUserIds: [1, 2, 4]
        }

    },
    posts: {
      1: {
        id: 1,
        postType: 'text'
        title: 'first post',
        body: 'Hey everyone, I just made my blog!',
        authorId: 1,
        authorUsername: 'frenchie',
        authorImageUrl: "https://cdn.pixabay.com/photo/2016/06/27/14/35/french-bulldog-1482630_1280.jpg",
        numberOfLikes: 0,
        UserHasLiked: False
      },
      2: {
        id: 2,
        postType: image
        title: '',
        body: "Me when it's cold outside",
        postImageUrl: 'https://cdn.pixabay.com/photo/2015/06/08/15/02/pug-801826_1280.jpg'
        authorId: 3,
        authorUsername: 'pug_life',
        authorImageUrl: "https://cdn.pixabay.com/photo/2015/03/26/09/54/pug-690566_1280.jpg",
        numberOfLikes: 3,
        UserHasLiked: True
      }
    },
    likes: {
    	1: {
      	id: 1,
        userId: 1,
        postId: 2
      }
    },
    follows: {
      1: {
        id: 1,
        userId: 3,
        followedUserId: 1
      }
    },
    reblogs: {
    1: {
        id: 1,
        userId: 1,
        authorId: 3,
        postId: 2,
        body: 'omg same',
        postImageUrl: 'https://cdn.pixabay.com/photo/2015/06/08/15/02/pug-801826_1280.jpg',
        authorUsername: 'pug-life',
        userUsername: 'frenchie',
        numberOfLikes: 3,
        UserHasLiked: False  
      }
    }
  },
  session: {
    id: 1
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUp: ["Username can't be blank", "Password can't be blank",
    "Password must be at least 6 characters", "Username already taken"],
    postForm: ["Post body can't be blank"],

  }
}
```