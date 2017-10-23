## Sample-State
    {
      entities: {
        photos: {
          1: {
            id: 1,
            img: happy.jpg
            author_id: 3,
            caption: ":D",
            current_user_likes: true,
            likers_ids: [12, 22, 51, 67, ...userIds]
          },
          2: {
            id: 2,
            img: mountains.jpg
            author_id: 3,
            current_user_likes: false,
            caption: "Apple cider donuts and foliage, #fall",
            likers_ids: [2, 4, 5, 7, 27, ...userIds]
          },
          3: {
            id: 3,
            img: home.jpg
            author_id, 2,
            current_user_likes: true,
            caption: "Nothing quite like home",
            likers_ids: [2, 4, 5, 7, 27, ...userIds]
          }
        },

        comments: {
          1: {
            id: 1,
            body: "What are you eating?",
            photo_id: 1,
            author_id: 1,
          },
          2: {
            id: 2,
            body: "I've seen better pictures of calamari",
            photo_id: 1,
            author_id: 2,
          },
          3: {
            id: 3,
            body: "Where did you take this?",
            photo_id: 3,
            author_id: 1,
          }
        }

        users: {
          1: {
            id: 1,
            username: kelby2,
            avatar: user.jpg,
            profile_desc: "cool user",
            num_followers: 28,
            num_following: 48,
            current_user_follows: true
            user_photo_ids: [1, 12, 48, 59]
          },
          2: {
            id: 2,
            username: second_user,
            avatar: user2.jpg,
            profile_desc: "every day I gram",
            num_followers: 93,
            num_following: 78,
            current_user_follows: false
            user_photo_ids: [11, 22, 34, 55]
          },
        },

        session: {
          logged_in: true,
          current_user: {
            id: 1,
            username: kelby2,
            avatar: user.jpg
        },
      },
    }