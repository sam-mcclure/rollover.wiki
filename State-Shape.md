## State Shape

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'frenchie',
        imageUrl: "https://images.pexels.com/photos/160846/french-bulldog-summer-smile-joy-160846.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=350",
        }
      3: {
        id: 3,
        username: 'pug_life',
        imageUrl: "https://images.pexels.com/photos/374906/pexels-photo-374906.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=350"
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
        authorImageUrl: "https://images.pexels.com/photos/160846/french-bulldog-summer-smile-joy-160846.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=350",
        UserHasLiked: False
      },
      2: {
        id: 2,
        postType: 'photo'
        title: '',
        body: "Me when it's cold outside",
        postImageUrl: 'https://images.pexels.com/photos/374898/pexels-photo-374898.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=350'
        authorId: 3,
        authorUsername: 'pug_life',
        authorImageUrl: "https://images.pexels.com/photos/374906/pexels-photo-374906.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=350",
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
        postImageUrl: 'https://images.pexels.com/photos/374898/pexels-photo-374898.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=350',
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
    session: ["Invalid email or password"]
    postForm: ["Post body can't be blank"],
  }
}
```